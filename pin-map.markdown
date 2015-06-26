# Pin map

*Further information in the device datasheet: [STM32F405RG](http://www.st.com/web/catalog/mmc/FM141/SC1169/SS1577/LN1035/PF252144?s_searchtype=partnumber#)

|   Pin    |  LQFP64  | Board Function |         Other Function             |
| -------- | -------- | -------------- | ---------------------------------- |
| PA0      |   14     | 1 (UART TX)    | TIM2_CH1_ETR / TIM5_CH1 / TIM8_ETR / ADC123_IN0 |
| PA1      |   15     | 0 (UART RX)    | TIM5_CH2 / TIM2_CH2 / ADC123_IN1             |
| PA2      |   16     | A3 (GPIO)      | ADC123_IN2                         |
| PA3      |   17     | USB ULPI D0    |  -                                 |
| PA4      |   20     | A9 (GPIO)      |  ADC12_IN4 / DAC_OUT1              |
| PA5      |   21     | USB ULPI CLK   |  -                                 |
| PA6      |   22     | A10 (GPIO)     | TIM8_BKIN / TIM13_CH1 / TIM3_CH1 / TIM1_BKIN / ADC12_IN6 |
| PA7      |   23     | A11 (GPIO)     | TIM8_CH1N / TIM14_CH1 / TIM3_CH2 / TIM1_CH1N / ADC12_IN7 |
| PA8      |   41     | 3 (PWM)        | MCO1 / USART1_CK / I2C_SCL / OTG_FS_SOF |
| PA9      |   42     | 5 (PWM)        | USART1_TX                          |
| PA10     |   43     | 6 (PWM)        | USART1_RX                          |
| PA11     |   44     | 9 (PWM)        | USART1_CTS / CAN1_RX               |
| PA12     |   45     | 7 (GPIO)       | USART1_RTS / CAN1_TX               |
| PA13     |   46     | SWDIO          | -                                  |
| PA14     |   49     | SWCLK          | -                                  |
| PA15     |   50     | 10 (SPI NSS)   | I2S3_WS / TIM2_CH1_ETR /              |
| PB0      |   26     | USB ULPI D1    | -                                  |
| PB1      |   27     | USB ULPI D2    | -                                  |
| PB2      |   28     | 14 (GPIO)      | -                                  |
| PB3      |   55     | SWO            | -                                  |
| PB4      |   56     | NC             | -                                  |
| PB5      |   57     | USB ULPI D7    | -                                  |
| PB6      |   58     | A5 (SCL)       | USART1_TX /TIM4_CH1 /              |
| PB7      |   59     | A4 (SDA)       | USART1_RX /TIM4_CH2 /              |
| PB8      |   61     | A0 (GPIO)      | TIM4_CH3 / TIM10_CH1 / I2C1_SCL/ SDIO_D4/ CAN1_RX |
| PB9      |   62     | A6 (GPIO)      | TIM4_CH4 / TIM11_CH1 / I2C1_SDA / SDIO_D5 / CAN1_TX |
| PB10     |   29     | USB ULPI D3    | -                                  |
| PB11     |   30     | USB ULPI D4    | -                                  |
| PB12     |   33     | USB ULPI D5    | -                                  |
| PB13     |   34     | USB ULPI D6    | -                                  |
| PB14     |   35     | 2 (GPIO)       | TIM1_CH2N / TIM12_CH1 / TIM8_CH2N  |
| PB15     |   36     | 4 (GPIO)       | TIM1_CH3N / TIM8_CH3N / TIM12_CH2  |
| PC0      |   8      | USB ULPI STP   | -                                  |
| PC1      |   9      | A8 (GPIO)      | ADC123_IN11                        |
| PC2      |   10     | USB ULPI DIR   | -                                  |
| PC3      |   11     | USB ULPI NXT   | -                                  |
| PC4      |   24     | 16 (GPO)       | ADC12_IN14                         |
| PC5      |   25     | 15 (GPO)       | ADC12_IN15                         |
| PC6      |   37     | LED 4 (D13)    | TIM8_CH1 / USART6_TX / TIM3_CH1 / SDIO_D6 |
| PC7      |   38     | LED 3 (D12)    | TIM8_CH2 / USART6_RX / TIM3_CH2 / SDIO_D7                |
| PC8      |   39     | LED 2 (D11)    | TIM8_CH3 / TIM3_CH3 / USART6_CK / SDIO_D0|
| PC9      |   40     | 17 - LED 1 (D10)    | I2S_CKIN/ MCO2 / TIM8_CH4/I2C_SDA /SDIO_D1 |
| PC10     |   51     | 13 (SPI SCLK)  | I2S3_CK / UART4_TX / USART3_TX / SDIO_D2|
| PC11     |   52     | 12 (SPI MISO)  | UART4_RX / SDIO_D3 / USART3_RX /  I2S3ext_SD |
| PC12     |   53     | 11 (SPI MOSI)  | TIM2_CH1_ETR / TIM5_CH1 / TIM8_ETR |
| PC13     |   2      | A1             | -                                  |
| PC14     |   3      | A7             | -                                  |
| PC15     |   4      | A2             | -                                  |
| PD2      |   54     | 8              | SDIO_CMD (**)                      |
| PH0      |   5      | OSC_IN         | -                |
| PH1      |   6      | OSC_OUT        | -                |
| NRST     |   7      | Push button    | -                |
