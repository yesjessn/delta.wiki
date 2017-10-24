## FIND DEVICE
```
D:\jessica\AppData\Local\Android\sdk\platform-tools\adb.exe devices
```

## INSTALL
```
D:\jessica\AppData\Local\Android\sdk\platform-tools\adb.exe -s _device_ install D:\jessica\Documents\GitHub\delta\delta\app\app-release.apk
```

## UNINSTALL
```
D:\jessica\AppData\Local\Android\sdk\platform-tools\adb.exe -s _device_ uninstall phoenix.delta
D:\jessica\AppData\Local\Android\sdk\platform-tools\adb.exe -s _device_ shell pm clear phoenix.delta
```