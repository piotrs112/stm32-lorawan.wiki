# STM32 LoRa
This project uses Nucleo STM32L152RE dev boards with USI STM32 LoRa Expansion (I-NUCLEO-LRWAN1) shields. A BME280 temperature

## Idea
The idea is to use a Nucleo with a LoRa shield and the BME280 temperature, humidity and pressure sensor to gather weather data and send them to another Nucleo wirelessly. Then, the other Nucleo will share the data over UART (with a computer or another embedded system).

## Hardware tests
The hardware has been tested by using an Arduino example for LoRa ping pong. To recreate:

- Install Arduino IDE (we used 1.8.19)
- Follow [these instructions](https://github.com/stm32duino/wiki/wiki/Getting-Started) to set up the STM32 boards (but choose the Nucleo L152RE instead)
- Install the `STM32duino I-NUCLEO-LRWAN1` library