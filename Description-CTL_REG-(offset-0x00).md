# Main

Control register enable/disable requests, interrupts, change I2C address of device, reset device, perform calibration, acknowledge for interrupts
Offset address is 0x00.

# Fields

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





