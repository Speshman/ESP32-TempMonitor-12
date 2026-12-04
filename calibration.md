# DS18B20 probe calibration

Start by comparing the probes with a reference thermometer and applying one fixed offset per probe. Use temperatures that matter for your installation. The six-probe prototype used a Habor digital thermometer as a practical reference. Agreement with a household thermometer is a comparison, not a traceable laboratory calibration.

## Choose a reference thermometer

Look for a stated accuracy across the temperature range you plan to measure. Resolution tells you the smallest step the display can show. A display that reads to 0.1 °C can still be off by considerably more. Record the reference model and its stated accuracy if available. Allow for that uncertainty when deciding what differences are worth correcting.

## Identify and prepare the probes

1. Use the [discovery configuration](../esphome/discovery.yaml) and identify one probe at a time. With power off, connect a single probe to the intended port, then power up and record its 1-Wire ROM address. Label the cable at the connector and the probe end.
2. Repeat for the remaining probes. The three ports on a bus are electrically parallel, so the log identifies a bus and an address. Your labels establish the physical port assignment.
3. Connect all the probes and use the [example configuration](../esphome/example.yaml) with the real addresses and all offsets set to zero. Check that each probe reports under the expected name.
4. Immerse only probe tips rated for immersion. Keep cable joints, plugs, and electronics dry.

## Compare in stirred water

1. Prepare a bath and stir gently to keep the temperature even. Keep the probe tips and the reference's sensing tip close together at a similar depth. Leave space between tips and keep them off the sides and bottom of the container. Follow the reference thermometer's immersion instructions.
2. Wait until the readings settle, then record several readings from the reference and each probe over the same interval. Average the stable readings for each instrument. If the bath is changing noticeably, let it stabilise and repeat.
3. Repeat at temperatures that span the intended use. The points below are examples. For room-temperature, warm and hot baths, use the measured reference temperature rather than the nominal target.

| Example bath | Approximate target |
| --- | --- |
| Ice-water slush | 0 °C |
| Room-temperature water | 20 °C |
| Warm water | 40 °C |
| Hot water | 60 °C |

For an ice-water check, pack an insulated container with crushed ice made from distilled water. Add just enough chilled distilled water to fill the gaps and make a dense slush. Stir and let it settle. Keep ice present throughout the check, with no large pool of meltwater. Immerse the sensing tips in the middle of the slush, away from the walls and base. Use a stable container and handle hot water carefully.

## Calculate and apply a fixed offset

**Offset = reference temperature − uncorrected probe temperature**

Add a positive offset when a probe reads low and a negative offset when it reads high.

| Probe | Reference | Uncorrected reading | Offset |
| --- | ---: | ---: | ---: |
| A1 | 40.0 °C | 39.5 °C | +0.5 °C |
| A2 | 40.0 °C | 40.3 °C | −0.3 °C |
| A3 | 40.0 °C | 40.1 °C | −0.1 °C |

In the A1 sensor block, set:

```yaml
    filters:
      - offset: 0.5
```

For A2 use `offset: -0.3`. The offset is applied to every reported temperature from that probe. The values above are worked examples. Measure your own probes before choosing corrections.

## Decide whether you need more than one point

Use a single fixed offset if the probe is repeatable and its error is similar at the temperatures you care about. For a narrow operating range, calibrate near the normal operating temperature. At a different temperature the error can change, so verify at several relevant points before applying a correction across a wide range.

If repeated measurements show a consistent change in error with temperature, ESPHome's [linear calibration filter](https://esphome.io/components/sensor/#calibrate-linear-filter) can map measured values to reference values. Use stable points spanning the range and verify at an independent temperature. Replace a probe that jumps around, drops out, or needs a large or erratic correction after you have checked the wiring, bath uniformity and reference. Avoid extrapolating a calibration beyond the measured range.

## Calibration record

Record the date, reference model and stated accuracy. Copy a row for each probe and test temperature. In the final column, record the corrected reading, its residual difference from the reference, and whether it meets your own acceptance limit.

| Probe label | Bus | 1-Wire ROM address | Reference °C | Raw probe °C | Calculated offset °C | Selected offset °C | Verification |
| --- | --- | --- | --- | --- | --- | --- | --- |
| | | | | | | | |
| | | | | | | | |
| | | | | | | | |

## Verify before installation

With the offsets applied, repeat the comparison at the calibration point and at least one other relevant temperature. Use several stable readings again. Record the remaining difference and decide whether it is acceptable for your application, allowing for the reference's uncertainty.

A water-bath comparison checks the probe and its reported reading. On a heating pipe, poor contact, a loose probe, or inadequate insulation can introduce a separate error. Secure the tip against the pipe and insulate it from room air where appropriate, then verify the installed reading before changing the calibration.

Further reading: [ESPHome sensor filters](https://esphome.io/components/sensor/) and [NIST thermometer verification guidance](https://www.nist.gov/pml/sensor-science/mercury-thermometer-alternatives/verification-methods-alternative-thermometers).
