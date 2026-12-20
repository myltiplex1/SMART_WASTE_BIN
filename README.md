# Smart Waste Bin

An IoT waste bin built on an ESP8266 board. An IR sensor detects someone approaching and a servo opens the lid for them. An ultrasonic sensor measures how full the bin is, RGB LEDs show the fill level, and the bin reports its status to a Blynk dashboard and sends IFTTT notifications when it is half full and when it is full.

The project was built in 2023 as a group project during SWEP (Students' Work Experience Programme).

Demo video: [Smart waste bin on Vimeo](https://vimeo.com/1116561993)

![Block diagram](docs/figures/block_diagram.png)

## How it works

1. **Lid control.** When the IR sensor sees someone in front of the bin, the servo turns to 180° and opens the lid. Once they move away, the lid stays open for 5 seconds and then closes again (servo at 0°).
2. **Fill level.** The HC-SR04 ultrasonic sensor sits under the lid and measures the distance down to the rubbish.
   - More than 15 cm means the bin is below half full.
   - Between 5 and 15 cm means it is about half full.
   - Less than 5 cm on five readings in a row means it is full.
3. **LEDs.** While the lid is closed, the RGB LED shows the level: red below half, blue at half and green when full. The LEDs switch off while the lid is open.
4. **Blynk dashboard.** The board connects to Blynk Cloud and updates the virtual pins listed below, so the bin can be watched from the Blynk app.
5. **IFTTT notifications.** The board calls an IFTTT Webhooks event once when the bin reaches half full and again when it is full. Each message includes the number of people who used the bin, and an IFTTT applet forwards it as an email.
6. **Emptying.** When the lid opens after the bin was full, the sketch treats the bin as emptied. It sends the time the bin took to fill to the dashboard and resets the counters.

The 5 cm and 15 cm thresholds suit the bin used in the project. For a bin of a different depth, change these numbers in the sketch.

## Repository layout

| Path | Purpose |
|---|---|
| `firmware/smart_waste_bin/smart_waste_bin.ino` | Main sketch with lid control, fill level, LEDs, Blynk and IFTTT |
| `firmware/tests/ir_sensor_test/ir_sensor_test.ino` | Prints the IR sensor state to the Serial Monitor |
| `firmware/tests/led_test/led_test.ino` | Blinks the three LEDs in turn |
| `firmware/tests/servo_test/servo_test.ino` | Sweeps the servo from 0° to 180° and back |
| `docs/figures/` | Block diagram and schematic |
| `analysis/smart_waste_bin_analysis.ipynb` | Notebook that turns the IFTTT notification log into a table and plots it |
| `analysis/smart waste bin data.txt` | IFTTT notifications the bin sent on 6 August 2023 |
| `analysis/waste_bin_data1.csv` | The same notifications as a CSV file, written by the notebook |

## Hardware

| Part | Notes |
|---|---|
| ESP8266 board | INVENT ONE (ESP8266-12F) was used. A NodeMCU or similar board also works with the pin changes noted below. |
| HC-SR04 ultrasonic sensor | Fill-level measurement |
| IR obstacle sensor module | Detects a person in front of the bin |
| Hobby servo (5 V) | Opens and closes the lid |
| RGB LED, or red, blue and green LEDs | With a current-limiting resistor on each colour |
| 9 V battery, switch and 5 V voltage regulator | Power supply |
| Jumper wires, breadboard and the bin itself | |

## Wiring

![Schematic](docs/figures/schematic.png)

The pin table follows the main sketch, so use it where it differs from the schematic.

| Component pin | ESP8266 pin |
|---|---|
| IR sensor OUT | D4 |
| Ultrasonic TRIG | D9 |
| Ultrasonic ECHO | D7 |
| Servo signal | D8 |
| Red LED | D3 |
| Blue LED | D1 |
| Green LED | D2 |
| IR sensor, ultrasonic sensor and servo VCC | 5 V |
| All GND pins | GND |

The 9 V battery feeds the regulator through the switch, and the regulator output powers the board through VIN.

The ESP8266 runs at 3.3 V and the HC-SR04 outputs a 5 V echo pulse, so a voltage divider (for example 1 kΩ and 2 kΩ) on the ECHO line protects the D7 pin.

Not every ESP8266 board has a pin labelled D9. On a NodeMCU, move TRIG to a free pin such as D5 and change `ULTRASONIC_TRIG_PIN` in the sketch to match.

## Software setup

1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. Add ESP8266 support by following the [ESP8266 Arduino core instructions](https://github.com/esp8266/Arduino#installing-with-boards-manager). This also installs the ESP8266WiFi, ESP8266HTTPClient and Servo libraries.
3. Install these libraries from the Library Manager:
   - [WiFiManager](https://github.com/tzapu/WiFiManager) by tzapu
   - [Blynk](https://github.com/blynkkk/blynk-library) by Volodymyr Shymanskyy
4. Select your ESP8266 board and port under the Tools menu.

## Blynk setup

1. Create a free account at [blynk.cloud](https://blynk.cloud) and create a template for the bin.
2. Add these datastreams to the template:

   | Virtual pin | Type | Shows |
   |---|---|---|
   | V0 | Integer, 0 to 100 | Fill level in percent (0, 50 or 100) |
   | V1 | Integer | Number of people who used the bin before it filled |
   | V2 | String | Time the bin took to fill |
   | V3 | Integer, 0 or 1 | Bin full flag |
   | V4 | Integer, 0 to 180 | Servo angle, used by a slider to move the lid by hand |
   | V5 | String | Lid status |
   | V6 | String | Name of the connected WiFi network |

3. Create a device from the template and copy the `BLYNK_TEMPLATE_ID`, `BLYNK_TEMPLATE_NAME` and `BLYNK_AUTH_TOKEN` lines that Blynk shows for it.
4. Add widgets for these datastreams to the Blynk app or web dashboard.

## IFTTT setup

1. Create an account at [ifttt.com](https://ifttt.com).
2. Create an applet. For **If This**, choose **Webhooks**, then **Receive a web request**, and name the event `Waste_Bin_Level`.
3. For **Then That**, choose **Email** (or a phone notification) and include `Value1` and `Value2` in the message.
4. Open the [Webhooks settings page](https://ifttt.com/maker_webhooks/settings) and copy your key, which is the last part of the URL shown there.

## Steps to reproduce

1. **Build and test the hardware.** Wire the circuit as shown above, then upload each sketch in `firmware/tests` in turn to check the IR sensor, the LEDs and the servo.
2. **Add your keys.** Open `smart_waste_bin.ino`. Paste the three Blynk lines from the Blynk console at the very top of the file, replacing the existing `BLYNK_AUTH_TOKEN` line. Then replace `YOUR_IFTTT_KEY` with your IFTTT key.
3. **Set the setup hotspot password.** `WIFI_SSID` and `WIFI_PASSWORD` are the name and password of the setup hotspot that the bin creates. Replace `CHANGE_ME_8CHARS` with a password of at least 8 characters.
4. **Upload the main sketch** to the ESP8266.
5. **Connect the bin to WiFi.** On first start, the board opens the `SmartBinAP` hotspot. Join it from your phone, pick your WiFi network on the page that opens and enter its password. The board remembers this network for later starts.
6. **Check it works.** Wave a hand in front of the IR sensor to open the lid, then fill the bin and watch the LEDs, the Blynk dashboard and the IFTTT notifications.

Never commit your real Blynk token, IFTTT key or WiFi password to a public repository.

## Usage data analysis

The IFTTT notifications the bin sent on 6 August 2023 were saved to `analysis/smart waste bin data.txt`. The log holds 52 notifications recorded between midnight and 4:39 am: 24 for "Bin 50% full." and 28 for "Waste Bin is full.", each with the number of people who had used the bin at that point.

The notebook `analysis/smart_waste_bin_analysis.ipynb` reads this log, pulls out the event, time, message and people count from each line with a regular expression, and saves them as `waste_bin_data1.csv`. It then maps the two messages to a bin status (0 for half full, 1 for full) and draws a count plot of how many people had approached the bin for each status.

To run it:

1. Install Python 3 with Jupyter, pandas, matplotlib and seaborn (for example `pip install notebook pandas matplotlib seaborn`).
2. Open a terminal in the `analysis` folder and start Jupyter with `jupyter notebook`.
3. Open `smart_waste_bin_analysis.ipynb` and run all cells. The log file must stay in the same folder as the notebook.

To analyse your own bin, save the IFTTT notifications in the same format, one per line, and replace the text file.

## License

This project is released under the [MIT License](LICENSE).
