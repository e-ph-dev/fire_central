#idf_component_register(
#    SRCS
#        "main.c"
#        "lora.c"
#        "mqtt.c"
#        "rtc.c"
#        "utils.c"
#        "wifi.c"
#        "wind_direction.c"
#        "wind_speed.c"
#
#    INCLUDE_DIRS
#        "."
#        "../include"
#    REQUIRES
#       mqtt
#)

idf_component_register(
    SRCS
        "main.c"
        "lora.c"
        "wifi.c"
        "mqtt_wrap.c"
        "rtc.c"
        "utils.c"
        "wind_speed.c"
        "wind_direction.c"
    INCLUDE_DIRS "include"
    REQUIRES
        nvs_flash
        esp_wifi
        esp_event
        lwip
        wpa_supplicant
        esp_driver_spi
        esp_driver_uart
        esp_adc
        efuse
        mqtt
        i2cdev
        ds3231
)
