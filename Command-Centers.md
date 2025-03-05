## Command Centers Overview

The command center settings can be accessed by clicking the command center icon. In the dropdown list, the appropriate command center must be selected, and the corresponding parameters must be configured. After pressing the OK button, the server will attempt to connect to the selected command center.

## Z21

- ✅ **Locomotives** 
- ✅ **Locomotive Functions**
- ✅ **Turnouts**
- ✅ **Basic Accessory Decoders**
- ✅ **R-BUS Occupancy Detection**: Monitoring track occupancy via R-BUS sensors
```ts
rbus_address = group * 100 + (modul + 1) * 10 + channel + 1
```

## DCC-EX (TCP)
⚠️**Note:** Turnouts, sensors must be preconfigured in DCC-EX, either stored in the EEPROM or defined in myAutomations.h⚠️
- ✅ **Locomotives**: `<t cab speed dir>`
- ✅ **Locomotive Functions**: `<F cab funct state>`
- ✅ **Turnouts**: `<T id state>`
- ✅ **Basic Accessory Decoders**: `<a linear_addr activate>`
- ✅ **Sensors**: `<Q id>` `<q id>`
- ✅ **Output**: `<Z id state>`

