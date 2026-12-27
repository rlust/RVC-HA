# 2022 Aspire: Waveshare Ethernet RV-C gateway

Selected board: **Waveshare ESP32-S3-POE-ETH-8DI-8DO, SKU 32108**, with isolated CAN and a DIN-rail enclosure. This project adds an ESPHome native-API monitoring path to Aspire Home Assistant.

**Current status:** ESPHome 2026.12.2 configuration validation, C++ generation and full firmware compilation passed. Physical installation and coach-specific message mapping are pending. The supplied firmware is a passive listener; named appliance sensors and active controls have not been implemented or tested. This is a separate commissioning option alongside this repository's existing MQTT application, not a replacement for its backend.

## Current installation photos

[View the three installation photos](installation-photos.md), published with the owner's permission on December 27, 2026.

The owner confirms the current Pi-to-RV-C connection is working. For a Waveshare replacement, plan to reuse that existing coach-side lead after verifying the Pi CAN-board pinout and suitable termination. A spare network socket/new drop cable is only needed if the Waveshare is added in parallel or the existing lead cannot be reused.

## Start here

1. Review the [confirmed installation photos](installation-photos.md) and [connector/migration notes](connector-location.md).
2. Read the [complete installation and commissioning guide](Aspire_RVC_Complete_Guide.md) or [printable PDF](Aspire_RVC_Solution.pdf).
3. Review the [parts list CSV](Aspire_RVC_Order_List.csv) and [order worksheet HTML](Aspire_RVC_Order_Form.html). Download the HTML and open it locally in a browser; GitHub's file viewer does not run its calculator. Nothing has been ordered.
4. Copy [aspire-rvc.yaml](aspire-rvc.yaml) into ESPHome. Merge the keys in [secrets.example.yaml](secrets.example.yaml) into your existing local secrets file and replace both placeholders before building.
5. Use the [device mapping worksheet](Aspire_RVC_Device_Map.csv) when observing factory controls and messages.

## Current replacement shopping list

[What to order for the Waveshare replacement](replacement-order-list.md): **$48.02** for the controller, rail and end stops; **$75.22** with the listed power/installation-supply allowances, before shipping and tax. Reuse the working RV-C lead and existing suitable Ethernet/USB cables after checking the Pi-end wiring. This supersedes the cable quantities in the earlier all-new-parts budget below for a replacement installation.

## Original all-new-parts cost and readiness

The December 25, 2026 parts estimate is **$112.22**, plus shipping and tax; reserve about **$160** as a planning budget. The Firefly 70077A cable's $25 price is an allowance awaiting a quote. Other listed or estimated prices are labeled in the order list.

The candidate additional drop-cable connector is 3M 37104-A165-00E MB. For a Pi replacement, the working existing lead may avoid the $25 new-cable allowance; verify its CAN-board end before ordering another cable. For a parallel addition, confirm an available socket/keying first. Confirm the delivered board's isolated CAN reference terminal before making that connection. No source address, device instance or appliance command is guessed by the supplied configuration.

## Files and sources

- [Validation record and hardware-test limits](VALIDATION.txt)
- [Source register](sources.json)
- [Connector guide, updated December 27, 2026](connector-location.md)

The commissioning configuration is listen-only at 250 kbps with extended CAN IDs. Frame logging is limited to 50 matching messages per second and automatically stops after 120 seconds. It is not a lossless CAN recorder. Its diagnostic entities do not prove appliance health.

Keep secrets.yaml, firmware binaries, unapproved/private photos and build caches local. This directory's .gitignore excludes those files; the three explicitly approved publication copies are stored under images/. The example credentials are placeholders only.
