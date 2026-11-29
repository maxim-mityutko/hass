# The Quest for Fully Local String Lights

## TLDR

The [123led.nl Smart Adapter 31V WiFi](https://www.123led.nl/123led-Smart-adapter-kerstverlichting-31V-Wifi-i9442.html) flashed with ESPHome firmware works perfectly with both the  **LSC** and **123led** string light. In the end I think both are
manufactured by the same OEM supplier and just have different branding.

ESPHome configuration: [123LED 31 V smart Christmas light adapter — CB2S / BK7231N.](../../config/esphome/string-lights.yaml)

## LSC Warm White Christmas String Light (3006847)

These string lights were sold by Action in the Netherlands a few years ago. They work with Tuya / Smart Life out of the box.

- **Tuya Local**

    Low-effort path. The device is natively supported and works perfectly well with the **Common Lights** template.

- **Alternative Firmware**

    I was planning to flash the power adapter with Tasmota, because I was hoping that the instructions for[LSC Multicolor Christmas String Light (3006824)](https://templates.blakadder.com/lsc_smart_connect_3006824.html) would work. It turns out that my LSC is based on the **WB2S with a Beken BK7231T chip**, which is not compatible with Tasmota.

    The flashing is still theoretically possible via the [OpenBeken](https://github.com/openshwprojects/OpenBK7231T_App), but there are no ready-made templates in the [device catalog](https://openbekeniot.github.io/webapp/devicesList.html) for this item. Another option is to use ESPHome with WB2S support through LibreTiny.

    Both routes are theoretically possible, but not confirmed.

- **Alternative Power Adapter and Firmware**

    On the [123-LED-Kerstverlichting-Wi-Fi-Tuya-BK7231N-CB2S](https://github.com/AbeltjeNL/123-LED-Kerstverlichting-Wi-Fi-Tuya-BK7231N-CB2S) page @AbeltjeNL describes how he succesfully flashed the adapter with ESPHome. Considering that it was manufactured by the same comany, **CZJUTAI**, and had similar characteristics, I was pretty confident that it
    should be a drop in replacement.

    I ended up buying both the [adapter](https://www.123led.nl/123led-Smart-adapter-kerstverlichting-31V-Wifi-i9442.html) and, just in case it won't
    work with the LSC, the new [string light](https://www.123led.nl/123led-Kerstverlichting-57-meter-extra-warm-wit-warm-wit-720-lampjes-i6260.html).

    The flashing was straightforward thanks to the clear instructions, and I slightly modified the ESPHome config, to be able to switch between *Very Warm* and *Warm* light mode.

## Power Adapters

| Specification  | 123led.nl              | LSC                     |
| -------------- | ---------------------- | ----------------------- |
| Manufacturer   | CZJUTAI                | CZJUTAI                 |
| Model          | JT-EL/FC31V9W-H10-IP44 | JT-EL/FC31V7.2W-H8-IP44 |
| Input voltage  | 220 V                  | 220 V                   |
| Input current  | 0.30 A                 | 0.30 A                  |
| Output voltage | 31 V                   | 31 V                    |
| Output power   | 9 W                    | 7.2 W                   |
