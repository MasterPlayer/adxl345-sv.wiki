This page is description of configuration register space

Configuration needed for control component. It consists of 64 registers, where 16 registers used for control component, and 48 registers realize buffer for holding data from device, which readed from FIFO queue when FIFO interrupt from component ADXL345 asserted.

All registers have width of 32 bit. Access to register realized over AXI-Lite protocol

registers with offsets 0x00-0x3F intended for control device
registers with offsets 0x40-0xFF intended for store data from device, which readed from ADXL345 in WATERMARK/OVERRUN interrupt processing.

# Configuration register space

OFFSET | REGISTER NAME | ACCESS | DESCRIPTION 
-------|---------------|--------|------------
0x00 | [CTL_REG](https://github.com/MasterPlayer/adxl345-sv/wiki/Configuration-register-space#1-ctl_reg-offset-0x00) | R/W | Component control register for enable/disable many functions
0x04 | [REQUEST_INTERVAL_REG](https://github.com/MasterPlayer/adxl345-sv/wiki/Configuration-register-space#2-request_interval_reg-offset-0x04) | R/W | Request interval of data from device value in clock period value
0x08 | [DATA_WIDTH_REG](https://github.com/MasterPlayer/adxl345-sv/wiki/Configuration-register-space#3-data_width_reg-offset-0x08) | R | Number of bytes in data bus
0x0C | [READ_VALID_COUNT_REG](https://github.com/MasterPlayer/adxl345-sv/wiki/Configuration-register-space#4-read_valid_count_reg-offset-0x0C) | R | Number of readed words from device per second
0x10 | [WRITE_VALID_COUNT_REG](https://github.com/MasterPlayer/adxl345-sv/wiki/Configuration-register-space#5-write_valid_count_reg-offset-0x10) | R | Number of writed words to device ADXL345 per second
0x14 | [WRITE_TRANSACTIONS_REG](https://github.com/MasterPlayer/adxl345-sv/wiki/Configuration-register-space#6-write_transactions_reg-offset-0x14) | R | Number of packets sended to device 
0x18 | [READ_TRANSACTIONS_REG](https://github.com/MasterPlayer/adxl345-sv/wiki/Configuration-register-space#7-read_transactions_reg-offset-0x18) | R | Number of packets received from device 
0x1C | [CLK_PERIOD_REG](https://github.com/MasterPlayer/adxl345-sv/wiki/Configuration-register-space#8-clk_period_reg-offset-0x1c) | R | Clock period value for internal calculations 
0x20 | [FIFO_STATUS_REG](https://github.com/MasterPlayer/adxl345-sv/wiki/Configuration-register-space#9-fifo_status_reg-offset-0x20) | R | Status of fifo mode register 
0x24 | [OPT_REQUEST_INTERVAL_REG](https://github.com/MasterPlayer/adxl345-sv/wiki/Configuration-register-space#10-opt_request_interval-offset-0x24) | R | Optimal interval for requests data from device according selected bandwidth speed 
0x28 | [CALIBRATION_COUNT_LIMIT_REG](https://github.com/MasterPlayer/adxl345-sv/wiki/Configuration-register-space#11-calibration_count_limit_reg-offset-0x28) | R/W | Number for limit calibration requests data from device 
0x2C | [CALIBRATION_TIME_REG](https://github.com/MasterPlayer/adxl345-sv/wiki/Configuration-register-space#12-calibration_time-offset-0x2c) | R | Number of clock periods spend for calibration
0x30 | RESERVED | N/A | Reserved register
0x34 | RESERVED | N/A | Reserved register
0x38 | RESERVED | N/A | Reserved register
0x3C | RESERVED | N/A | Reserved register


***



OFFSET | REGISTER NAME | ACCESS | BITS[31:24] | BITS[23:16] | BITS[15: 8] | BITS[ 7: 0]  
-------|---------------|--------|-------------|-------------|-------------|------------
0x40 |  data_register_0 | R | DATAY1_0 | DATAY0_0 | DATAX1_0 | DATAX0_0 
0x44 |  data_register_1 | R | DATAX1_1 | DATAX0_1 | DATAZ1_0 | DATAZ0_0 
0x48 |  data_register_2 | R | DATAZ1_1 | DATAZ0_1 | DATAY1_1 | DATAY0_1 
0x4C |  data_register_3 | R | DATAY1_2 | DATAY0_2 | DATAX1_2 | DATAX0_2 
0x50 |  data_register_4 | R | DATAX1_3 | DATAX0_3 | DATAZ1_2 | DATAZ0_2 
0x54 |  data_register_5 | R | DATAZ1_3 | DATAZ0_3 | DATAY1_3 | DATAY0_3 
0x58 |  data_register_6 | R | DATAY1_4 | DATAY0_4 | DATAX1_4 | DATAX0_4 
0x5C |  data_register_7 | R | DATAX1_5 | DATAX0_5 | DATAZ1_4 | DATAZ0_4 
0x60 |  data_register_8 | R | DATAZ1_5 | DATAZ0_5 | DATAY1_5 | DATAY0_5 
0x64 |  data_register_9 | R | DATAY1_6 | DATAY0_6 | DATAX1_6 | DATAX0_6 
0x68 | data_register_10 | R | DATAX1_7 | DATAX0_7 | DATAZ1_6 | DATAZ0_6 
0x6C | data_register_11 | R | DATAZ1_7 | DATAZ0_7 | DATAY1_7 | DATAY0_7 
0x70 | data_register_12 | R | DATAY1_8 | DATAY0_8 | DATAX1_8 | DATAX0_8 
0x74 | data_register_13 | R | DATAX1_9 | DATAX0_9 | DATAZ1_8 | DATAZ0_8 
0x78 | data_register_14 | R | DATAZ1_9 | DATAZ0_9 | DATAY1_9 | DATAY0_9 
0x7C | data_register_15 | R | DATAY1_10 | DATAY0_10 | DATAX1_10 | DATAX0_10 
0x80 | data_register_16 | R | DATAX1_11 | DATAX0_11 | DATAZ1_10 | DATAZ0_10 
0x84 | data_register_17 | R | DATAZ1_11 | DATAZ0_11 | DATAY1_11 | DATAY0_11 
0x88 | data_register_18 | R | DATAY1_12 | DATAY0_12 | DATAX1_12 | DATAX0_12 
0x8C | data_register_19 | R | DATAX1_13 | DATAX0_13 | DATAZ1_12 | DATAZ0_12 
0x90 | data_register_20 | R | DATAZ1_13 | DATAZ0_13 | DATAY1_13 | DATAY0_13 
0x94 | data_register_21 | R | DATAY1_14 | DATAY0_14 | DATAX1_14 | DATAX0_14 
0x98 | data_register_22 | R | DATAX1_15 | DATAX0_15 | DATAZ1_14 | DATAZ0_14 
0x9C | data_register_23 | R | DATAZ1_15 | DATAZ0_15 | DATAY1_15 | DATAY0_15 
0xA0 | data_register_24 | R | DATAY1_16 | DATAY0_16 | DATAX1_16 | DATAX0_16 
0xA4 | data_register_25 | R | DATAX1_17 | DATAX0_17 | DATAZ1_16 | DATAZ0_16 
0xA8 | data_register_26 | R | DATAZ1_17 | DATAZ0_17 | DATAY1_17 | DATAY0_17 
0xAC | data_register_27 | R | DATAY1_18 | DATAY0_18 | DATAX1_18 | DATAX0_18 
0xB0 | data_register_28 | R | DATAX1_19 | DATAX0_19 | DATAZ1_18 | DATAZ0_18 
0xB4 | data_register_29 | R | DATAZ1_19 | DATAZ0_19 | DATAY1_19 | DATAY0_19 
0xB8 | data_register_30 | R | DATAY1_20 | DATAY0_20 | DATAX1_20 | DATAX0_20 
0xBC | data_register_31 | R | DATAX1_21 | DATAX0_21 | DATAZ1_20 | DATAZ0_20 
0xC0 | data_register_32 | R | DATAZ1_21 | DATAZ0_21 | DATAY1_21 | DATAY0_21 
0xC4 | data_register_33 | R | DATAY1_22 | DATAY0_22 | DATAX1_22 | DATAX0_22 
0xC8 | data_register_34 | R | DATAX1_23 | DATAX0_23 | DATAZ1_22 | DATAZ0_22 
0xCC | data_register_35 | R | DATAZ1_23 | DATAZ0_23 | DATAY1_23 | DATAY0_23 
0xD0 | data_register_36 | R | DATAY1_24 | DATAY0_24 | DATAX1_24 | DATAX0_24 
0xD4 | data_register_37 | R | DATAX1_25 | DATAX0_25 | DATAZ1_24 | DATAZ0_24 
0xD8 | data_register_38 | R | DATAZ1_25 | DATAZ0_25 | DATAY1_25 | DATAY0_25 
0xDC | data_register_39 | R | DATAY1_26 | DATAY0_26 | DATAX1_26 | DATAX0_26 
0xE0 | data_register_40 | R | DATAX1_27 | DATAX0_27 | DATAZ1_26 | DATAZ0_26 
0xE4 | data_register_41 | R | DATAZ1_27 | DATAZ0_27 | DATAY1_27 | DATAY0_27 
0xE8 | data_register_42 | R | DATAY1_28 | DATAY0_28 | DATAX1_28 | DATAX0_28 
0xEC | data_register_43 | R | DATAX1_29 | DATAX0_29 | DATAZ1_28 | DATAZ0_28 
0xF0 | data_register_44 | R | DATAZ1_29 | DATAZ0_29 | DATAY1_29 | DATAY0_29 
0xF4 | data_register_45 | R | DATAY1_30 | DATAY0_30 | DATAX1_30 | DATAX0_30 
0xF8 | data_register_46 | R | DATAX1_29 | DATAX0_29 | DATAZ1_30 | DATAZ0_30 
0xFC | data_register_47 | R | DATAZ1_31 | DATAZ0_31 | DATAY1_31 | DATAY0_31 

***

## 1. CTL_REG (offset 0x00)

Control register enable/disable requests, interrupts, change I2C address of device, reset device, perform calibration, acknowledge for interrupts
Offset address is 0x00.

### 1.1. Fields

Field name | Bits | Mask | Access | Description
-----------|------|------|--------|------------
RESET_LOGIC | [0] | 0x00000001 | R/W | Perform reset this component internal logic, disable all requests of data, reset device register space, reset values address, request_interval to default value. Self-cleared after RESET_DURATION interval, no user intervention for deassert this bit.
REQUEST_ENABLE | [1] | 0x00000002 | R/W | Enable request data from device with REQUEST_INTERVAL intervals. 
IRQ_ALLOW | [2] | 0x00000004  | R/W | Allows interrupt processing in component and allow interrupt signal generating to processor 
SINGLE_REQUEST | [3] | 0x00000008 | R/W | Perform single request data from device. Completion of this operation in CTL_REG[6] bit. Self-cleared, no user intervention for deassert this signal
INTR_ACK | [4] | 0x00000010 | R/W | Interrupt ACK from processor deassert ADXL_IRQ signal from component to processor. When interrupt processed on processor, processor deassert ADXL_IRQ signal over writing this bit is 1. 
CALIBRATION | [5] | 0x00000020 | R/W | Run calibration process in component. Read this bit show status of interrupt. 0 - Calibration complete, 1 - Calibration in progress. Self cleared after calibration was completed, no user intervention for deassert this bit.
SINGLE_REQUEST_PERFORMED | [6] | 0x00000400 | RO | Status bit for signalize about single_request perform. if asserted, then single request completely performed, if 0 then single request in progress. Writing this bit has no effect
ON_WORK | [7] | 0x00000800 | RO | If asserted, then internal logic perform some work, such as processing interrupts, requesting data or perform single requests, perform calibration. Writing this bit has no effect
I2C_ADDRESS | [14:8] | 0x00007F00 | R/W | Address of device I2C without R/W bit. With this address component perform all transactions Read or Write to device 
LINK_ON | [15] | 0x00008000 | RO | Link with device. Asserts if DEVICE_ID readed successfully and device register[0] = 0xE5. Writing this bit has no effect
VERSION_MINOR | [23:16] | 0x00FF0000 | RO | Minor version of component. Writing this bit has no effect
VERSION_MAJOR | [31:24] | 0xFF000000 | RO | Major version of component. Writing this bit has no effect

***

## 2. REQUEST_INTERVAL_REG (offset 0x04)

This register limits internal clock period counter for perform requests to device ADXL345 with fixed intervals. User can set new request interval of data for any value. Width of this register is 32 bits.

### 2.1 Equation

Convertation to seconds must be follow for next equation : 

_RequestIntervalSec = REQUEST_INTERVAL_REG/CLK_PERIOD_REG_

***

## 3. DATA_WIDTH_REG (offset 0x08)

This register hold information about data width in bits. Needs for calculate data speed, data count and etc. For statistics. Width of this register is 32 bits

***

## 4. READ_VALID_COUNT_REG (offset 0x0C)

This register hold value for last 1 second of work component, new data update for 1 second and show **how many words received from ADXL345 device**. Need for calculate speed in words per second. Width of this register is 32 bit.

### 4.1 Equation 

Speed in bits calculated as follow equation : 

`DataSpeed = READ_VALID_COUNT_REG/CLOCK_PERIOD*DATA_WIDTH` bit/s


***

## 5. WRITE_VALID_COUNT_REG (offset 0x10)

This register hold value for last 1 second of work component, new data update for 1 second and show **how many words sended from ADXL345**. Need for calculate speed in words/second. Width of this register is 32 bit.

### 5.1 Equation 

Speed in bits calculated as follow equation : 

`DataSpeed = READ_VALID_COUNT_REG/CLOCK_PERIOD*DATA_WIDTH` bit/s


***

## 6. WRITE_TRANSACTIONS_REG (offset 0x14)

This register hold and store number of packets which sended to ADXL345 device. Needs for collecting statistics. This value read only. Reset statistics counters perform over RESET_LOGIC bit. Writing from AXI interface new data has no effect.

***

## 7. READ_TRANSACTIONS_REG (offset 0x18)

This register hold and store number of packets which received from ADXL345 device. Needs for collecting statistics. This value read only. Reset statistics counters perform over RESET_LOGIC bit. Writing from AXI interface new data has no effect.

*** 

## 8. CLK_PERIOD_REG (offset 0x1C) 

This register store value of CLK period signal in Hertz and need for calculation internal counters, such as calibration time, speeds, optimal request interval value. Software can read this register for next calculation for statistics. This value read only. Writing from AXI interface new data has no effect.

***

## 9. FIFO_STATUS_REG (offset 0x20)

This register hold status. 

### 9.1. Fields

Field name | Bits | Mask | Access | Description
-----------|------|------|--------|------------
ROM_ADDRESS | [7:0] | 0x000000FF | RO | current address of ROM memory
OVERRUN | [8] | 0x00000100 | RO | current status of FIFO in ADXL345. 
RESERVED | [31:9] | 0xFFFFFE00 | N/A | reserved fields

***

## 10. OPT_REQUEST_INTERVAL (offset 0x24)

Calculated from component optimal request interval according BW_RATE value and CLK_PERIOD. 

### Equation

Optimal interval calculated as : 

OPT_REQUEST_INTERVAL = CLK_PERIOD/BW_RATE

Optimal request interval store value in clock periods. 

where BW_RATE is ADXL345 register, CLK_PERIOD - configuration register (offset 0x1C)

***

## 11. CALIBRATION_COUNT_LIMIT_REG (offset 0x28)

This register sets number of steps for perform calibration. This value must be power of two. 
If this value of register is very big, calibration of ADXL345 take long of time, but more accuracy. 

*** 

## 12. CALIBRATION_TIME (offset 0x2C)

This register show time in clock periods how long time calibration performed

For convert clock periods to seconds use next equation 

CALIB_TIME_IN_SECONDS = CALIBRATION_TIME/CLK_PERIOD;

## data_register_0-data_register_15 (offset 0x40-0xFF)  

Register store value of DATAX0/DATAX1/DATAY0/DATAY1/DATAZ0/DATAZ1 from ADXL345, readed if OVERRUN interrupt or WATERMARK interrupt asserted and processed in this component. API allow read and decode this data to RAW or Gravity values
