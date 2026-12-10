# MUX Settings: Selecting a Design

Nine designs share 11 output pins through an on-chip multiplexer (MUX) with eight select codes; TinyToneGen and Digital Filter share one code.
This page lists which select code shows which design, and where its inputs and outputs are.

Source of truth: [`src/chip_core.sv`](../src/chip_core.sv) and [`macros/multiplexer/verilog/src/multiplexer.v`](../macros/multiplexer/verilog/src/multiplexer.v) (taped-out RTL).
Pad and motherboard (MB) pin numbers follow [`pinout.md`](pinout.md) and [`pinout-mainboard.pdf`](pinout-mainboard.pdf).

## 1. Select Codes

`design_sel_in[2:0]` comes from three input pads on the west side of the die:

| Select bit               | Verilog  | Floorplan pad | MB pin |
| ------------------------ | -------- | ------------- | ------ |
| `design_sel_in[2]` (MSB) | `in(14)` | 67            | **56** |
| `design_sel_in[1]`       | `in(13)` | 66            | **55** |
| `design_sel_in[0]` (LSB) | `in(12)` | 65            | **54** |

| Code  | MB 56 `in(14)` | MB 55 `in(13)` | MB 54 `in(12)` | Selected design                       |
| ----- | :------------: | :------------: | :------------: | ------------------------------------- |
| `000` | 0              | 0              | 0              | TinyBF                                |
| `001` | 0              | 0              | 1              | SAR ADC Controller                    |
| `010` | 0              | 1              | 0              | LED Spinner                           |
| `011` | 0              | 1              | 1              | TinyStack                             |
| `100` | 1              | 0              | 0              | TinyToneGen **and** Digital Filter    |
| `101` | 1              | 0              | 1              | Traffic Light Controller              |
| `110` | 1              | 1              | 0              | Tetris                                |
| `111` | 1              | 1              | 1              | VGA Clock                             |

0 = GND, 1 = VDD.

## 2. How to Activate a Design

1. Apply the clock on `clk_pad` (MB 16). The chip was timed for 40 MHz. Some designs assume a specific frequency (see the table below).
2. Drive MB 56 / 55 / 54 to the code from the table above.
3. Reset: pull `rst_n_pad` (MB 35) low, then high. The reset is active low and shared by all designs. Reset again after every change of the select code (see notes).
4. Drive the design's inputs (Section 4) and read its outputs (Section 3). TinyToneGen only runs while `ena` (`in(11)`, MB 40) is high, because `ena` gates its internal clock.

**Do not leave any input floating.** No input pad has an on-chip pull-up or pull-down, including `clk_pad` and `rst_n_pad`. Because every design runs all the time, tie the unused inputs to a defined level as well, not only the select pins.

| Design                   | Clock assumed in its source            |
| ------------------------ | -------------------------------------- |
| TinyBF                   | 25 MHz (UART at 115200 baud)           |
| VGA Clock                | 25 MHz                                 |
| Traffic Light Controller | 1 MHz                                  |
| All other muxed designs  | not stated in the source               |

**Notes**

- Only the **outputs** are multiplexed. The inputs go to all designs in parallel, and every design is clocked and running all the time. The select code only chooses which design you see. Because the other designs also receive your inputs, the newly selected design may be in an arbitrary state, hence the reset after switching.
- The MUX is purely combinational. A new select code takes effect at once; the `clk` port of the MUX macro is not used.
- Output bits that the selected design does not use are driven to `0`.
- Code `100` shows two designs at once: TinyToneGen on `mux_out[8]`, Digital Filter on `mux_out[7:0]`. They also share inputs `in(2)`–`in(11)`, so driving one design also drives the other.
- MB 60 (`mux_out[3]`) is a repurposed `VDD_CORE` pad (see the footnote in [`pinout.md`](pinout.md)). Route it as a signal and never tie it to VDD. The mezzanine board puts 1 uF (`C104`) to GND on this pin, so `mux_out[3]` only suits slow signals unless `C104` is removed. Fast signals on this bit, such as Tetris `Data_o[3]`, will not come through.

## 3. Output Map (`mux_out`)

| `mux_out` | Verilog     | Pad | MB     | `000` TinyBF | `001` SAR ADC | `010` LED Spinner | `011` TinyStack   | `100` TinyToneGen / Digital Filter | `101` Traffic Light   | `110` Tetris     | `111` VGA Clock     |
| --------- | ----------- | --- | ------ | ------------ | ------------- | ----------------- | ----------------- | ---------------------------------- | --------------------- | ---------------- | ------------------- |
| `[0]`     | `bidir(37)` | 68  | **57** | `uo_out[0]`  | `dac_bits[0]` | `seg_bits_out[0]` | `uo_wokwi_out[0]` | `dataout[0]`                       | `pushed_right_out`    | `Data_o[0]`      | `black_white_out`   |
| `[1]`     | `bidir(38)` | 69  | **58** | `uo_out[1]`  | `dac_bits[1]` | `seg_bits_out[1]` | `uo_wokwi_out[1]` | `dataout[1]`                       | `pushed_left_out`     | `Data_o[1]`      | `vga_vertSync_out`  |
| `[2]`     | `bidir(39)` | 70  | **59** | `uo_out[2]`  | `dac_bits[2]` | `seg_bits_out[2]` | `uo_wokwi_out[2]` | `dataout[2]`                       | `SCLK_out`            | `Data_o[2]`      | `vga_horizSync_out` |
| `[3]`     | `bidir(40)` | 72  | **60** | `uo_out[3]`  | `dac_bits[3]` | `seg_bits_out[3]` | `uo_wokwi_out[3]` | `dataout[3]`                       | `CS_out`              | `Data_o[3]`      | `buzzer_out`        |
| `[4]`     | `bidir(0)`  | 1   | **63** | `uo_out[4]`  | `dac_bits[4]` | `seg_bits_out[4]` | `uo_wokwi_out[4]` | `dataout[4]`                       | `DIN_out`             | `Data_o[4]`      | 0                   |
| `[5]`     | `bidir(1)`  | 2   | **64** | `uo_out[5]`  | `dac_bits[5]` | `seg_bits_out[5]` | `uo_wokwi_out[5]` | `dataout[5]`                       | `ped_green_light_out` | `Data_o[5]`      | 0                   |
| `[6]`     | `bidir(2)`  | 3   | **65** | `uo_out[6]`  | `dac_bits[6]` | `seg_bits_out[6]` | `uo_wokwi_out[6]` | `dataout[6]`                       | `ped_red_light_out`   | `hsync_o`        | 0                   |
| `[7]`     | `bidir(3)`  | 4   | **66** | `uio_out[0]` | `dac_bits[7]` | `dp_on_out`       | `uo_wokwi_out[7]` | `dataout[7]`                       | `car_green_light_out` | `vsync_o`        | 0                   |
| `[8]`     | `bidir(4)`  | 5   | **67** | `uio_out[1]` | `done`        | 0                 | 0                 | `signal_bit_out`                   | `car_yellow_light_out` | `video_active_o` | 0                   |
| `[9]`     | `bidir(5)`  | 6   | **68** | `uio_out[2]` | `spi_sclk`    | 0                 | 0                 | 0                                  | `car_red_light_out`   | `pix_clk_o`      | 0                   |
| `[10]`    | `bidir(6)`  | 7   | **69** | `uio_out[3]` | `spi_miso`    | 0                 | 0                 | 0                                  | 0                     | 0                | 0                   |

## 4. Input Map

Empty cell: the design does not use that input.

| Verilog  | Pad | MB     | TinyBF `000` | SAR ADC `001` | LED Spinner `010`  | TinyStack `011`  | TinyToneGen `100`  | Digital Filter `100` | Traffic Light `101`          | Tetris `110`   | VGA Clock `111`       | Also used by (always-on designs)        |
| -------- | --- | ------ | ------------ | ------------- | ------------------ | ---------------- | ------------------ | -------------------- | ---------------------------- | -------------- | --------------------- | --------------------------------------- |
| `in(0)`  | 22  | **13** |              |               |                    |                  |                    | `datain[0]`          |                              |                |                       | TinyWhisper `spi_slow_mode`             |
| `in(1)`  | 23  | **14** |              |               | `guess_bits_in[0]` |                  |                    | `datain[1]`          |                              |                |                       | TinyWhisper `rx`                        |
| `in(2)`  | 31  | **22** |              |               | `guess_bits_in[1]` |                  | `data_in[0]`       | `datain[2]`          |                              |                |                       | TinyWhisper `so`                        |
| `in(3)`  | 39  | **29** |              |               | `guess_bits_in[2]` |                  | `data_in[1]`       | `datain[3]`          |                              |                |                       | TinyWhisper `gpio_in[0]`                |
| `in(4)`  | 40  | **30** |              |               | `guess_bits_in[3]` |                  | `data_in[2]`       | `datain[4]`          |                              |                |                       | TinyWhisper `gpio_in[1]`                |
| `in(5)`  | 41  | **31** |              |               | `guess_bits_in[4]` |                  | `data_in[3]`       | `datain[5]`          |                              |                |                       | TinyWhisper `gpio_in[2]`, Decimator `data_i` |
| `in(6)`  | 42  | **32** |              |               | `guess_bits_in[5]` |                  | `data_in[4]`       | `datain[6]`          |                              |                |                       | TinyWhisper `gpio_in[3]`, Octowave `uart_rx` |
| `in(7)`  | 47  | **36** | `ui_in[0]`   | `comp_in`     | `stop_wheel_in`    | `ui_wokwi_in[0]` | `write_strobe_in`  | `datain[7]`          |                              | `game_speed_i` | `al_on_off_toggle_in` |                                         |
| `in(8)`  | 48  | **37** | `ui_in[1]`   | `start`       | `speed_bits_in[0]` | `ui_wokwi_in[1]` | `address_in[0]`    | `configin[0]`        |                              | `right_r_i`    | `al_in`               |                                         |
| `in(9)`  | 49  | **38** | `ui_in[2]`   |               | `speed_bits_in[1]` | `ui_wokwi_in[2]` | `address_in[1]`    | `configin[1]`        | `ped_request_right_in`       | `left_r_i`     | `sec_in`              |                                         |
| `in(10)` | 50  | **39** | `ui_in[3]`   |               | `speed_bits_in[2]` | `ui_wokwi_in[3]` | `address_in[2]`    | `configin[2]`        | `ped_request_left_in`        | `down_r_i`     | `min_in`              |                                         |
| `in(11)` | 51  | **40** |              |               | `speed_bits_in[3]` | `ui_wokwi_in[4]` | `ena`              | `enconfig`           | `switch_traffic_light_on_in` | `up_r_i`       | `hour_in`             |                                         |

## 5. Designs Not Behind the MUX (Always Active)

These designs have their own output pins and do not depend on the select code. Clock (MB 16) and reset (MB 35) are shared.

| Design                      | Outputs                                                                                   | Inputs                       |
| --------------------------- | ----------------------------------------------------------------------------------------- | ---------------------------- |
| TinyTone (sanity bring-up)  | `sound_out`: `bidir(7)`, MB 70                                                            | none                         |
| Decimation Filter           | `frame_sync`: `bidir(26)`, MB 33; `data_o`: `bidir(27)`, MB 34                            | `data_i`: `in(5)`, MB 31     |
| Octowave                    | `uart_tx`: `bidir(28)`, MB 41; `channel_o[0]`–`channel_o[7]`: `bidir(29)`–`bidir(36)`, MB 42–45, 48–51 | `uart_rx`: `in(6)`, MB 32    |
| TinyWhisper RISC-V          | `bidir(8)`–`bidir(25)`; `bidir(17)` is the bidirectional I²C `sda`. Details in `pinout.md` | `in(0)`–`in(6)`              |

TinyWhisper `gpio_out[2]` (`bidir(24)`, MB 25) is the other repurposed `VDD_CORE` pad, with 1 uF (`C103`) to GND, so it only suits slow signals.
