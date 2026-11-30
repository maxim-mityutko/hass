# Devices

## General Notes

- All the devices should work with Home Assistant out-of-the-box or with minimal effort
- Being able to run integration locally is highly preferred

## Tasmota

- [Novostella UT55507 9W](https://templates.blakadder.com/novostella_UT55507.html) (x1 / x1-spare)
- [Yuanguo 4AC+2USB Power Strip](https://templates.blakadder.com/yuanguo_4AC_2USB.html) (x1-spare)
  - **2025-12-15**: Replaced with *Shelly Power Strip 4 Gen4*. The device was rock-solid, but lacked power metering capabilities.
- [Gosund SP111 v1.4 Power Monitoring Plug (SP111 v1.4)](https://templates.blakadder.com/gosund_SP111_v1_4) (x1)
- [Nous A6T Power Monitoring Outdoor Plug](https://templates.blakadder.com/nous_A6T.html) (x3)
- [Nous A5T Smart Power Strip](https://templates.blakadder.com/nous_A5T.html) (x1)
  - **2025-12-15**: This device only reports cumulative consumption.
    
*[Tasmota commands](https://tasmota.github.io/docs/Commands/#control) to improve usage expirience or configure parameters that are not available through UI:*

- *PowerDelta\<x>  - report on active power load change, e.g. 103 = 3W delta, can be useful if plug is used to detect power on / off state of a dumb device*
- *PowerOnState 1 - always ON*

## ESPHome

- [Marcel Zuidwijk's Smart Doorbell](https://www.zuidwijk.com/product/smart-doorbell/) (x1)
  - Docs: <https://www.zuidwijk.com/smart-doorbell/>
  - Repo: <https://github.com/zuidwijk/esphome-doorbell/blob/main/smart-doorbell.yaml>
- [WaterP1MeterKit](https://waterp1meterkit.nl/) (x1)
  - Docs: <https://smarthomeshop.io/handleiding/waterp1meterkit>
  - Repo: <https://github.com/smarthomeshop/waterp1meterkit>
- [SlimmeLezer](https://www.zuidwijk.com/product/slimmelezer-plus/) (x1-spare)
  - Replaced with `WaterP1MeterKit` in favour of PoE and water metering
  - Repo: <https://github.com/zuidwijk/dsmr>
- [Apollo TEMP-1B](https://apolloautomation.com/products/temp-1)
  - Docs: <https://apolloautomation.com/products/temp-1>
  - Repo: <https://github.com/ApolloAutomation/TEMP-1>
  - Review: [Apollo TEMP-1 Probe Temperature Sensor Review](https://smarthomescene.com/reviews/apollo-temp-1-probe-temperature-sensor-review/)
- [Olimex ESP32-POE-ISO-EA](https://www.olimex.com/Products/IoT/ESP32/ESP32-POE-ISO/)
  - Quick setup (Select Olimex): https://esphome.io/projects/?type=bluetooth&diy
  - Bluetooth proxy:
    - [ESPHome: Bluetooth Proxy](https://esphome.io/components/bluetooth_proxy/)
    - [Home Assistant: Remore Adapters](https://esphome.io/components/bluetooth_proxy/)
- [CZJUTAI JT-EL/FC31V9W-H10-IP44 Power Adapter](https://en.jutai.com/Product/ogwjssdWiFizndy.html)
  - Bought from: [123led Smart Adapter 31V](https://www.123led.nl/123led-Smart-adapter-kerstverlichting-31V-Wifi-i9442.html)
  - Details: [The Quest for Fully Local String Lights](../docs/tests/lsc-123-nl-string-lights.md)
  - Confirmed working with:
    - LSC Warm White Christmas String Light (3006847)
    - [123led.nl Kerstverlichting Extra Warm Wit & Warm Wit](https://www.123led.nl/123led-Kerstverlichting-57-meter-extra-warm-wit-warm-wit-720-lampjes-i6260.html)

## Zigbee

### Coordinator

- [SMLIGHT SLZB-06 Controller with POE](https://smlight.tech/product/slzb-06/) (x1)
  - Used with Zigbee2MQTT
  - Device reports incorrect high temperature and [sensor requires calibration](https://support.smlight.tech/supportcenter/public/en/blog/high_temp)
- [SMLIGHT SLZB-06M Controller with POE](https://smlight.tech/product/slzb-06m/) (x1-spare)

### Aqara

- [Aqara MCCGQ11LM - Door / Windows Sensor](https://zigbee.blakadder.com/Aqara_MCCGQ11LM.html) (x7)
  - Disassembly instructions before painting: [Painting contact sensors (ft. Aqara E1 disassembly)](https://community.home-assistant.io/t/hhi-painting-contact-sensors-ft-aqara-e1-disassembly/401704)
- [Aqara SJCGQ11LM - Water Leak Sensor](https://zigbee.blakadder.com/Aqara_SJCGQ11LM.html) (x5 / x1-spare)
- [Aqara VC-X01D - Valve](https://www.zigbee2mqtt.io/devices/VC-X01D.html#aqara-vc-x01d) (x1)
  - Review: [Aqara T1 Water/Gas Valve Controller Review](https://smarthomescene.com/reviews/aqara-t1-water-gas-valve-controller-review/)
- [Aqara Bulb T2 E27](https://www.zigbee2mqtt.io/devices/T2_E27.html) (x1)
  - **2025-10-02**: Installed in the outdoor light fixture. No issues, rock solid connection to the coordinator. Repaired some sensors (eg. ThirdReality) directly to it. The only concern is the device temperature, that feels a bit on the high side, especially for the indoor use, it reports 36 degrees while ambient temperature is 16.

### IKEA

- [IKEA E2201 Rodret - Dimmer](https://www.zigbee2mqtt.io/devices/E2201.html#ikea-e2201) (x1 / x2-spare)
  - Using [Awesome HA Blueprints - Controller - IKEA E2201 RODRET Dimmer](https://epmatt.github.io/awesome-ha-blueprints/docs/blueprints/controllers/ikea_e2201) for easy dimming automations
- [IKEA Tradfri E27 - Bulb](https://www.zigbee2mqtt.io/devices/LED2103G5.html) (x1)
- [IKEA Tradfri E27 - Bulb](https://www.zigbee2mqtt.io/devices/LED2201G8.html) (x3-spare)
- IKEA Tradfri E12 - Bulb (x2-spare)

### Misc

- [Univeral Infrared Remote Controller](https://zigbee.blakadder.com/Moes_UFO-R11.html) (x2)
  - Custom Quirk for ZHA: [TS1201](https://github.com/ferehcarb/zha-device-handlers/blob/dev/zhaquirks/tuya/ts1201.py)
  - Native support in Zigbee2MQTT
  - Usage instructions: [RTX Zigbee Tuya ZIR aka. TS1201](https://github.com/zigpy/zha-device-handlers/issues/1687)
  - Review: [Tuya Zigbee IR Blaster Remote ZS06 Review](https://smarthomescene.com/reviews/tuya-zigbee-infrared-ir-remote-zs06-review/)
- [Ledvance Outdoor Plug](https://zigbee.blakadder.com/Ledvance_4058075729322.html) (x1-spare)
  - *NOTE: Two plugs died after 1.5 years - one was actively used, the other was basically cold spare. Refunded by Amazon.*  
- [Heiman HS1SA Smoke Sensor](https://zigbee.blakadder.com/Heiman_HS1SA.html) (x5)
  - Review: [Heiman ZigBee Smoke Sensor And Alarm Review](https://smarthomescene.com/reviews/heiman-zigbee-smoke-sensor-and-alarm-review/)
- [Lonsonho Tuya Zigbee Smart Plug 16A EU](https://zigbee.blakadder.com/Lonsonho_TS0121.html) (x1 / x2-spare)
  - **2026-08-15**: Two devices out of four died over the span of 1 year. Plug constantly turns on / off.
- Tuya SZ-T04 - Temperature & Humidity (x1)
  - Custom Quirk: [TS0601 Temperature](https://github.com/jacekk015/zha_quirks/blob/main/ts0601_temperature.py)
  - Custom Quirk Issue Thread: [TZE200_locansqn TS0601 Temp / Humi / Clock](https://github.com/zigpy/zha-device-handlers/issues/1286)
  - Review: [Zigbee Temperature & Humidity Sensor With A Screen SZ-T04 Review](https://smarthomescene.com/reviews/zigbee-temperature-humidity-sensor-with-a-screen-sz-t04-review/)
- [Tuya WSD500A - Temperature and Humidity Sensor](https://zigbee.blakadder.com/Tuya_WSD500A.html) (x5)
  - Review: [Tuya Temperature & Humidity Sensor WSD500A](https://smarthomescene.com/reviews/tuya-temperature-humidity-sensor-wsd500a/)
- [ThirdReality Smart Soil Moisture Sensor](https://www.zigbee2mqtt.io/devices/3RSM0147Z.html) (x6)
  - Review: [ThirdReality Smart Soil Moisture Sensor Review](https://smarthomescene.com/reviews/thirdreality-smart-soil-moisture-sensor-review/)

## Xiaomi (BLE)

- [Plant Sensor - HHCC HHCCJCY01](https://esphome.io/components/sensor/xiaomi_ble.html?fbclid=IwZXh0bgNhZW0CMTAAAR38jsIqiCFlHGqq2riR1D2kFn9CKpR2cV1XfjHqSVYGuj0uJQwKFP6W2Gc_aem_t7kL8tHXd7t1HfHCv7Mosw#hhccjcy01) (x14)
  - Review on [Smart Home Scene](https://smarthomescene.com/reviews/xiaomi-miflora-plant-sensor-tuya-version-hhccjcy10-review/)
- Presence Sensor - XMOSB01XS (x3)
  - Review on [Smart Home Scene](https://smarthomescene.com/reviews/xiaomi-battery-ble-occupancy-sensor-review/)

## Flic (replaced with Shelly buttons)

- [Flic Hub LR](https://flic.io/shop/flic-hub-lr) (x1-spare)
  - Hub setup requires account creation with email, however the registration process does not send any
    confirmation emails , hence even the bogus email address can be provided
  - Hub supports MQTT integration with custom JS scripts:
    - [flic2hass](https://github.com/id628/flic2hass) - MQTT integration by **id628** ([discussion](https://community.home-assistant.io/t/direct-flic-button-via-flic-hub-mqtt-integration-cloudless/553108))
    - [flic-hub-sdk-mqtt-js](https://github.com/50ButtonsEach/flic-hub-sdk-mqtt-js) - MQTT client
- [Flic2 Button](https://flic.io/flic2) (x3-spare)
- [Flic Twist](https://flic.io/twist) (x2)
  - **2026-11-06**: Official HASS integration finally fully supports Twist without jumping through the hoops. Connected via Olimex bluetooth proxy and will replace the IKEA's Rodret dimmers.
  - **2026-11-07**: Button events are not working if Twist's firmware is version 1 (it is visible in the integration after pairing). If the firmware version is 2, everything works perfectly.
    The solution is:
      - clean the dust off the Flic Hub LR
      - update hub's firmware (full hub reset might be required)
      - fully reset the Twist (extract batteries, insert batteries back and quickly hold the button for 15 seconds)
      - pair Twist to Flic Hub
      - just give it 10-15 minutes (seems like Twist's firmware is updated automatically, I could not find any means to force it)
      - reset the Twist again
      - re-pair to Home Assistant (it should report firmware version 2 now)

## Shelly

- [Shelly Plus 2PM](https://www.shelly.com/en-nl/products/product-overview/shelly-plus-2-pm) (x2)
- [Shelly 1PM Mini Gen3](https://www.shelly.com/en-nl/products/product-overview/shelly-1-pm-mini-gen3) (x1)
- [Shelly PM Mini Gen3](https://www.shelly.com/products/shelly-pm-mini-gen3) (x1-spare)
- [Shelly Pro EM-50](https://www.shelly.com/products/shelly-pro-em-50) (x1-spare)
- [Shelly 1 Mini Gen3](https://www.shelly.com/en/products/shop/shelly-1-mini-gen-3) (x1)
- [Shelly Dimmer2](https://www.shelly.com/en/products/shop/shelly-dimmer2) (x1 / x1-spare)
- [Shelly BLU H&T](https://www.shelly.com/en-nl/products/product-overview/shelly-blu-h-and-t) (x1)
- [Shelly BLU Button Tough 1](https://www.shelly.com/en-nl/products/product-overview/shelly-blu-button-tough-1-matte-black) (x3)
- [Shelly Power Strip 4 Gen4](https://www.shelly.com/products/shelly-power-strip-4-gen4) (x2)
  - **2025-09-28**: Connected to HASS via Shelly integration, paired to ZigBee network to act as a router;
  - **2025-10-01**: Started to experience [SRSP - SYS - ping after 6000ms on Z2M start](https://support.smlight.tech/supportcenter/public/en/blog/sys_ping_6000) error on the coordinator
  - **2025-10-12**: [Device experiences intermittent issues with UI connectivity](/docs/tests/shelly-power-strip-4-gen4.md)
  - ~~**2025-12-15**: The issue with the coordinator seems to be resolved after the upgrade to **Zigbee2MQTT 2.7.1**~~
  - **2025-12-15**: The UI issues are no longer present for whatever reason.
  - **2025-12-29**: The issues with unresponsive Zigbee network continues, rebooting the coordinator for now to resolve.
    Other people seem to be experiencing similar issue: [ref](https://community.home-assistant.io/t/zigbee-network-instability-flooding-with-two-shelly-power-strip-4-gen4-zigbee2mqtt-cc2652p7/936623).
  - **2026-11-06**: Both strips are absolutely rocksolid. Initially resolved the ZigBee network instability by manually configuring mesaging intervals. But newer firmware versions already incorporate all the proper settings, so the network operates without any issues. 
- [Shelly Dimmer4](https://www.shelly.com/en/products/shop/shelly-dimmer2) (x2-spare)

## [HomeWizard](ttps://www.home-assistant.io/integrations/homewizard/)

- [HomeWizard P1 Meter](https://www.homewizard.com/nl/shop/wi-fi-p1-meter/)
- [HomeWizard Plug-In Battery](https://www.homewizard.com/nl/shop/plug-in-battery/)
