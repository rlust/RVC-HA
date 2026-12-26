# Finding the RV-C connection on a 2022 Entegra Aspire

Updated December 26, 2026. This is a photo-identification guide for adding the Waveshare ESPHome gateway. No connector on this particular coach has yet been visually confirmed.

## Where to start

**Start at the passenger-side electrical distribution compartment and look for the Firefly G12 panel.** This is the best model-year-supported starting point, rather than an assumed exact basement bay or interior cabinet.

Entegra's July 2022 service bulletin **22-068** covers certain 2020-2022 Aspire, Anthem and Cornerstone coaches. On PDF page 2, step 3, it locates the electrical distribution panel on the passenger side and identifies a tank-module network cable leading to G12. Page 5 shows a network harness returning to G12 and a SeeLevel monitor installed next to the Firefly panel. The bulletin does not specify a bay number or identify an available gateway socket for every floorplan.

[Open Entegra TSB 22-068, page 2](https://static.nhtsa.gov/odi/tsbs/2022/MC-10216062-0001.pdf#page=2). Use **Figure 4** to recognize the electrical area. The pictured tank sensor module is a landmark, not a part to remove or the desired spare port. The replacement procedure in the bulletin is not part of this gateway installation.

1. Use a flashlight and open the normal electrical service-compartment access door on the passenger side.
2. Look for a panel/module bearing **Firefly**, **G12**, or an adjacent numbered 12V circuit/load list.
3. Take a wide picture first, including the compartment and panel labels. If the G12 is not obvious, that picture is enough for the next identification step.
4. Without moving any plugs, look for a port marked **NET**, **NETWORK**, **RV-C**, or a nearby small network distribution/drop-tap block with spare sockets.
5. Photograph all visible small network connections and their labels. A socket shape and pin count still need confirmation even if the label says Network.

**The exact access door, G12 position, panel revision and spare socket on this particular 2022 Aspire remain unverified.** If there is no obvious Firefly panel, send the wide photo and the floorplan designation instead of dismantling equipment.

## Other locations to check if the first area is not accessible

These are secondary search locations, not confirmed placements on this 2022 coach:

| Location | What to look for | Evidence limit |
|---|---|---|
| Half-bath electrical cabinet/panel | Firefly G-series panel and a front port marked Network/NET | A 2020-published Aspire-owner guide documents a G6 here; the panel and location can differ on a 2022 floorplan. |
| Access panel above the entry door | Small RV-C drop-tap block with several plugs/sockets | Documented on the guide author's Aspire; not verified for this coach. |
| Under-bed service space | Network drop-tap block | Also documented on that author's Aspire; do not remove an occupied connector or assume its wiring topology applies here. |

[Firsthand Aspire location examples and photographs](https://myervin.com/how-to-connect-devices-to-the-rv-c-network). Read these as reference pictures of another Aspire, not a 2022 location guarantee. Prefer a visible, accessible open drop socket near the intended installation site.

## What the candidate connector looks like

The planned cable uses the **four-position 3M Mini-Clamp II** plug, manufacturer part **37104-A165-00E MB**. It is a small rectangular connector with four contacts and a retaining latch; the wire-entry cover is commonly blue. An existing mating socket can look different from the cable plug, so photograph the socket and a nearby occupied connector if available.

Entegra's bulletin lists a four-way 3M IDC plug under Jayco part **0230430**. The related 3M manufacturer number is documented as an RV-C mating housing in Aqua-Hot's installation manual. This supports the connector family; a photograph/physical comparison is still required before calling it a confirmed fit on this coach.

- [3M connector reference](https://www.3m.com/3M/en_XW/p/d/v000127135/)
- [Aqua-Hot connector/pin reference, PDF pages 17-18](https://library.aquahot.com/wp-content/uploads/2022/04/AHE-400-D02-Installation-Manual.pdf#page=17)
- [Planned Firefly 70077A six-foot plug/plug drop cable](https://www.fireflyint.com/products/70077a-6-ft-plugplug-drop-cable-assembly)

Some Firefly panels also have differently keyed service connections. A four-pin Molex-style port needs its own verified harness. Do not force the planned plug, use the chassis/engine diagnostic port, or treat a CAN network socket as Ethernet.

## The pictures to send

Please send these in the conversation; they do not need to be posted publicly on GitHub:

1. **Wide view:** the whole electrical compartment or cabinet, including the Firefly panel and surrounding labels.
2. **Panel identification:** a clear close-up of the Firefly model/revision label and any circuit/load list.
3. **Connector close-up:** the suspected NET/NETWORK port or drop-tap sockets, photographed straight-on with enough light to see the contacts, keying and latch. Include a nearby connected plug and its wire colors without unplugging it.
4. **Optional floorplan identification:** the model/floorplan designation, such as the designation on the coach paperwork. A VIN is not needed in a public photo.

A short video sweeping across the compartment can help if the camera cannot focus on the ports.

## For the photo visit only

- Leave every connector and terminating resistor in place. An apparently unused socket with a small fitted plug may be a terminator.
- Open normal service-access doors only. Do not remove mains breaker covers or reach around exposed energized wiring just to obtain a photograph.
- Do not cut the Firefly cable, probe contacts, add termination or connect the Waveshare during identification.
- Cover passwords, pairing codes or personal labels before sharing photos publicly. The repository contains no photos of this coach yet.

Once the photos confirm the panel and socket, record the exact location and annotate the selected open port. After the Waveshare arrives, verify its isolated CAN reference terminal and termination jumper before completing the wiring described in the [installation guide](Aspire_RVC_Complete_Guide.md).

## Project files

Return to the [Waveshare project overview](README.md) for the parts list, order worksheet, complete passive ESPHome configuration and commissioning limits.
