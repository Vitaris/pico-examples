add_executable(pio_stepdir)

pico_generate_pio_header(pio_stepdir ${CMAKE_CURRENT_LIST_DIR}/stepdir.pio)

target_sources(pio_stepdir PRIVATE stepdir.c)

target_link_libraries(pio_stepdir PRIVATE pico_stdlib hardware_pio)

pico_enable_stdio_usb(pio_stepdir 1)

pico_add_extra_outputs(pio_stepdir)

# add url via pico_set_program_url
example_auto_set_url(pio_stepdir)
