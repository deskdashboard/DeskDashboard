# Desk Dashboard (`com.deskdash`)

**A local-first Android tablet command center for your desk—built with Kotlin & Jetpack Compose.**

Desk Dashboard turns an Android tablet into a dedicated, low-latency hardware controller for your desk and room without relying on cloud accounts, external servers, or subscriptions.

> **Status:** Currently in final pre-release polish. Follow along on Instagram for daily feature demos and release-day plugin SDK updates.

---

## What It Does (All Local Over Home Wi-Fi)

* **Goodnight Routine:** Pick tomorrow's work shift and trigger a single-tap routine that sets Alexa alarms, shuts off room lights, and fades the tablet into a dim red night screen.
* **Direct Local Lighting:** Control room LED lighting and brightness sliders directly over local Wi-Fi—zero cloud round-trips.
* **Bambu Lab 3D Printer Telemetry:** Live bed camera stream (active only while on screen), temperatures, filament presets, and axis controls over local MQTT. *Print starts remain locked inside Kiln for safety.*
* **On-Demand Fire TV Remote:** Connects over your local network only when you tap a D-pad or app shortcut, then drops the connection immediately.
* **Wake-on-LAN PC Control:** Send a magic packet to wake a sleeping desktop PC and watch the live ping status dot turn green when it answers.
* **Custom Grid & Widget Gallery:** Long-press anywhere on the home screen to drag, drop, and resize widgets across multiple layouts saved locally on the device.
* **Unified Compose Themes:** Switch live across **Black & Gold**, **Graphite & Silver**, **Navy & Copper**, and **Forest & Brass** (plus custom accent colors) with instant UI repainting.
* **Spotify Playback:** Start playback directly on the tablet and route audio to a paired Bluetooth speaker without touching your phone.

---

## Coming on Release Day

* **Public Plugin SDK (`DashPlugin`):** Build and sideload custom third-party plugin APKs into Desk Dashboard.
* **Local Phone-to-Tablet Input & Air-Gap QR Transfer:** Scan a one-time local Wi-Fi QR form from your phone—or transfer sensitive text completely offline via camera-to-QR while your phone stays in Airplane Mode.

---

## Follow & Get Notified

* **Instagram:** `@your_deskdash_handle` — Watch short hardware demos of every feature above.
* **Release Updates:** Click **Watch → Custom → Releases** at the top of this repo to get notified the moment the public plugin SDK and APK drop.
* **Widget Ideas:** Have a local device or workflow you want supported? Open an issue or drop a suggestion in **Discussions**.
