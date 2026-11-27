# HowTo: Diehl Hydrus 2.0 Smart Home Integration

HowTo for adding
a [Diehl Hydrus 2.0 water meter](https://www.diehl.com/metering/en/products-solutions/products/water-metering/hydrus-20-de/)
to a smart home using [ESPHome](https://github.com/esphome/esphome)
and [SzczepanLeon's wmbus esphome modules](https://github.com/SzczepanLeon/esphome-components).

**Summary:** Hydrus 2.0 water meters send wireless meter readings every 15 seconds in a special format (encrypted [wmbus](https://en.wikipedia.org/wiki/Meter-Bus) telegrams). This HowTo describes how to receive these
telegrams with cheap hardware and convert them so that they are usable in a smart home setup (e.g. Home Assistant). The
meter readings are also displayed on a local webserver.

**Prerequisites:** You need to be able to solder a few wires to boards, install some software, edit yaml files, and read documentation if stuff
doesn't work. You also need your meter's AES key (see section "AES Key").

Disclaimer: I'm not associated with any of the companies that produce the devices involved, I'm just a rando on the
internet. I also can't guarantee it'll work for you if you follow these notes. It's just what I would have liked to read
myself before starting, and I hope it helps.

## AES Key / Bureaucracy

In order to get meaningful information from the wireless meter readings sent by your Hydrus 2.0, **you will need your
meter's AES key** (32 character string of letters and numbers). If your meter was installed by a utility company, they
should have the key, and you can try to request it from them. Good luck. There are plenty of comments in various places
on the internet of people whose utility companies refuse to give out keys. There are also plenty of comments of people
whose utility companies were surprisingly helpful. `¯\_(ツ)_/¯`

The only tip I have for getting the key is: if e-mails don't get a response, try paper mail - it worked for me.

If you can't get the key, you can stop reading here - I don't know how to do this without a key.

## Hardware

![Water Meter Receiver](img/device.jpg "Water Meter Receiver")

I used

- **ESP32-C6 Super Mini** (that reports to [esptool](https://github.com/espressif/esptool) as ESP32-C6FH4 QFN32 revision
  v0.2, Single Core + LP Core, 160MHz, 4MB flash) and
- **CC1101 868MHz module** (green board, with a copper coil antenna)

off AliExpress.

Note: Somewhat contrary to the note at the start
of [SzczepanLeon's README](https://github.com/SzczepanLeon/esphome-components/blob/main/README.md), the latest version
of their module works with CC1101. I was a bit confused and thought that I needed a different 868MHz board but the
CC1101 works fine.

I also did a test with an older ESP32 devkitv1, which also worked fine (with the esp board and pins adjusted in the
config).

I didn't try more combinations, but I guess you can use a variety of ESP32 and CC1101 boards if you adjust the config (below) and are willing to experiment
a little.

### Wiring

Connect the pins on the two boards according to the following table:

| CC1101 | ESP32 GPIO* | ESP32 Pin Label | Function           |
|--------|-------------|-----------------|--------------------|
| 3V3    | 3V3         | 3V3             |                    |
| GND    | GND         | GND             |                    |
| [MO]SI | GPIO20      | 20              | SPI Data -> CC1101 |
| CLK    | GPIO19      | 19              | SPI Clock          |
| [MI]SO | GPIO18      | 18              | SPI Data <- CC1101 |
| GDO2   | GPIO22      | 22              | Interrupt (IRQ)    |
| GDO0   | -           | -               | not used           |
| CSN    | GPIO14      | 14              | SPI Chip select    |

If the pins on your CC1101 are not labelled (like on mine), check the documentation of the board you bought to make sure
you've got the pins right.

The ESP32-C6 pins are selected to not have other functions like controlling a LED, being a boot pin, or belonging to the
USB serial / JTAG controller.
But you could just as well select other pins and adjust the config (below), if you want to experiment.
See [ESP32 C6 Super Mini Pinout](https://www.espboards.dev/esp32/esp32-c6-super-mini/#board-pinout),
the [ESPHome docs about strapping pins](https://esphome.io/guides/faq/#why-am-i-getting-a-warning-about-strapping-pins),
and look out for ESPHome compilation warnings when playing around.

\* If you pay very close attention to the photo, you might see that GPIOs 20 and 19 are swapped compared to the table.
That's just because I made a mistake during soldering, and it was easier to adjust the config rather than re-solder. The
config below matches the table, not the photo.

## ESPHome Firmware

### Installation

[Install ESPHome on your computer in a way that works for you](https://esphome.io/guides/), whether that's with
the [Home Assistant ESPHome Device Builder](https://esphome.io/guides/getting_started_hassio/)
or [Docker](https://esphome.io/guides/getting_started_command_line/) or plain
old [Python on Linux](https://esphome.io/guides/installing_esphome/#linux).

Since I work with Python on Linux, I
just [installed esphome with pip](https://esphome.io/guides/installing_esphome/#linux) in a virtual (conda) environment.
If you're not already familiar with that setup, I suspect
the [ESPHome Device Builder](https://esphome.io/guides/getting_started_hassio/) is an easier start (but I didn't try it
myself).

### Configuration

The config in this repo is adjusted
from [the example in SzczepanLeon's repo](https://github.com/SzczepanLeon/esphome-components/blob/main/ESP32-C3_SuperMini_CC1101.yaml),
I just played around with the parameters to use the ESP32-C6 board and Hydrus 2.0 water meter.

Put [the ESPHome config esp32-c6-cc1101.yaml](esp32-c6-cc1101.yaml) and the [ESPHome secrets file](secrets.yaml) into a
directory. Edit `secrets.yaml` and set all variables in it. `meter_encryption_key` is the AES key for your meter
mentioned above.

**Important:** The meter serial number on the meter (e.g. `1234 5678`) needs to be prefixed with '0x' in the config to
get something like `0x12345678`. (The serial number printed on the meter is actually a hexadecimal number with only
digits between 0 and 9.)

![Hydrus 2.0 serial number location](img/hydrus2_serial_number.jpg "Hydrus 2.0 serial number location")

If you don't add the '0x', ESPHome will assume it is a decimal number and ignore your meter's telegrams because it sends
the 'wrong' serial number. Same thing if you are an overthinker like me and convert 12345678 to 0xBC614E - don't do
that.

Generate your own ESPHome api encryption
key, [e.g. on this ESPHome config page](https://esphome.io/components/api/#configuration-variables) (look for the '
Regenerate' button).

If you have a different hardware setup, also adjust
`esp32-c6-cc1101.yaml`. [Look for your ESP32 board name](https://registry.platformio.org/platforms/platformio/espressif32/boards)
and put it into this section:

    esp32:
      board: esp32-c6-devkitm-1
      variant: esp32c6
      framework:
        type: esp-idf

If you changed the GPIOs, adjust the GPIO config in the `spi` and `wmbus_radio` sections.

If you want to name your device differently, that can also be done in `esp32-c6-cc1101.yaml`, at the top.

### Compilation and Upload

Now compile ESPHome with the config and secrets created in the previous step using your preferred method and upload to
your ESP32.

I connected the ESP32 via USB cable and ran `esphome run esp32-c6-cc1101.yaml` in my Python
environment ([see docs](https://esphome.io/guides/getting_started_command_line/#first-uploading)). When prompted, I
selected the serial port as the upload method.

After uploading, the serial output of the ESP32 is printed to the console. It should show the ESP32 connecting to wifi,
getting an IP address, and hopefully receiving wmbus telegrams (that may take a bit because the telegrams are only sent
every 15 seconds).

### Debugging

If you get errors, [check the ESPHome FAQ.](https://esphome.io/guides/faq/)

If firmware flashing succeeds but ESPHome doesn't do what you expect, try increasing the log level in
`esp32-c6-cc1101.yaml`, re-flashing the ESP32, and looking for issues on the serial console.

    logger:
      level: VERBOSE

If you don't get any telegrams, check your wiring / solder connections, and try moving the device closer to the meter to
reduce noise and interference.

If you have issues with decoding the wmbus telegrams, check
out [wmbusmeters GitHub](https://github.com/wmbusmeters/wmbusmeters/) and
the [wmbusmeters analyzer](https://wmbusmeters.org/).

### Webserver

If everything worked, there should be a new host on your wifi with a webserver at <http://watermeter/> that looks like
this:

![Local webpage with meter readings](img/webserver_screenshot.png "Local webpage with meter readings")

## Home Assistant Integration

To integrate the new water meter receiver into Home Assistant:

1. Go to your Home Assistant's Settings
1. Go to Devices & Services
1. Click the "+ Add Integration" button
1. Enter ESPHome in the search field and select ESPHome
1. Click on "Set up instance"
1. Enter hostname or IP of your watermeter (e.g. `watermeter`)
1. Enter your `api_encryption_key` from secrets.yaml
1. Finish

You should now see a configured integration for ESPHome with a device. Clicking on the device should show the readings
from the water meter.

You can now also add the water consumption to the energy dashboard. Select the 'Water' tab in the energy dashboard and click the edit
button (✏️), then add your meter as a water source.

## MQTT / Other Smart Home Systems

If you don't use Home Assistant (or if you just want your water meter readings on MQTT), you can adjust
`esp32-c6-cc1101.yaml` and `secrets.yaml` and [add MQTT config](https://esphome.io/components/mqtt/) to connect to your
MQTT broker and integrate with your hub via MQTT.

In esp32-c6-cc1101.yaml, add a new section for MQTT, e.g. below the `wifi` section:

    mqtt:
      broker: !secret mqtt_broker
      port: !secret mqtt_port
      username: !secret mqtt_user
      password: !secret mqtt_password
      topic_prefix: !secret mqtt_topic_prefix
      client_id: ${name}

put the new secrets in secrets.yaml (obviously replace the placeholders with your mqtt credentials):

    mqtt_broker: <mqtt hostname>
    mqtt_port: <mqtt port>
    mqtt_user: <mqtt username>
    mqtt_password: <mqtt password>
    mqtt_topic_prefix: <mqtt topic prefix for watermeter>

Re-compile and upload. Check your MQTT broker for messages. You should see messages below your topic prefix like this:

    watermeter
    ├─ debug = [0;32m[I][main:711]: Telegram received from water meter
    ├─ status = online
    └─ sensor
       ├─ water_total_consumption
       │  └─ state = 7.365
       ├─ water_temperature
       │  └─ state = 13.5
       ├─ remaining_battery life
       │  └─ state = 12.768477
       ├─ water_meter_rssi
       │  └─ state = -36
       ├─ wifi_signal_db
       │  └─ state = -45
       ├─ uptime
       │  └─ state = 1485
       └─ water_meter_status
          └─ state = OK

Now find out how to integrate an MQTT device into your hub =)

## Ops

Nothing special, I mounted the device close to the meter and powered it with a cheap usb charger and cable.

Updates are easy, using ESPHome's OTA feature (just re-compile and upload via wifi).

## Versions

I didn't pin versions in this setup, hoping that there won't be (too many) breaking changes and I'll be able to upgrade
regularly. In case that fails, here are the versions that worked for me:

| Name                            | Version                                                 |
|---------------------------------|---------------------------------------------------------|
| esphome                         | 2026.5.1, 2026.11.1                                     |
| SzczepanLeon esphome-components | 5.1.6 / main / 5f4649b2114753d0022a291137a1e0b0ece70933, 76dda80cddf8be0e12d46308772e10b25e78a683 |
| Python                          | 3.14.4                                                  |
