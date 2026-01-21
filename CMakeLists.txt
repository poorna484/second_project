cmake_minimum_required(VERSION 3.10)
project(MyFirmware C)

set(CMAKE_C_STANDARD 11)

# Find objcopy (host or ARM)
if(NOT DEFINED CMAKE_TOOLCHAIN_FILE)
    find_program(CMAKE_OBJCOPY
        NAMES arm-none-eabi-objcopy objcopy
    )
endif()

add_executable(myfirmware.elf
    src/main.c
)

# Generate .bin from .elf
add_custom_command(
    TARGET myfirmware.elf POST_BUILD
    COMMAND ${CMAKE_OBJCOPY} -O binary
            $<TARGET_FILE:myfirmware.elf>
            ${CMAKE_CURRENT_BINARY_DIR}/myfirmware.bin
    COMMENT "Generating .bin from .elf"
)

# --------------------------
# Unit Testing Section
# --------------------------
enable_testing()

add_executable(unit_tests
    tests/test_main.c
)

add_test(NAME firmware_unit_tests COMMAND unit_tests)

