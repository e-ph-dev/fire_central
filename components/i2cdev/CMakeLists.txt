idf_component_register(
    SRCS
        "i2cdev.c"
    INCLUDE_DIRS "include"
    REQUIRES
        esp_driver_i2c
        esp_driver_gpio
        esp_idf_lib_helpers
)
