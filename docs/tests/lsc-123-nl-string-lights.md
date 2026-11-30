# The Quest for Fully Local String Lights

## TLDR

The [123led.nl Smart Adapter 31V WiFi](https://www.123led.nl/123led-Smart-adapter-kerstverlichting-31V-Wifi-i9442.html) flashed with ESPHome firmware works perfectly with both the  **LSC** and **123led** string light. In the end I think both are
manufactured by the same OEM supplier and just have different branding.

Identify the chip name after disassembly and follow [@AbeltjeNL's](https://github.com/AbeltjeNL) instructions on how to flash the device:

- [123-LED-Kerstverlichting-Wi-Fi-Tuya-BK7231N-CB2S](https://github.com/AbeltjeNL/123-LED-Kerstverlichting-Wi-Fi-Tuya-BK7231N-CB2S)
- [123-LED-Kerstverlichting-Wi-Fi-Tuya-BK7231T-WB2S](https://github.com/AbeltjeNL/123-LED-Kerstverlichting-Wi-Fi-Tuya-BK7231T-WB2S)

ESPHome configuration:

- [123LED 31 V smart Christmas light adapter — CB2S / BK7231N](../../config/esphome/string-lights.yaml)

## LSC Warm White Christmas String Light (3006847)

These string lights were sold by Action in the Netherlands a few years ago. They work with Tuya / Smart Life out of the box.

### Integrations

- **Tuya Local**

    Low-effort path. The device is natively supported and works perfectly well with the **Common Lights** template.

- **Alternative Firmware**

    I was planning to flash the power adapter with Tasmota, because I was hoping that the instructions for[LSC Multicolor Christmas String Light (3006824)](https://templates.blakadder.com/lsc_smart_connect_3006824.html) would work. It turns out that my LSC is based on the **WB2S with a Beken BK7231T chip**, which is not compatible with Tasmota.

    The flashing is still theoretically possible via the [OpenBeken](https://github.com/openshwprojects/OpenBK7231T_App), but there are no ready-made templates in the [device catalog](https://openbekeniot.github.io/webapp/devicesList.html) for this item. Another option is to use ESPHome with WB2S support through LibreTiny.

    Both routes are theoretically possible, but not confirmed.

- **Alternative Power Adapter and ESPHome Firmware**

    On the [123-LED-Kerstverlichting-Wi-Fi-Tuya-BK7231N-CB2S](https://github.com/AbeltjeNL/123-LED-Kerstverlichting-Wi-Fi-Tuya-BK7231N-CB2S) page [@AbeltjeNL](https://github.com/AbeltjeNL) describes how he succesfully flashed the adapter with ESPHome. Considering that it was manufactured by the same comany, **CZJUTAI**, and had similar characteristics, I was pretty confident that it should be a drop in replacement.

## 123led.nl Extra Warm White & Warm White

These string lights are sold by the Dutch retailer 123led.nl. Each unit has two light sources with different color temperature. It comes with IR capable power adapter out of the box. But smart Wi-Fi adapter can be bought separately. The Wi-Fi capable adapter works with Tuya / Smart Life app out of the box.

- [123led.nl Smart Adapter 31V WiFi](https://www.123led.nl/123led-Smart-adapter-kerstverlichting-31V-Wifi-i9442.html)
- [123led.nl Kerstverlichting Extra Warm Wit & Warm Wit](https://www.123led.nl/123led-Kerstverlichting-57-meter-extra-warm-wit-warm-wit-720-lampjes-i6260.html)

### Integrations

- **Tuya Local**

    Unfortunately this integration does not have a template that fully support two power channels for extra warm and warm white LEDs. Hence some of the light effects work out of the box and some are completely messed up. So in my opinion, it is not usable.

- **ESPHome**

    As mentioned in the section about LSC string lights, the adapter can be flashed with ESPHome-based firmware. Making local control and Home Assistant integration super simple.

## Power Adapters

| Specification  | 123led.nl              | LSC                     |
| -------------- | ---------------------- | ----------------------- |
| Manufacturer   | CZJUTAI                | CZJUTAI                 |
| Model          | JT-EL/FC31V9W-H10-IP44 | JT-EL/FC31V7.2W-H8-IP44 |
| Input voltage  | 220 V                  | 220 V                   |
| Input current  | 0.30 A                 | 0.30 A                  |
| Output voltage | 31 V                   | 31 V                    |
| Output power   | 9 W                    | 7.2 W                   |

## Reference

- [LibreTiny - CB2S Wi-Fi Module](https://docs.libretiny.eu/boards/cb2s/)
