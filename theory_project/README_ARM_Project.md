# Instrument Cluster Project

## 1. Project overview

The Instrument Cluster project uses an ARM LPC21xx-family microcontroller to collect vehicle-related sensor information, respond to external switch inputs, indicate status through LEDs, and transmit data through a CAN bus.

The handwritten connection notes identify two CAN nodes, Node A and Node B. Node A has a temperature sensor, an ultrasonic sensor, three switches, and three LED outputs. The CAN connection links Node A and Node B.

> **Target-board note:** The source files include `lpc21xx.h` and LPC21xx peripheral registers. Confirm the exact MCU part number printed on the development board before final submission. Do not describe the target as LPC2129 unless that is the actual device used.

## 2. Project objectives

- Read an analogue temperature-sensor output using the ADC.
- Read an analogue input used for the speed value.
- Use an ultrasonic sensor to estimate distance and calculate a fuel percentage.
- Read three external switch inputs using external interrupts.
- Send sensor values and switch-status flags through CAN.
- Indicate the three switch-status flags using LEDs.
- Initialise UART0 for serial communication/debug output.

## 3. Hardware components

The following components are indicated by the supplied connection notes and source code:

- ARM LPC21xx development board for Node A
- Node B ARM/CAN board or CAN receiving node
- Analogue temperature sensor
- Ultrasonic sensor
- Three switches
- Three LEDs with suitable current-limiting resistors
- CAN transceivers for the CAN bus
- Suitable regulated power supplies and common ground
- UART-to-USB/serial interface, if serial monitoring is required

The exact sensor models, Node B board, CAN transceiver part number and power-supply arrangement were not included in the supplied notes. Add the actual part numbers used in the lab.

## 4. Node A connection details

### 4.1 Temperature sensor

| Temperature-sensor pin | Connection written in the notes |
|---|---|
| VOUT | P0.27 |
| GND | Power-supply GND |
| VCC | +5 V power supply |

P0.27 is recorded as the temperature sensor output connection in the handwritten notes. Confirm the ADC channel mapping for the exact MCU and board.

**Voltage safety:** Check the sensor's output voltage range and the MCU ADC input limit from the board/device datasheet. Do not connect a 5 V analogue output directly unless the MCU input is confirmed to tolerate that voltage. Use a suitable level-shifting or voltage-divider circuit if required.

### 4.2 Ultrasonic sensor

| Ultrasonic-sensor pin | Connection written in the notes |
|---|---|
| TRIG | P0.8 |
| ECHO | P0.9 |
| VCC | +5 V power supply |
| GND | Power-supply GND |

The `ultrasonic.c` file also defines TRIG as bit 8 and ECHO as bit 9 of Port 0, which agrees with the handwritten pin notes.

**Voltage safety:** Verify the ECHO signal voltage before connecting it to the MCU. Use a level shifter or divider if required by the MCU input specification.

### 4.3 Switches / external interrupt inputs

| Switch | MCU pin in handwritten notes | LPC21xx interrupt function commonly associated with the pin |
|---|---|---|
| Switch 1 | P0.14 | EINT1 |
| Switch 2 | P0.15 | EINT2 |
| Switch 3 | P0.16 | EINT0 |

The supplied `externalint.c` contains handlers for EINT0, EINT1 and EINT2. Each handler toggles one status flag. Use suitable pull-up or pull-down arrangements so the input does not float. Confirm the active level and switch wiring on the actual board.

### 4.4 LED outputs

| LED | MCU pin |
|---|---|
| LED 1 | P0.17 |
| LED 2 | P0.18 |
| LED 3 | P0.19 |

The main program configures P0.17, P0.18 and P0.19 as outputs. It clears an output pin when its corresponding flag is 1 and sets it otherwise. Connect each LED through a suitable series resistor and confirm the LED polarity.

### 4.5 CAN connection between Node A and Node B

The handwritten notes record these cross-node connections:

| Node A | Node B |
|---|---|
| CAN1 TX H1 | CAN RX H1 |
| CAN1 TX L1 | CAN RX L1 |

The notes also show the reverse direction:

| Node B | Node A |
|---|---|
| CAN1 TX H1 | CAN RX H1 |
| CAN1 TX L1 | CAN RX L1 |

**Important clarification before wiring:** These H1/L1 labels are reproduced from the handwritten notes, but they do not identify the exact connector pin names or transceiver terminals. A normal CAN bus is wired CANH-to-CANH and CANL-to-CANL between the two CAN transceivers; do not cross CANH and CANL. The MCU CAN controller pins connect to the transceiver TXD/RXD pins according to the board schematic. Confirm the actual H1/L1 labels on both boards before powering the circuit. Use a common ground and suitable termination (typically 120 Ω at each physical end of the bus) as required by the bus layout.

## 5. UART0 connections

The supplied `uart0.c` selects UART0 on these pins:

| UART0 signal | MCU pin |
|---|---|
| TXD0 | P0.0 |
| RXD0 | P0.1 |

For a serial adapter, connect MCU TXD0 to adapter RX, MCU RXD0 to adapter TX, and connect grounds. Check logic-voltage compatibility before connecting the adapter.

The main program calls `uart0_init(9600)` and sends the text `hello` repeatedly.

## 6. Working principle

1. **Initialisation:** The main program configures P0.17–P0.19 as outputs, prepares a CAN message, and calls the CAN, ADC, external-interrupt, UART0 and ultrasonic initialisation functions.
2. **Temperature input:** The program reads ADC channel 0 thirty times, converts each reading using the expression in `main.c`, and averages the values into `temp`.
3. **Speed input:** The program reads ADC channel 1 and scales the result to a value from 0 to approximately 100.
4. **Fuel estimate:** The program calls `get_fuel_percentage()`. The ultrasonic routine is intended to measure the distance from the sensor to the fuel surface and convert that distance into a percentage using a configured tank height of 20 cm.
5. **Switch events:** EINT0, EINT1 and EINT2 interrupt routines toggle `tx_flag3`, `tx_flag1` and `tx_flag2`, respectively.
6. **CAN data preparation:** The main program packs temperature, speed and fuel into `byteA`. It packs the three switch flags into `byteB`.
7. **CAN transmission:** The CAN message is configured with identifier `0x100` and DLC 8, then passed to `can1_tx()`.
8. **LED indication:** The three flags control the output pins P0.17, P0.18 and P0.19.
9. **Repeat:** The main loop waits using `delay_ms(100)` and repeats the process.

## 7. CAN message format used in `main.c`

The supplied main program configures:

| Field | Value / content |
|---|---|
| CAN controller | CAN1 |
| Message identifier | `0x100` |
| Frame type | Data frame (`rtr = 0`) |
| Format | Standard frame (`ff = 0`) |
| Data length | 8 bytes |
| `byteA` bits 0–7 | Temperature value (low 8 bits) |
| `byteA` bits 8–15 | Speed value (low 8 bits) |
| `byteA` bits 16–23 | Fuel percentage (low 8 bits) |
| `byteB` bits 0–7 | `tx_flag1` |
| `byteB` bits 8–15 | `tx_flag2` |
| `byteB` bits 16–23 | `tx_flag3` |

The code packs the values into two 32-bit data words. The receiving Node B program should unpack the fields using the same byte positions. The Node B receive-side source code was not among the files supplied for this README.

## 8. Source-code file description

| File | Purpose |
|---|---|
| `main.c` | Main application loop; reads ADC values, calls the fuel routine, packs CAN data, transmits the frame and updates LED outputs. |
| `header.h` | Shared type definitions, CAN message structure and function declarations. |
| `uart0.c` | UART0 initialisation and transmit/receive helper functions. |
| `candriver.c` | CAN1 initialisation and CAN transmission function. |
| `adcdriver.c` | ADC initialisation and ADC channel-read function. |
| `external.c` | Contains another ADC implementation. It appears identical to `adcdriver.c`; avoid compiling both files together because both define `adc_init()` and `adc_read()`. |
| `ultrasonic.c` | Ultrasonic trigger routine, distance function and fuel-percentage calculation. |
| `externalint.c` | EINT0, EINT1 and EINT2 interrupt handlers and VIC configuration. |
| `delay.c` | Timer 0 based millisecond delay function. |

## 9. Testing checklist

Record the actual results after testing the hardware. Do not mark a test as passed until it has been performed.

| Test | What to verify | Result |
|---|---|---|
| Temperature sensor | ADC reading changes with sensor temperature | To be tested |
| ADC speed input | ADC channel 1 reading changes with input | To be tested |
| Ultrasonic sensor | Distance reading changes when target distance changes | To be tested |
| Fuel calculation | Calculated percentage changes with measured distance | To be tested |
| Switch 1–3 | Each switch activates the intended external interrupt and flag | To be tested |
| LEDs | P0.17, P0.18 and P0.19 indicate the corresponding flags | To be tested |
| CAN | Node B receives CAN ID `0x100` and correctly decodes the data | To be tested |
| UART0 | Serial terminal receives the startup text at 9600 baud | To be tested |

## 10. Important code and hardware checks before demonstration

- In `ultrasonic.c`, the ECHO-waiting and pulse-timing code is commented out. As currently written, `get_distance_cm()` does not properly wait for the ECHO pulse, so the distance/fuel result must not be presented as verified until this is corrected and tested.
- `sim_dist` is initialised to 10 and returned for distances of 2 cm or less. Confirm whether this is intended for the final design.
- `adcdriver.c` and `external.c` define the same ADC functions. Compile only one implementation or rename/remove the duplicate.
- `main.c` has its own `my_adc_read()` routine. Confirm the ADC pin/channel selection and ADC clock settings against the actual board.
- `externalint.c` writes whole values to `PINSEL0` and `PINSEL1` during interrupt initialisation. Check that this does not overwrite pin-function settings needed by UART, ADC or other peripherals.
- Confirm the CAN transceiver wiring, CAN bit timing, board clock and termination with the actual Node A and Node B hardware.
- Confirm that the temperature sensor and ultrasonic ECHO outputs are electrically safe for the MCU pins.

## 11. Conclusion

The Instrument Cluster project source code is structured to read analogue sensor inputs, estimate fuel level using an ultrasonic sensor, detect three external switch events, indicate their status through LEDs, and transmit the collected information through CAN. UART0 is initialised for serial communication. Successful project completion should be demonstrated with the real hardware, verified Node B reception, a confirmed circuit diagram and recorded test results.
