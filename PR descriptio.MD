Texto para el Pull Request a tschaban/openhab-addons-sonoff

Base sugerida: SmartnyDom-v0.16 · Rama: fix/t5-local-state-and-commands

Fix T5 (TX Ultimate) local mode: commands, state polling and stale mDNS

Four independent fixes for T5 switches in local mode, found while running SmartnyDom-v0.16 on openHAB 5.3.0. Each one is a separate commit so they can be reviewed or cherry-picked on their own.

1. T5-1C (uiid 209) ignores on/off commands

209 and 160 are routed to SonoffSwitchSingleHandler, which sends {"switch":"on"} to /zeroconf/switch. T5 firmware ignores that payload and requires the array form {"switches":[{"switch":"on","outlet":0}]} on /zeroconf/switches — the same thing SonoffSwitchMultiHandler already does for 210/211/212, which is why those models work.

State already worked, because SonoffDeviceState parses both switch and the switches[] array (outlet 0 → setSwitch0) and the single handler reads getSwitch0(). Only the outgoing path was broken.

The handler now builds a MultiSwitch with outlet 0 for these two uiids and keeps the legacy SingleSwitch for genuine single-relay devices. The channel id stays switch, so existing item links are not affected. requiresSwitchesArray() is null-safe so the existing unit tests (which mock Thing) keep passing.

M5-1C (160) is included by inference — same single-channel + switches[] behaviour — but I had no hardware to verify it. Happy to drop it from the set if you prefer to only ship what is confirmed.

2. Local poll sends an empty switches array

SonoffSwitchMultiHandler polled with new MultiSwitch(), i.e. {"switches":[]}. T5 firmware rejects it, no Ok arrives, and the queue retries three times:

Message not received for transaction: ..., command was switches, retrying again. Retry count 2
Unable to send transaction ..., command was switches, after 3 retry attempts

once per poll interval, indefinitely. The poll is supposed to be the fallback that refreshes state when mDNS is not delivering, so in practice there was no fallback.

Both handlers now query /zeroconf/info with a new empty LanInfo payload. That endpoint works on every model and is not rejected. I added LanInfo rather than reusing the existing unused Info class, so nothing that may depend on Info is touched.

3. mDNS subscription goes stale for a single device

JmDNS can stop delivering serviceResolved for one device while other devices keep reporting normally. lanConnected stays true, so checkConnection() never restarts the listener and the only recovery is restarting openHAB. On my setup this happened every few hours with a T5-3C.

A global "no events at all" watchdog does not help in a busy installation — other devices keep the global timer fresh. So the binding now tracks the last LAN message per deviceid: if a device that previously reported goes silent for 10 minutes while another device reported within the last 3 minutes (proving mDNS is alive), SonoffConnectionManager.restartLan() is called. A 15 minute cooldown prevents restart loops when a device is simply powered off, and the global check is kept as a fallback.

The thresholds are empirical from a single installation; I kept them as constants in SonoffAccountHandler so they are easy to tune. Happy to make them configuration parameters on the account bridge if you would rather expose them.

4. Retries replay the same sequence, and the timeout is too short

T5 commands were answered with {"error":400} and then failed all retries. Two contributing factors: the ok-message timeout was 1 s, and the T5 is slow to confirm (it plays a sound, vibrates and animates its LEDs before switching); and every retry resent the same sequence number, which newer firmware appears to reject as a replay.

The timeout is now 3 s and the sequence is regenerated on each retry (with the tracking maps migrated to the new sequence). I could not confirm the replay behaviour at the firmware level — this is a mitigation based on observed behaviour, not a verified root cause.

Tested on
openHAB 5.3.0, Docker (macvlan, same L2 segment as the devices), built against the upstream 5.1.2 parent POM unchanged
T5-1C (209) and T5-3C (211), firmware 1.5.1
Account bridge in local and in mixed mode

Not tested: T5-2C (210), T5-4C (212), M5-1C (160).

Notes
No changes to thing types, channels or configuration, so this is a drop-in upgrade: no re-linking of items and no re-running discovery.
One new file (LanInfo.java); all other changes are inside existing classes.
Original copyright headers and @author tags untouched.
Formatted with mvn spotless:apply.
