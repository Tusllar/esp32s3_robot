idf_component_register(SRCS "hello_world_main.c"
                       PRIV_REQUIRES spi_flash micro_ros_espidf_component
                       INCLUDE_DIRS "")
add_compile_definitions(RCL_MICROROS)
