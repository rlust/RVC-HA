# What to order for the Waveshare replacement

Updated December 27, 2026. This list assumes the Waveshare replaces the **working Pi RV-C gateway**, rather than being added in parallel. Reuse the existing coach-side RV-C lead if its length, condition and gateway-end termination are suitable. Reuse an existing Ethernet cable and USB data cable if available.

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
| | **Parts total with these supplies** | Before shipping and tax | **75.22** |

A suitable house-power feed and return remain to be selected. The 1 A fuse is the initial gateway-only design choice; verify actual startup/current and wiring. The holder's 20 A maximum rating does not mean installing a 20 A fuse. A suitable existing IEEE 802.3af PoE source is an alternative power method; the pictured switch's PoE capability has not been established. Do not buy a PoE injector unless that alternative is selected.

Plan roughly **$100-$120 including a shipping/tax allowance**, subject to the actual destination, seller charges and supplies already owned. This is a planning budget, not a checkout quote.

## Hold off on these purchases

- **Firefly 70077A cable and loose 3M connectors:** the working Pi already has a coach-side connection. Check its gateway-end wiring before buying another lead.
- **Additional RV-C tap:** only needed if a parallel installation is selected and the existing network lacks a suitable available connection.
- **Ethernet or USB data cables:** reuse existing suitable cables.
- **Power converter:** not needed for an appropriate house-12V feed to this board's documented 7-36V input; the existing Pi's regulator is not assumed reusable.

The original $112.22 order worksheet is an earlier all-new-cable budget. This replacement list supersedes its default cable quantities for the replacement scenario. No order has been placed.

## Before the swap

Get a readable close-up of the existing CAN board's terminal labels, then verify CAN-H, CAN-L, reference and any Pi power conductors. Preserve the working Pi until the Waveshare is configured and bench-tested. The supplied ESPHome configuration is currently a passive monitor: it does **not** replace any active appliance controls the Pi may already provide.

- [Current installation photos](installation-photos.md)
- [Project overview](README.md)
- [ESPHome configuration](aspire-rvc.yaml)
