# STM32_UART_Bootloader
A custom UART bootloader for STM32 (ARM Cortex-M) microcontrollers. It receives new application binaries over a serial interface, validates firmware integrity, erases and programs the target flash region, and safely transfers execution to the updated application.
