#idf_component_register(
#    SRCS ds3231.c
#    #INCLUDE_DIRS .
#    INCLUDE_DIRS "include"
#    REQUIRES i2cdev log esp_idf_lib_helpers
#)



idf_component_register(
    SRCS "ds3231.c"
    INCLUDE_DIRS "include"
    REQUIRES i2cdev
)