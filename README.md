# openHAB Sonoff binding — T5 (TX Ultimate) local control

Fork of the Sonoff binding for **openHAB 5**, focused on making the
**SONOFF T5 (TX Ultimate)** wall switches work reliably in **local (LAN) mode**:
commands, state from the physical button, and automatic recovery when the mDNS
subscription goes stale.

**Release:** `v5.3.0`
**Tested on:** openHAB **5.3.0**
**Built against:** the openHAB **5.3.0** parent POM, inherited from upstream — so
the jar is named `org.openhab.binding.sonoff-5.3.0-SNAPSHOT.jar`. That number
comes from the parent POM and is neither the release number of this fork nor the
openHAB version required to run it.

## Lineage

```
delid4ve/openhab-3.x-sonoff   (original — David Murton)
  └─ copas42/openhab-4.x-sonoff
       └─ tschaban/openhab-addons-sonoff   (SmartnyDom-v0.16, base of this fork)
            └─ this fork — T5 local-mode fixes
```

All original copyright headers and `@author` tags are preserved. Licensed under
**EPL-2.0**, same as upstream.

## What this fork fixes

| Symptom | Cause |
|---|---|
| T5-1C switches from the eWeLink app but not from openHAB | Routed to the single-switch handler, which sends `{"switch":"on"}` to `/zeroconf/switch`; T5 firmware only honours the `switches[]` array |
| `Unable to send transaction ... command was switches` every 60 s | The local poll sent an **empty** `switches[]` array, which T5 firmware rejects — so the poll never worked as a state fallback |
| Physical button does not update state in openHAB until the container is restarted | JmDNS silently stops delivering announcements for one device; `lanConnected` stays `true`, so nothing ever restarted the listener |
| Commands to the T5 answered with `error:400`, then 3 failed retries | Retries replayed the same sequence number, which newer firmware rejects; the 1 s timeout was also too short for the T5 (it plays a sound and vibrates before switching) |

### Changes in detail

1. **T5-1C (uiid 209) and M5-1C (uiid 160)** now send commands as
   `{"switches":[{"switch":"on","outlet":0}]}` to `/zeroconf/switches`.
   The channel is still named `switch`, so existing items and links keep working —
   no need to re-link anything after upgrading.

2. **Local poll uses `/zeroconf/info`** (new `LanInfo` payload) in both the single
   and multi switch handlers. This works on every model and is the fallback that
   keeps state fresh when mDNS fails.

3. **Per-device mDNS staleness watchdog.** The binding tracks the last LAN message
   per `deviceid`. If a device that previously reported goes silent for **10
   minutes** while another device reported within the last **3 minutes** (proving
   mDNS itself is alive), the JmDNS listener is restarted. A **15 minute cooldown**
   prevents restart loops when a device is simply powered off.

   A global check (nothing at all for 10 minutes) is kept as a fallback.

4. **Command robustness:** ok-message timeout raised from 1 s to 3 s, and the
   sequence number is regenerated on every retry.

## Tested on

- openHAB **5.3.0** in Docker (macvlan, same L2 segment as the devices)
- **T5-1C** (uiid 209) and **T5-3C** (uiid 211), firmware **1.5.1**
- Account bridge in both `local` and `mixed` mode

**Not tested:** T5-2C (210), T5-4C (212) and M5-1C (160). The M5-1C fix is applied
by inference — it shares the single-channel + `switches[]` behaviour — but no
hardware was available to confirm it. Reports welcome.

## Install

### From the release

Download `org.openhab.binding.sonoff-5.3.0-SNAPSHOT.jar` from the
[v5.3.0 release](../../releases/tag/v5.3.0), remove any previous Sonoff jar from
your openHAB `addons` folder, and copy the new one in.

**Restart openHAB completely** rather than using `bundle:update`. A hot reload can
leave an orphaned account handler alive, which produces
`Handler SonoffAccountHandler tried updating the thing status although the handler
was already disposed` and a websocket that reconnects in a loop (eWeLink allows
only one websocket session per account).

### Build from source

```bash
git clone https://github.com/<your-user>/<your-repo>.git
cd <your-repo>
mvn clean install -DskipChecks -Dspotless.check.skip=true
```

The POM is configured for standalone builds, so you do **not** need a local clone
of `openhab-addons`. Jar lands in `target/`.

If the build fails on a corrupt cached core POM (`zip END header not found`):

```bash
rm -rf ~/.m2/repository/org/openhab/core/bom
```

## Configuration

1. Create the **Account** bridge with your eWeLink credentials and run discovery.
2. Set the access mode:
   - `local` — no cloud dependency; survives an internet outage.
   - `mixed` — adds cloud push and live power data for POW devices. Note that in
     `mixed` the bridge is reported OFFLINE whenever either connection drops, and
     if the internet is down the binding waits on cloud timeouts, which feels slow.
3. **Enable local polling on every T5 thing**: `Enable local polling` = Enabled,
   `localPoll` = 30 or 60 seconds.

Step 3 matters. The watchdog repairs mDNS, but the poll is what guarantees state
never stays frozen in between. Confirm it started:

```
log:set DEBUG org.openhab.binding.sonoff
```

You should see `Starting local task for <deviceid>` when the thing initialises.

## Troubleshooting

### State from the physical button stops arriving

Check whether the watchdog is firing:

```bash
grep "restarting LAN listener" openhab.log
```

- **Occasionally, and state recovers on its own** — working as intended.
- **Several times a day** — multicast is actually being cut on your network. The
  binding can only paper over it; fix it upstream (see below).
- **Never, and state is still stuck** — open an issue with the log.

### Multicast on UniFi (and similar)

If openHAB runs in a container and local state works for a few hours after each
restart, then stops, the usual cause is multicast being pruned toward the host's
port. Two settings worth checking, **one at a time**, leaving half a day between
them so you know which one mattered:

- **Multicast Enhancement** (WiFi network → Advanced): turn it **off**. It
  converts multicast to directed unicast and is a known mDNS breaker for wireless
  devices — and the T5 switches are WiFi.
- **IGMP Snooping** (Network → Advanced): turn it **off** for that network. mDNS
  (224.0.0.251) is link-local scoped and should never be pruned, but some
  firmwares do it anyway.

Note that running openHAB on **macvlan** in the same segment as the devices is the
*better* setup for mDNS, not the problem — it gives the container its own MAC and
IP on the LAN so it receives multicast directly.

### Reporting an issue

**Redact your logs before posting them.** Sonoff LAN messages contain your
`deviceid`, `ssid`, `bssid` and local IPs. The payload itself is encrypted, but a
`deviceid` together with its device key is enough to control the device on your
LAN. Replace `deviceid`, `ssid`, `bssid`, `iv` and `data1..data4` with
placeholders.

Useful log level for diagnosis:

```
log:set TRACE org.openhab.binding.sonoff
```

Then include: the thing type (e.g. `sonoff:211:...`), firmware version, access
mode, and whether openHAB runs in Docker and with which network mode.

## Known limitations

- In pure `local` mode there is no cloud keepalive, so a device that is unplugged
  is not immediately marked offline. Enable local polling on the things where that
  matters.
- `uiActive` (live power streaming for POW devices, uiid 5/32/15) is cloud-only; it
  logs errors while the cloud is down and is unavailable in `local` mode.
- The watchdog thresholds (10 / 3 / 15 minutes) are empirical, taken from one
  installation. They are constants in `SonoffAccountHandler`.

## Credits

- **David Murton** ([@delid4ve](https://github.com/delid4ve)) — original binding
- [@copas42](https://github.com/copas42) — openHAB 4.x port
- [@tschaban](https://github.com/tschaban) — openHAB 5 port and SmartnyDom releases
- This fork — T5 local-mode fixes

## License

[EPL-2.0](https://www.eclipse.org/legal/epl-2.0/), same as openHAB and upstream.
