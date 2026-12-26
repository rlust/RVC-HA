# 2022 Aspire RV-C gateway

Prepared for Randy | December 25, 2026 | Revision 1.0

Chosen hardware: Waveshare ESP32-S3-POE-ETH-8DI-8DO, SKU 32108. Use its integrated isolated CAN interface and Ethernet connection to your existing Aspire Home Assistant. A separate ESP32, CAN transceiver, Raspberry Pi, CAN HAT, memory card or relay board is unnecessary. [5-7]

What is ready: a sourced parts/order list, installation design, complete passive ESPHome configuration, credential template and device-mapping worksheet. What is still pending: a photo/physical check of the open coach port and delivered board reference terminal, installation and live coach-message mapping. This is not represented as a finished controller for every Aspire function.

Budget: $112.22 in parts using the allowances shown, plus an estimated $20-$35 combined shipping and destination tax. Reserve about $160 total as a planning allowance, not a vendor quote. Labor, tools and future custom control implementation are excluded. Nothing has been ordered.

Connector finding: the supported candidate is the 4-pin 3M Mini-Clamp II plug, 37104-A165-00E MB (DigiKey 3M9010-ND). Entegra TSB 22-068 covers certain 2020-2022 Aspire coaches and specifies a 4-way 3M IDC plug, Jayco 0230430. Aqua-Hot documents the 3M manufacturer number for RV-C. These establish the connector family, not a VIN-specific confirmation of your open port. [1-3]

Preferred cable: Firefly 70077A, a six-foot factory plug/plug drop cable. Cut it at its midpoint and preserve both factory plugs. Use one three-foot lead and save the other. The $25 cable budget is an allowance because Firefly did not expose a price in the retrieved page. Do not order a loose 3M connector as well unless you want an additional spare. [4]

Before buying the coach cable: inspect an unused 3M network/drop socket on the Firefly installation and compare its key/latch and four contacts. The Entegra bulletin identifies the passenger-side electrical distribution area and G12; exact location and open-port availability on your floorplan are unverified. A differently keyed service/Molex connector requires its own matching harness. Do not force the 3M plug or substitute an engine diagnostic connection. [1]

# Parts and purchase worksheet

Prices were researched December 25, 2026. Listed/indexed prices are references, not checkout quotes; stock and shipping remain subject to the seller. Generic supplies are explicitly budget allowances. Use the linked HTML order worksheet to edit quantities/prices and record shipping and tax. It performs no checkout or payment.

Choose the exact DO model, SKU 32108. Similar 8RO relay units and small Ethernet-only boards have different hardware/configurations. The included eight digital outputs are transistor outputs, not dry-contact relays, and are not used in this solution. [5-7]

Base quantities include one spare fuse and a spare three-foot RV-C pigtail obtained from the same factory cable. Remove Ethernet/USB cables and consumables from the order if already on hand. Optional loose connector: 37104-A165-00E MB, $4.10 indexed each, not in the base total. [15]

Existing equipment assumed: working Aspire Home Assistant with ESPHome Device Builder or another supported ESPHome builder, an available Ethernet LAN port, a multimeter, wire cutters/stripper, ferrule/crimp tools, screwdriver and suitable drill. If any are absent, add them before treating this as a complete purchase.

Power design: a separately fused coach HOUSE 12V branch feeds the board input. The RV-C red wire is not a power source for this design. The branch must have a suitable accessible positive feed and matching negative return, adequate capacity and an approved connection. If that feed is unavailable, use an IEEE 802.3af PoE supply option instead and revise the order; never apply 12V to an ordinary Ethernet port. [6]

| Qty | Part | Unit USD | Extended USD | Basis |
|---:|---|---:|---:|---|
| 1 | [Waveshare ESP32-S3-POE-ETH-8DI-8DO / 32108](https://www.waveshare.com/product/esp32-s3-poe-eth-8di-8do.htm) | 42.99 | 42.99 | Listed; verify checkout |
| 1 | [Firefly 6 ft plug/plug drop cable / 70077A](https://www.fireflyint.com/products/70077a-6-ft-plugplug-drop-cable-assembly) | 25.00 | 25.00 | Allowance; quote required |
| 1 | [35 mm DIN rail, 200 mm long / Mean Well TS35/7.5-200](https://www.trcelectronics.com/products/mean-well-ts35-7-5-200) | 3.95 | 3.95 | Listed; verify checkout |
| 2 | [DIN rail end stop, 8 mm / Altech CA802 / Jameco 2478471](https://www.jameco.com/z/CA802-Altech-DIN-Terminal-Block-End-Stop-Fits-35mm-DIN-Rails-32x45x8-mm-Gray_2478471.html) | 0.54 | 1.08 | Listed; verify checkout |
| 1 | [Inline ATO/ATC blade fuse holder / Littelfuse 0FHA0001ZXJ / Waytek 46447](https://www.waytekwire.com/product/littelfuse-0fha0001zxj-ato-atc-in-line-fuse) | 5.20 | 5.20 | Indexed price; verify checkout |
| 2 | 1 A standard ATO/ATC blade fuse / Littelfuse 0287001.PXCN or equivalent | 1.00 | 2.00 | Allowance |
| 1 | 16 AWG stranded red/black power wire / 6 ft two-conductor pack | 8.00 | 8.00 | Allowance |
| 1 | Cat6 Ethernet patch cable / Route-length cable, budget 10 ft | 6.00 | 6.00 | Allowance |
| 1 | USB data cable to USB-C / Match the setup computer port | 6.00 | 6.00 | Allowance |
| 1 | Installation consumables / Ferrules, insulated crimps, heat shrink, cable clamps, ties, labels and mounting screws | 12.00 | 12.00 | Allowance |

Parts subtotal: **$112.22**. Shipping estimate $20-$35, tax extra. No order submitted.

# Wiring and DIN mounting

Mount in a dry, protected interior service space near the confirmed RV-C tap. Allow about 250 x 150 mm of service area plus cable bend/depth clearance; verify the delivered enclosure before drilling. The controller footprint is approximately 175 x 90 mm. A 200 mm TS35 rail nominally fits the controller and two 8 mm end stops; use a longer rail if the physical clip layout needs more space. [6,12,13]

Power off the new branch and coach network as appropriate before terminating wires. Disconnect alternate supplies, including USB and PoE. Identify wires by connector pin continuity and documentation, not color alone. Use the manufacturer contact numbering; a mating-face view mirrors a wire-insertion view.

RV-C PIN 1, normally RED: +12V network power. Keep the cable conductor fully insulated and unconnected at the Waveshare end. Do not connect it to the board power terminal, CAN-H or CAN-L. [2,11]

RV-C PIN 2, normally WHITE: CAN-H. Connect to the terminal labeled CAN H / CAN-H on the Waveshare. RV-C PIN 3, normally BLUE: CAN-L. Connect to CAN L / CAN-L. Maintain the factory twisted data pair close to the terminals. [2,11]

RV-C PIN 4, normally BLACK: network reference/PS-. Connect only to the isolated CAN bus-side reference if that reference is exposed and identified on the delivered revision. Verify the board diagram and label before making this connection. Do not substitute power-input minus, digital-input/output ground or a random GND terminal. If the isolated reference cannot be positively identified, stop that connection and obtain Waveshare wiring guidance. This terminal check remains open; a schematic proving all ground relationships was not available. [6]

BOARD POWER: HOUSE +12V -> inline holder with a 1 A ATO/ATC fuse near the source -> board 7-36V input positive. HOUSE negative -> board power-input negative. Use the separate 16 AWG power pair. The starting fuse choice is 1 A for the gateway only; confirm normal startup/current before any change. A fuse limits current; it is not an overvoltage protector. [6,14]

NETWORK: board RJ45 -> Aspire LAN switch/router using the Cat6 cable. This is ordinary Ethernet. Never plug Ethernet into a Firefly CAN/network socket just because it has a familiar connector. Leave digital I/O, RS485 and unused wires disconnected.

TERMINATION: keep the Waveshare CAN 120-ohm jumper OFF when adding a drop to the existing coach network. Retain both factory trunk terminators. With ALL network power off and verified zero voltage, roughly 60 ohms across CAN-H and CAN-L is the expected two-terminator result. Treat this as a diagnostic indication, not proof of correct wiring. Never measure resistance on a powered bus. [6,10]

# ESPHome installation

The supplied aspire-rvc.yaml is the full gateway configuration. It uses ESP-IDF, 16 MB flash, octal PSRAM, W5500 Ethernet with DHCP and native encrypted ESPHome API. No MQTT broker or external component is required for this commissioning configuration. [6-9]

Verified Ethernet GPIOs: CLK15, MOSI13, MISO14, CS16, INT12 and RESET39. CAN TX is GPIO2; CAN RX is GPIO3. The Wi-Fi-only Waveshare model has different CAN pins, so its configuration must not be copied. GPIO3 is a strapping pin; the documented board wiring uses it. Do not add pull-up/down resistors to that pin. [6,7]

1. In Aspire Home Assistant, open ESPHome Device Builder. Back up the existing ESPHome configuration. Create/import the supplied file as aspire-rvc.yaml. Use ESPHome 2026.12.2 or newer; revalidate if the installed version differs.

2. Merge secrets.example.yaml keys into the existing secrets.yaml; do not overwrite other devices' secrets. Replace BOTH placeholders. The API key must be a unique 32-byte key encoded as base64; generate it locally or use the ESPHome key generator. Use a distinct OTA password. No real credentials are included in this packet.

3. Keep the RV-C lead disconnected for first flash. Use a data-capable USB-C cable to the Mac/setup computer. Run Validate, then Install using the computer/manual-download method available in your ESPHome version. First firmware must be the factory/merged image for USB flashing; later network updates use the OTA image. If USB does not enumerate, use the documented BOOT/reset procedure for this board.

4. Connect Ethernet and power using one documented supply method. After a successful flash, confirm the DHCP address in the router or ESPHome logs. Reserve that DHCP lease. In Home Assistant add the discovered ESPHome device, or enter its IP and API encryption key manually. Use your Aspire instance.

5. After the wiring checks on page 3, power down, attach the RV-C pigtail and restore power. Watch for the CAN setup success message and RV-C received-frames count increasing. Confirm the original Firefly screen and switches still work. If coach behavior changes, power off and unplug the added RV-C lead.

6. Confirm Gateway connected, RV-C traffic present and IP address entities. The traffic indication means extended CAN frames were received in the last 10 seconds; it does not prove that a particular appliance is healthy or that its messages have been decoded.

7. OTA updates use the same local Ethernet/IP connection. API reboot timeout is disabled so an unavailable Home Assistant host does not repeatedly reboot the monitor. Keep the existing factory controls available when Home Assistant or the gateway is offline.

# Discovery, mapping and future controls

This release is receive-only: 250 kbps, extended frames, LISTENONLY mode and no transmit queue. The configured can_id: 0 is only a required ESPHome field here; it is not an assigned RV-C source address. ESPHome disables CAN transmission and acknowledgments in this mode. No coach commands, source address claiming or replay actions are included. [8,9]

To capture: open ESPHome logs while connected over Ethernet. In Home Assistant turn on Capture RV-C frames. Capture automatically turns off after 120 seconds. Set Capture DGN filter to -1 for all DGNs and Capture source filter to -1 for all sources. Filters accept DECIMAL values, while log lines display hexadecimal. For example, 0x1FEDA is decimal 130778.

Each line contains RX ID, DGN, SA, LEN and raw DATA. The DGN is extracted from ID bits 24-8 and source from bits 7-0. The monitor does not label any data byte as an instance without consulting that DGN's field definition. [9,10]

Capture logging is capped at 50 matching frames per second. Capture omitted frames counts omissions caused by this limiter only, not hardware receive loss. Apply a DGN/source filter if it increases. The 128-frame receive queue and logger are not a lossless recorder; use a dedicated CAN capture tool if unfiltered timing/completeness is needed.

Create a baseline with all selected functions steady. Then operate one factory light at a time: off, on, low brightness and high brightness, leaving several seconds between changes. Record timestamps, changing DGNs, source and payload in Aspire_RVC_Device_Map.csv. Repeat to separate commands from periodic status. Begin with ordinary interior lighting.

For tanks, voltage and temperature, compare the raw values against the factory display at several readings before choosing scaling or unavailable-value rules. Do not assume that all equipment broadcasts standard RV-C messages or that instance numbers from another Aspire/floorplan apply to this coach.

After mapping, implement named read-only sensor entities using verified DGN fields, scaling and stale-data timeouts. Then implement selected commands with a unique source address/address-claim behavior as required, documented message formats, bounded send rates and status confirmation. Changing LISTENONLY to NORMAL alone does not create a valid controller.

Control acceptance: a command must operate only the intended light; status must follow factory-switch changes; disconnecting the gateway must preserve factory control; reboot must not activate loads; unavailable/stale data must be visible. Active control, slides, awnings, locks, generator start, Aqua-Hot and safety interlocks are not implemented by the supplied file. Factory controls remain the operational path until each intended function is separately verified.

# Commissioning and troubleshooting

Bench acceptance: ESPHome validation passes with real local secrets; firmware compiles; USB flashing succeeds; Ethernet obtains a lease; native API connects; OTA update succeeds. These are installation checks, not all completed tests in this packet.

Coach acceptance: verify plug/key, unused port, board revision, CAN reference terminal, input polarity, branch fuse, isolated red wire, short drop and no added termination. Confirm increasing received frames, capture useful messages, record device mappings and verify factory operation after connection and after removal.

No Ethernet: check link LEDs, cable, active LAN port, DHCP and exact W5500 GPIOs. No API discovery: use the DHCP IP and correct API key. No RV-C frames: check that the coach network is powered, the correct bus is selected, H/L/reference connections are verified, the CAN jumper is off, and ESPHome logs show successful CAN setup. Do not try random pins or transmit probes.

USB trouble: try a known data cable and the board BOOT/reset procedure. Repeated resets: inspect supply voltage at the board during startup, fuse connections and wiring; do not power from the RV-C red conductor. Gateway appears healthy but no appliance entities: expected for this release; only diagnostic entities are configured until the mapping/decoder stage is completed.

Rollback: power down the new branch, unplug only the added drop lead, insulate/store it and verify factory controls. The gateway is a parallel network addition; no factory device or terminating resistor should have been removed.

Validation status: ESPHome 2026.12.2 accepted the supplied configuration and generated C++ successfully using temporary local test credentials. A full ESP-IDF toolchain build also passed. Details are recorded in VALIDATION.txt. Firmware binaries are deliberately omitted because the validation build uses temporary test credentials; build locally with your own secrets before flashing. No hardware, connector fit, bus wiring, runtime capture, OTA update or coach controls have been tested. Do not flash another person's firmware image or reuse the temporary validation credentials.

# Full ESPHome configuration

```yaml
# 2022 Entegra Aspire: passive RV-C commissioning gateway.
# Hardware: Waveshare ESP32-S3-POE-ETH-8DI-8DO, SKU 32108 ONLY.
# No CAN commands or coach device instance numbers are assumed.
# Put your own credentials in ESPHome's secrets.yaml before installing.
esphome:
  name: aspire-rvc
  friendly_name: Aspire RV-C
  min_version: 2026.12.2

esp32:
  board: esp32-s3-devkitc-1
  flash_size: 16MB
  framework:
    type: esp-idf

psram:
  mode: octal
  speed: 80MHz

logger:
  hardware_uart: USB_SERIAL_JTAG
  level: INFO

api:
  encryption:
    key: !secret aspire_rvc_api_key
  reboot_timeout: 0s

ota:
  - platform: esphome
    password: !secret aspire_rvc_ota_password

ethernet:
  type: W5500
  clk_pin: GPIO15
  mosi_pin: GPIO13
  miso_pin: GPIO14
  cs_pin: GPIO16
  interrupt_pin: GPIO12
  reset_pin: GPIO39

globals:
  - id: received_frames
    type: uint32_t
    restore_value: no
    initial_value: '0'
  - id: last_frame_at
    type: uint32_t
    restore_value: no
    initial_value: '0'
  - id: capture_window_at
    type: uint32_t
    restore_value: no
    initial_value: '0'
  - id: capture_window_count
    type: uint32_t
    restore_value: no
    initial_value: '0'
  - id: capture_omitted
    type: uint32_t
    restore_value: no
    initial_value: '0'

number:
  - platform: template
    name: Capture DGN filter
    id: capture_dgn
    entity_category: diagnostic
    min_value: -1
    max_value: 131071
    step: 1
    initial_value: -1
    restore_value: false
    optimistic: true
    mode: box
  - platform: template
    name: Capture source filter
    id: capture_source
    entity_category: diagnostic
    min_value: -1
    max_value: 255
    step: 1
    initial_value: -1
    restore_value: false
    optimistic: true
    mode: box

switch:
  - platform: template
    name: Capture RV-C frames
    id: capture_frames
    entity_category: diagnostic
    optimistic: true
    restore_mode: ALWAYS_OFF
    on_turn_on:
      - script.execute: capture_timer

script:
  - id: capture_timer
    mode: restart
    then:
      - delay: 120s
      - switch.turn_off: capture_frames

canbus:
  - platform: esp32_can
    id: rvc_bus
    tx_pin: GPIO2
    rx_pin: GPIO3
    can_id: 0
    use_extended_id: true
    bit_rate: 250kbps
    mode: LISTENONLY
    rx_queue_len: 128
    tx_queue_len: 0
    on_frame:
      - can_id: 0
        can_id_mask: 0
        use_extended_id: true
        remote_transmission_request: false
        then:
          - lambda: |-
              const uint32_t now = millis();
              id(received_frames)++;
              id(last_frame_at) = now;
              const uint32_t dgn = (can_id >> 8) & 0x1FFFF;
              const uint8_t source = can_id & 0xFF;
              if (!id(capture_frames).state) return;
              const int filter_dgn = (int) id(capture_dgn).state;
              const int filter_source = (int) id(capture_source).state;
              if (filter_dgn >= 0 && dgn != (uint32_t) filter_dgn) return;
              if (filter_source >= 0 && source != filter_source) return;
              if ((uint32_t)(now - id(capture_window_at)) >= 1000) {
                id(capture_window_at) = now;
                id(capture_window_count) = 0;
              }
              // Bounded diagnostic logging, not a lossless CAN recorder.
              if (id(capture_window_count)++ >= 50) {
                id(capture_omitted)++;
                return;
              }
              std::string payload;
              for (auto value : x) payload += str_sprintf("%02X ", value);
              ESP_LOGI("rvc", "RX ID=%08lX DGN=%05lX SA=%02X LEN=%u DATA=%s",
                       (unsigned long) can_id, (unsigned long) dgn,
                       source, (unsigned) x.size(), payload.c_str());

binary_sensor:
  - platform: status
    name: Gateway connected
    entity_category: diagnostic
  - platform: template
    name: RV-C traffic present
    entity_category: diagnostic
    lambda: |-
      return id(received_frames) != 0 &&
             (uint32_t)(millis() - id(last_frame_at)) < 10000;

sensor:
  - platform: uptime
    name: Uptime
    entity_category: diagnostic
  - platform: template
    name: RV-C received frames
    entity_category: diagnostic
    accuracy_decimals: 0
    state_class: total_increasing
    update_interval: 10s
    lambda: return id(received_frames);
  - platform: template
    name: RV-C last frame age
    entity_category: diagnostic
    unit_of_measurement: s
    accuracy_decimals: 1
    update_interval: 5s
    lambda: |-
      if (id(received_frames) == 0) return NAN;
      return (uint32_t)(millis() - id(last_frame_at)) / 1000.0f;
  - platform: template
    name: Capture omitted frames
    entity_category: diagnostic
    accuracy_decimals: 0
    state_class: total_increasing
    update_interval: 10s
    lambda: return id(capture_omitted);

text_sensor:
  - platform: ethernet_info
    ip_address:
      name: IP address
      entity_category: diagnostic

# All eight physical outputs remain unconfigured and must be left unwired.
# This file provides monitoring and message discovery, not coach control.

```

# Source register

1. [Entegra TSB 22-068, July 2022](https://static.nhtsa.gov/odi/tsbs/2022/MC-10216062-0001.pdf) - Covers certain 2020-2022 Aspire coaches; specifies a 4-way 3M IDC plug, Jayco 0230430. Passenger-side distribution panel and G12 are identified.
2. [Aqua-Hot 400D installation manual, revision 220504](https://library.aquahot.com/wp-content/uploads/2022/04/AHE-400-D02-Installation-Manual.pdf) - PDF pages 17-18: RV-C pin functions and 3M 37104-A165-00E-MB mating housing. This establishes a connector reference, not which Aqua-Hot model Randy owns.
3. [3M Mini-Clamp II product](https://www.3m.com/3M/en_XW/p/d/v000127135/) - Manufacturer reference for the 4-position 37104-A165-00E MB plug.
4. [Firefly factory cable 70077A](https://www.fireflyint.com/products/70077a-6-ft-plugplug-drop-cable-assembly) - Six-foot plug/plug RV-C drop cable. Price not exposed in the retrieved product page; quote required.
5. [Waveshare purchase page, SKU 32108](https://www.waveshare.com/product/esp32-s3-poe-eth-8di-8do.htm) - Listed one-unit price $42.99; lower prices shown on category pages are quantity breaks.
6. [Waveshare technical documentation](https://docs.waveshare.com/ESP32-S3-POE-ETH-8DI-8DO) - Isolated CAN, W5500 Ethernet, IEEE 802.3af PoE, 7-36V input, DIN enclosure and GPIO assignments.
7. [ESPHome exact-board example](https://devices.esphome.io/devices/waveshare-esp32-s3-eth-8di-8do/) - Reference for Ethernet, ESP32-S3 memory and CAN setup; its sample CAN rate is not the RV-C rate.
8. [ESPHome ESP32 CAN](https://esphome.io/components/canbus/esp32_can/) - LISTENONLY disables transmission and acknowledgments; ESP32-S3 supports 250 kbps.
9. [ESPHome CAN frame automation](https://esphome.io/components/canbus/) - Extended-ID matching, masks and frame callbacks.
10. [SilverLeaf RV-C primer](https://silverleafelectronics.com/wp-content/uploads/2021/10/RV-C-Primer.pdf) - RV-C network structure, DGN/instance concepts and the two trunk terminating resistors.
11. [LibreCoach cable assembly](https://librecoach.com/build/can-cable/) - Factory-style 3M insertion order from latch end: red, white, blue, black.
12. [TRC: Mean Well TS35/7.5-200](https://www.trcelectronics.com/products/mean-well-ts35-7-5-200) - 200 x 35 x 7.5 mm rail; listed $3.95.
13. [Jameco: Altech CA802](https://www.jameco.com/z/CA802-Altech-DIN-Terminal-Block-End-Stop-Fits-35mm-DIN-Rails-32x45x8-mm-Gray_2478471.html) - 8 mm wide TS35 end stop; listed $0.54 each.
14. [Waytek: Littelfuse 0FHA0001ZXJ](https://www.waytekwire.com/product/littelfuse-0fha0001zxj-ato-atc-in-line-fuse) - ATO/ATC fuse holder; indexed one-unit price $5.20. The holder rating is not the fuse rating to install.
15. [DigiKey: optional loose connector](https://www.digikey.com/en/products/detail/3m/37104-A165-00E-MB/1855697) - 3M9010-ND, 20-24 AWG connector; indexed $4.10 each. Not needed when buying the factory cable.