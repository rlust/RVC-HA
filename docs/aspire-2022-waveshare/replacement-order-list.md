# Aspire CAN bus parts and connections

**Hold purchase for Pi replacement.** The firmware only listens. Keep the Pi and its wiring intact. This budget covers a separate monitoring drop if a compatible port is free.

## CAN bus order

| Qty | Item | Budget |
|---:|---|---:|
| 1 | [Firefly 70077A, 6 ft plug/plug drop assembly](https://www.fireflyint.com/products/70077a-6-ft-plugplug-drop-cable-assembly) | $25 allowance pending quote |
| 1 set | Two CAN data terminations plus one possible reference termination, sized to the delivered wire and terminal. Include two individual insulating caps and strain relief. | Included in $12 supplies below |
| | **Controller, rail, stops and cable** | **$73.02** |
| | **With power and installation supplies** | **$100.22** |

Reuse spare Ethernet and USB data cables. Add $12 if both are needed. Shipping and tax extra. [Order form](Aspire_RVC_Order_Form.html) • [CSV](Aspire_RVC_Order_List.csv)

### Before ordering

Confirm with Firefly that the cable mates with a free keyed 3M Mini drop socket on the [pictured common tap](installation-photos.md). The pictures do not establish a spare socket. The orange Wago terminal is different. If full, confirm a compatible expansion tap and revised quote before purchase. Do not remove a terminator or displace an existing device. No extra loose plugs or CAN adapter are budgeted.

### Wiring for a separate drop

1. Measure first. With the new cable disconnected at both ends, retain the factory plug at the tap end. If three feet suffices, dividing the cable at the midpoint provides two pigtails. Keep the pair twisted up to the terminals. Never cut the working lead.
2. Verify each wire against the [Firefly diagrams](https://www.fireflyint.com/assets/d9/c9/d9c971c5-0501-47a5-bb04-c30754cca328/Network%20Troubleshooting%20Guide%20revision%202.pdf) and continuity of the disconnected cable. Do not infer pin numbers from the orange block.

| Firefly convention | [Waveshare](https://docs.waveshare.com/ESP32-S3-POE-ETH-8DI-8DO) destination |
|---|---|
| White • CAN H | CAN H |
| Blue • CAN L | CAN L |
| Black • V− | Only a manufacturer-confirmed isolated CAN reference. Insulate separately pending confirmation. Never guess a ground. |
| Red • V+ | Insulate individually. Use separate fused house power. |

3. Verify the isolated reference arrangement with the board documentation before connecting. Have a qualified installer isolate power and verify the circuit is de-energized before panel work. Leave the extra 120 Ω termination off for a drop. Secure and inspect wiring before restoring power.
4. Keep ESPHome in LISTENONLY at 250 kbps. Compare reception with the Pi. Before retiring it, inventory running services, MQTT broker and topics, Node-RED flows, HA entities and automations. Require verified status, command feedback, failure handling and rollback for each function. Frame counts alone do not establish compatibility.

## Core order

| Quantity | Item | Supplier / link | Budget USD |
|---:|---|---|---:|
| 1 | Waveshare ESP32-S3-POE-ETH-8DI-8DO, SKU 32108 | [Waveshare](https://www.waveshare.com/product/esp32-s3-poe-eth-8di-8do.htm) | 42.99 |
| 1 | Mean Well TS35/7.5-200, 200 mm long DIN rail | [TRC Electronics](https://www.trcelectronics.com/products/mean-well-ts35-7-5-200) | 3.95 |
| 2 | Altech CA802 DIN-rail end stops | [Jameco 2478471](https://www.jameco.com/z/CA802-Altech-DIN-Terminal-Block-End-Stop-Fits-35mm-DIN-Rails-32x45x8-mm-Gray_2478471.html) | 1.08 total |
| | **Core subtotal** | Before shipping and tax | **48.02** |

Choose the exact **8DI-8DO / SKU 32108** model. It includes the DIN-rail enclosure and isolated CAN interface. A separate ESP32, CAN transceiver or relay board is unnecessary. Check physical mounting clearance before fitting the 200 mm rail; the 175 mm controller plus two 8 mm end stops nominally uses 191 mm.

## Power and installation supplies, if not already on hand

For the separately fused coach house-12V power design:

| Quantity | Item | Price basis | Budget USD |
|---:|---|---|---:|
| 1 | Littelfuse 0FHA0001ZXJ inline ATO/ATC fuse holder | [Waytek 46447](https://www.waytekwire.com/product/littelfuse-0fha0001zxj-ato-atc-in-line-fuse); prior indexed price, verify checkout | 5.20 |
| 2 | 1 A standard ATO/ATC blade fuses: one installed and one spare | Allowance; verify holder/pack compatibility | 2.00 total |
| 1 pack | 16 AWG stranded red/black power pair, budget six feet of two-conductor cable | Allowance | 8.00 |
| 1 lot | Ferrules/crimps, heat shrink, cable clamps/ties, labels and mounting screws | Allowance | 12.00 |
| | **Additional supply allowance** | | **27.20** |
| | **Subtotal excluding cable** | Before shipping and tax | **75.22** |

A suitable house-power feed and return remain to be selected. The 1 A fuse is the initial gateway-only design choice; verify actual startup/current and wiring. The holder's 20 A maximum rating does not mean installing a 20 A fuse. A suitable existing IEEE 802.3af PoE source is an alternative power method; the pictured switch's PoE capability has not been established. Do not buy a PoE injector unless that alternative is selected.

