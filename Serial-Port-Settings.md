If you choose serial port communication, make sure you have installed the appropriate driver and check the port name in the Device Manager. You should see something similar in the Device Manager to what is shown in the image. The port name should start with "COM"!

You can also check the serial ports with the following command:
```js
DCCExpress> node bin\serialportList.js
```

⚠️Don't forget, if you plug the serial port cable into a different USB port, the port name will change!⚠️

![Picture](https://raw.githubusercontent.com/jungervin/DCCExpress/refs/heads/main/web/DCCExpreesImages/windDeviceManager.png)

![Picture](https://github.com/jungervin/DCCExpress/blob/main/web/DCCExpreesImages/serialPortSettings.png)


