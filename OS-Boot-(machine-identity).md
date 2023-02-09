


## Supported machine identities

`plutil -p /System/Library/CoreServices/PlatformSupport.plist`

BoardID may be obtained via:

`ioreg -l | grep -i board-id`

## Boot args

`plutil -p /Library/Preferences/SystemConfiguration/com.apple.Boot.plist`

Example:

```
<dict>
    <key>Kernel Flags</key>
    <string>-v</string>
    <string>-f</string>
</dict>
```