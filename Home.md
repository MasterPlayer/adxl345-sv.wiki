Welcome to the adxl345-sv wiki!

# Description

ADXL345 realize access to register space device registers and configuration over AXI-Lite interface.
Software includes functions, definitions and other for work with 

## Configuration interface description

Configuration includes registers and methods for definite how component make requests to device and receive data from device. 
Configuration: 

1. Enable/Disable request data to/from device
2. Enable/Disable interrupt support
3. Set request intervals 
4. Statistics counters
5. Perform single time requests for reading data. 

### Register space for configuration interface

All Register map presented on table

RegNumber | Register name | Offset 
-|-|- 
1 | CTL_REG | 0x00 
2 | REQUEST_INTEVAL | 0x04
3 | DATA_WIDTH | 0x08
4 | READ_VALID_COUNT | 0x0C
5 | WRITE_VALID_COUNT | 0x10
6 | WRITE_TRANSACTIONS | 0x14
7 | READ_TRANSACTIONS | 0x18 
8 | CLK_PERIOD | 0x1C


***


#### Control Register (CTL_REG) (offset 0x00)
32-bit control register perform control of component
Fields 
Name | Bits | Access | Default | Description 
-----|------|--------|---------|-----------
RESET_LOGIC | [0] | R/W | 0 | Reset internal component logic, include memory of device registers bank
ENABLE | [1] | R/W | 0 | Enable/Disable requests to device, statistics counters
ALLOW_IRQ | [2] | R/W | 0 | Allow interrupts from device
PERFORM_REQUEST | [3] | 0 | Perform read data from ADXL345 for single time
REQUEST_PERFORMED | [6] | 0 | Perform request for single read data from device completely ended. This bit must be readed, and writing 0 to this bit clear it
ON_WORK | [7] | R | 0 | Component in work process
I2C_ADDRESS | [14..8] | R/W | DEFAULT_DEVICE_ADDRESS | Address of I2C without bit for operation(W/R bit)
LINK_ON | 15 | R | 0 | Link with device (readed register with address 0 have value 0xE5)
VERSION_MINOR | [23:16] | R | various | Version minor 8 bit register 
VERSION_MAJOR | [31:24] | R | various | Version major 8 bit register

#### Request interval register (REQUEST_INTERVAL_REG) (offset 0x04)

32-bit register. Number of clock periods for interval between sending reading data transactions 
Name | Bits | Access | Default | Description 
-----|------|--------|---------|-----------
REQUEST_INTERVAL | [31:0] | R/W | DEFAULT_REQUEST_INTERVAL | Request interval for reading operations in clock periods

#### DATA WIDTH (offset = 0x08)
Statistics register
Number of bit for data with on AXI-Stream bus. 

Name | Bits | Access | Default | Description 
-----|------|--------|---------|-----------
DATA_WIDTH | [31:0] | R | N_BYTES*8 | Number of data bits in AXI-Stream bus

#### READ_VALID_COUNT (offset 0x0C)
Statistics register
Count of beats when readed data valid. Per second. 
Name | Bits | Access | Default | Description 
-----|------|--------|---------|-----------
READ_VALID_COUNT | [31:0] | R | 0| Number of beats per second when M_AXIS_ bus received valid data

#### WRITE_VALID_COUNT (offset 0x10) 
Statistics register
Number of beats per second when S_AXIS_ bus sended valid data
Name | Bits | Access | Default | Description 
-----|------|--------|---------|-----------
READ_VALID_COUNT | [31:0] | R | 0 | Number of beats per second when S_AXIS_ bus sended valid data

#### WRITE_TRANSACTIONS (offset 0x14) 
Statistics register
Total number of packets on S_AXIS bus
Name | Bits | Access | Default | Description 
-----|------|--------|---------|-----------
WRITE_TRANSACTIONS | [31:0] | R | 0 | Total number of packets on S_AXIS bus

#### READ_TRANSACTIONS (offset 0x18) 
Statistics register
Total number of packets on M_AXIS bus
Name | Bits | Access | Default | Description 
-----|------|--------|---------|-----------
READ_TRANSACTIONS | [31:0] | R | 0 | Total number of packets on M_AXIS bus

#### CLK_PERIOD (offset 0x1C)
Statistics register 
Frequency for CLK signal of component. For calculation speed parameters. In Hz
Name | Bits | Access | Default | Description 
-----|------|--------|---------|-----------
CLK_PERIOD | [31:0] | R | CLK_PERIOD | Clock frequency in Hz
