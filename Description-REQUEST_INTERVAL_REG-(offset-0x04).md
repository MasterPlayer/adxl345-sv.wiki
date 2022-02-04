# Main 

This register limits internal clock period counter for perform requests to device ADXL345 with fixed intervals. User can set new request interval of data for any value. 

# Equation

Convertation to seconds must be follow for next equation : 

_RequestIntervalSec = REQUEST_INTERVAL_REG/CLK_PERIOD_REG_
