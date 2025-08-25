# Welcome to the KlicIrrigationSystemFab2 wiki!

Here we are going to define the different components needed as sensors, display models, etc.
as well as diagrams that help to do the installation.

# General Description

This is the second version of a board to control an irrigation system, mainly for a garden that can have 4 zones. But the design tries to be as general as possible so it can be used in different scenarios to control devices with any voltage.

The board has 5 relays, 4 to control the valves an 1 to turn on/off the source to provide the voltage to be send in the other 4 relays.


# Main Board

This is a custom design done using [EasyEDA tool](https://pro.easyeda.com/)  
- [Schematics](./docs/Klic_IrrigationSystem_V2.pdf)

<img src="./images/PCB_Irrigation.png" alt="Board Layout" style="width:50%; height:auto;">


*WIP*

## Issues

The gate component **_U36_** is incorrect, instead of being an **AND** gate, it has a **NAND** gate. therefore:
- The dip switch 5 must be set in **On**
- The _reley5_ must be cinfigured as _activeLow_ 
    - ``iRelays.addRelay(RELAY5_PIN, true, false, true);`` second parameter in _true_.

## Reworks

Yeah, some mistakes due we didn't review before sending the design to manufacture. So some reworks are required.

- IO pin to control Relay5 changed from _IO0_ to _IO2_
  ![rework1](./images/rework_io0_to_io2.png)


*WIP*

# Components

- ESP-32 D1-mini development board [Link](https://es.aliexpress.com/item/1005006661449926.html?spm=a2g0o.detail.pcDetailBottomMoreOtherSeller.5.5a11B4ziB4zi2S&gps-id=pcDetailBottomMoreOtherSeller&scm=1007.40050.354490.0&scm_id=1007.40050.354490.0&scm-url=1007.40050.354490.0&pvid=bee789f4-c52b-490c-b818-ef7a374eb7db&_t=gps-id:pcDetailBottomMoreOtherSeller,scm-url:1007.40050.354490.0,pvid:bee789f4-c52b-490c-b818-ef7a374eb7db,tpp_buckets:668%232846%238116%232002&pdp_ext_f=%7B%22order%22%3A%2284%22%2C%22eval%22%3A%221%22%2C%22sceneId%22%3A%2230050%22%7D&pdp_npi=4%40dis%21MXN%2178.90%2178.90%21%21%2129.72%2129.72%21%402103241117522703843436268e6dd5%2112000037953299582%21rec%21MX%21838719893%21XZ&utparam-url=scene%3ApcDetailBottomMoreOtherSeller%7Cquery_from%3A)
- Display LCD TFT SPI 1.8 inches  128x160, ST7735S, 3,3 V [Link](https://es.aliexpress.com/item/1005006139962558.html?spm=a2g0o.productlist.main.3.3edd2cf0lKgE4j&algo_pvid=d923981c-4aa6-47bc-b97a-08ded7a259cf&aem_p4p_detail=202310311858103762101211973200001020842&algo_exp_id=d923981c-4aa6-47bc-b97a-08ded7a259cf-1&pdp_npi=4%40dis%21MXN%2156.82%2141.65%21%21%2122.55%21%21%40210324a716988038901868237e8a88%2112000035938873861%21sea%21MX%214312309911%21&curPageLogUid=ttN4QYWdlJWX&search_p4p_id=202310311858103762101211973200001020842_2)
- Oled display I2C LCD de 0.96 inches, 128X64, SSD1306 [Link](https://es.aliexpress.com/item/1005001861762328.html?gatewayAdapt=glo2esp#nav-specification)
- Real Time Clock (RTC) DS1307 module [Link](https://es.aliexpress.com/item/1005003750606506.html?spm=a2g0o.productlist.main.6.31172aa5EMLDnO&algo_pvid=e1e60230-dca6-4459-896a-012efdacc09d&algo_exp_id=e1e60230-dca6-4459-896a-012efdacc09d-5&pdp_ext_f=%7B%22order%22%3A%227%22%2C%22eval%22%3A%221%22%7D&pdp_npi=4%40dis%21MXN%215.90%215.33%21%21%210.31%210.28%21%402101c59817522705413401667e798a%2112000027036460552%21sea%21MX%21838719893%21X&curPageLogUid=zOvVnusiGGwE&utparam-url=scene%3Asearch%7Cquery_from%3A)
- Humidity Sensor [Link](https://es.aliexpress.com/item/1005009118365793.html?spm=a2g0o.productlist.main.8.405b52c89ATGf5&aem_p4p_detail=202507111453312461256632331100001638833&algo_pvid=19b344b5-2cdb-4caa-a565-05b124f15070&algo_exp_id=19b344b5-2cdb-4caa-a565-05b124f15070-7&pdp_ext_f=%7B%22order%22%3A%224%22%2C%22eval%22%3A%221%22%7D&pdp_npi=4%40dis%21MXN%2110.01%218.02%21%21%213.77%213.02%21%40210330dd17522708110865741e290f%2112000047979847129%21sea%21MX%21838719893%21X&curPageLogUid=VmXMStBa221W&utparam-url=scene%3Asearch%7Cquery_from%3A&search_p4p_id=202507111453312461256632331100001638833_2)
- Rain Sensor [Link](https://es.aliexpress.com/item/1005007987689565.html?spm=a2g0o.productlist.main.5.27b4b952kdIteL&algo_pvid=6f0fcee8-8618-4f32-8829-769119029557&algo_exp_id=6f0fcee8-8618-4f32-8829-769119029557-4&pdp_ext_f=%7B%22order%22%3A%221430%22%2C%22eval%22%3A%221%22%2C%22orig_sl_item_id%22%3A%221005007987689565%22%2C%22orig_item_id%22%3A%221005008313970274%22%7D&pdp_npi=4%40dis%21MXN%2150.38%2125.19%21%21%2118.98%219.49%21%402101d9ee17522708536964800eaf6f%2112000043169280087%21sea%21MX%21838719893%21X&curPageLogUid=ZrMhZZDdix9D&utparam-url=scene%3Asearch%7Cquery_from%3A)


# Resources

to convert images for TFT display, from JPG to an array
- [ImageConverter](http://www.rinkydinkelectronics.com/t_imageconverter565.php)

