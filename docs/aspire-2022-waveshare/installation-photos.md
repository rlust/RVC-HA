# Installation photos: 2022 Entegra Aspire RV-C

Published December 27, 2026, with the owner's explicit permission.

**Existing installation:** the owner confirms that the Raspberry Pi is currently connected to the coach CAN bus and that the RV-C connection is working. Treat that as the working reference for the Waveshare migration. A new coach-side socket is not needed if the Waveshare replaces the Pi gateway and its existing RV-C lead can be adapted.

The photos document the current arrangement; no wiring has been changed.

## 1. Working Pi gateway and network equipment

![Working Pi gateway and adjacent network equipment](images/01-working-pi-gateway-and-network.jpg)

The Raspberry Pi and its expansion board are visible toward the upper left, beside the Ethernet switch and above the mini PC. The owner confirms that the Pi-to-RV-C connection is operational. The exact CAN board model and terminal markings are not readable here, so a close-up of the cable termination is still needed for the Waveshare wiring map.

## 2. Electrical distribution area

![Electrical distribution area with RV-C taps, orange network cabling and DC distribution hardware](images/02-electrical-distribution-area.jpg)

This view shows the existing network wiring and common taps in the coach's electrical area. It records the physical arrangement without asserting a bay number or a G12 model label that is not visible.

## 3. RV-C common drop tap

![RV-C common drop tap with V-minus, CAN-L, CAN-H and V-plus labels](images/03-rvc-common-drop-tap.jpg)

The tap label reads **COMMON DROP TAP**. In the orientation shown, the orange terminal labels run left to right:

| Printed label | Signal |
|---|---|
| V- | RV-C network power return/reference |
| CAN L | CAN low |
| CAN H | CAN high |
| V+ | RV-C network positive supply |

This label order belongs to the orange terminal. It is **not** the numbered pin order of the separate 3M Mini-Clamp plug.

The appearance matches the **G3 Common Tap 70970** and **Wago connector 70094** pictured in [Firefly's Network Troubleshooting Guide, page 6](https://www.fireflyint.com/assets/d9/c9/d9c971c5-0501-47a5-bb04-c30754cca328/Network%20Troubleshooting%20Guide%20revision%202.pdf#page=6). Those part numbers are a visual identification; they are not legible model-number readings from this coach.

A green LED is illuminated. A still photo cannot establish whether it is steady or flashing or prove overall network health.

## Waveshare migration plan

1. Leave the working Pi and coach wiring connected while documenting the existing installation.
2. Photograph the existing RV-C cable's termination on the Pi CAN board, including readable terminal labels and board model/chip markings.
3. Identify CAN-H, CAN-L, network reference and any power conductors by the actual terminal labels and appropriate continuity checks with power removed. Do not transfer positions by wire color or connector orientation alone.
4. If replacing the Pi, preserve the working coach-side connector and adapt the gateway end of its existing lead to the Waveshare's documented terminals. Reuse is conditional on suitable cable length, condition and termination.
5. Keep the coach RV-C V+ conductor unused in the separately powered Waveshare design. A lead that supplies power to the Pi must not be transferred wholesale to CAN signal terminals. Verify the Waveshare's isolated CAN reference terminal before wiring.
6. Configure and bench-test the Waveshare, then perform the planned changeover. Preserve the existing network termination; adding a parallel drop requires a separately confirmed connection point.

The current photos do not establish the complete Pi CAN terminal pinout or confirm a spare drop socket. They do establish the working connection reported by the owner, which supersedes earlier uncertainty about whether the Pi was a CAN gateway.

## Publication notes

All three images retain their original 1080 x 1440 pixels and compressed image data. EXIF/XMP/comment metadata was removed from the public copies; the original saved attachments remain unchanged.

- [Project overview](README.md)
- [Connector location guide](connector-location.md)
- [Waveshare installation guide](Aspire_RVC_Complete_Guide.md)
