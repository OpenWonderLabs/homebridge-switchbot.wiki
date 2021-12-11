# Work In Progress

### Manual Install

```
npm install -g --unsafe-perm @switchbot/homebridge-switchbot
```

### Breakdown of each Config option:
`Name`: defaults `SwitchBot`, what will show up in the log to identify the plugin, and is not an option in the Plugin Config UI

`credentials`: object that holds `openToken`
* `openToken`: input your `openToken` you get from the SwitchBot App.

`options`: object that holds all optional settings
* `devices`: array that holds config for each different device setting that is set.
  * ##### Breakdown of each device config option:
    * `deviceId`: this can be found either on the Devices Tab of the Plugin Config UI for each Device, or in the SwitchBot app under each device info.
      * this is used for matching up the device config with the device found through the OpenAPI
      * if doing Bluetooth Low Enegery (BLE) only, then this will be used to scan for the device over BLE Connection
    * `configDeviceName`: this is only used and required when doing Bluetooth Low Enegery (BLE) connection only
      * this is the name of the device
    * `hide_device`: this is used to hide devices from the Home App (HomeKit)
      * this is the name of the device
    * `configDeviceType`: this is used only for Plugin Config UI
    * `ble`: this is used for BLE Connection
      * if doing Bluetooth Low Enegery (BLE) only, then this will be used and required to enable BLE Connection
    * `bot`: Object that holds Bot device config options
        * `mode`: either `press` or `switch` this sets the Mode to Send to OpenAPI/BLE that Bot is using
        * `deviceType`: either `outlet` or `switch` this always you to change how you want the device to be displayed in Home App (HomeKit)
    * `curtain`: Object that holds Curtain device config options
        * `disable_group`: a
        * `hide_lightsensor`: a
        * `set_minlux`: a
        * `set_maxlux`: a
        * `refreshRate`: a
        * `set_minStep`: a
        * `set_min`: a
        * `set_max`: a
    * `meter`: Object that holds Meter device config options
        * `hide_temperature`: a
        * `hide_humidity`: a
        * `unit`: a
    * `contact`: Object that holds Meter device config options
        * `hide_lightsensor`: a
        * `hide_motionsensor`: a
    * `colorbulb`: Object that holds Meter device config options
        * `set_minStep`: a
        * `adaptiveLightingShift`: a
    * `humidifier`: Object that holds Meter device config options
        * `hide_temperature`: a
        * `set_minStep`: a

* `irdevices`: array that holds config for each different device setting that is set.
  * ##### Breakdown of each device config option:
    * `deviceId`: this can be found either on the Devices Tab of the Plugin Config UI for each Device, or in the SwitchBot app under each device info.
      * this is used for matching up the device config with the device found through the OpenAPI
    * `hide_device`: this is used to hide devices from the Home App (HomeKit)
      * this is the name of the device
    * `configRemoteType`: this is used only for Plugin Config UI
    * `irair`: Object that holds Bot device config options
        * `mohide_automodee`: a
        * `rotation_speed`: a
        * `swing_mode`: a
        * `set_minStep`: a
        * `set_min`: a
        * `set_max`: a
    * `irtv`: Object that holds TV (IR) device config options
        * `disable_power`: a
    * `other`: Object that holds Others (IR) device config options
        * `deviceType`: a
        * `commandOn`: a
        * `commandOff`: a



### Sample Configuration
```
{
    "name": "SwitchBot",
    "credentials": {
        "openToken": "1a234b567cd89e0fg1234hijk5678l9m0123n456o7p8901p234qr567s8tu9v0w1xyz2345f6a7b89b0fc123d45e6fg78h",
        "notice": "Keep your token a secret!"
    },
    "options": {
        "devices": [
            {
                "deviceId": "AB123C4DE56F",
                "configDeviceName": "Bot",
                "hide_device": false,
                "configDeviceType": "Bot",
                "ble": true,
                "bot": {
                    "mode": "press",
                    "deviceType": "outlet"
                }
            },
            {
                "deviceId": "AB123C4DE56F",
                "configDeviceName": "C",
                "hide_device": true
            },
            {
                "deviceId": "AB123C4DE56F",
                "configDeviceName": "Curtain",
                "configDeviceType": "Curtain",
                "ble": true,
                "curtain": {
                    "disable_group": true,
                    "hide_lightsensor": false,
                    "set_minlux": 1,
                    "set_maxlux": 6001,
                    "refreshRate": 5,
                    "set_minStep": 20,
                    "set_min": 5,
                    "set_max": 95
                }
            },
            {
                "deviceId": "AB123C4DE56F",
                "configDeviceType": "Plug"
            },
            {
                "deviceId": "AB123C4DE56F",
                "configDeviceType": "Meter",
                "meter": {
                    "hide_temperature": true,
                    "hide_humidity": true
                }
            },
            {
                "deviceId": "AB123C4DE56F",
                "configDeviceType": "Motion Sensor"
            },
            {
                "deviceId": "AB123C4DE56F",
                "configDeviceType": "Contact Sensor",
                "contact": {
                    "hide_lightsensor": true,
                    "hide_motionsensor": true
                }
            },
            {
                "deviceId": "AB123C4DE56F",
                "configDeviceType": "Color Bulb",
                "colorbulb": {
                    "set_minStep": 20
                }
            },
            {
                "deviceId": "AB123C4DE56F",
                "configDeviceType": "Humidifier",
                "humidifier": {
                    "hide_temperature": true,
                    "set_minStep": 20
                }
            },
            {
                "deviceId": "AB123C4DE56F",
                "configDeviceType": "Smart Fan"
            }
        ],
        "irdevices": [
            {
                "deviceId": "AB123C4DE56F",
                "hide_device": true
            },
            {
                "deviceId": "AB123C4DE56F",
                "configRemoteType": "Air Conditioner",
                "irair": {
                    "hide_automode": true
                }
            },
            {
                "deviceId": "AB123C4DE56F",
                "configRemoteType": "TV",
                "irtv": {
                    "disable_power": true
                }
            },
            {
                "deviceId": "AB123C4DE56F",
                "configRemoteType": "DIY Fan",
                "irfan": {
                    "swing_mode": true,
                    "rotation_speed": true
                }
            },
            {
                "deviceId": "AB123C4DE56F",
                "configRemoteType": "Others",
                "other": {
                    "deviceType": "Fan",
                    "commandOn": "On"
                }
            }
        ],
        "refreshRate": 30,
        "pushRate": 2,
        "debug": "device"
    },
    "platform": "SwitchBot"
}
```

### Manual Install Before Version 1.0.0

```
npm install -g --unsafe-perm @switchbot/homebridge-switchbot
```
### Sample Configuration
```
{
    "name": "SwitchBot",
    "credentials": {
        "openToken": "1a234b567cd89e0fg1234hijk5678l9m0123n456o7p8901p234qr567s8tu9v0w1xyz2345f6a7b89b0fc123d45e6fg78h",
        "notice": "Keep your token a secret!"
    },
    "options": {
        "refreshRate": 120,
        "pushRate": 1,
        "ble": [
            "AB1C2D3E4F54",
            "AB1C2D3E4F55",
            "AB1C2D3E4F56",
            "AB1C2D3E4F57",
            "AB1C2D3E4F58",
            "AB1C2D3E4F59"
        ],
        "hide_device": [
            "AB1C2D3E4F53",
            "AB1C2D3E4F52",
            "AB1C2D3E4F51",
            "AB1C2D3E4F50"
        ],
        "bot": {
            "device_switch": [
                "AB1C2D3E4F56",
                "AB1C2D3E4F57"
            ],
            "device_press": [
                "AB1C2D3E4F58",
                "AB1C2D3E4F59"
            ],
            "switch": true
        },
        "meter": {
            "hide_temperature": true,
            "hide_humidity": true,
            "unit": 1
        },
        "humidifier": {
            "hide_temperature": true,
            "set_minStep": 20
        },
        "curtain": {
            "disable_group": true,
            "refreshRate": 5,
            "set_minStep": 20,
            "set_min": 2,
            "set_max": 98
        },
        "bulb": {
            "set_minStep": 10
        },
        "fan": {
            "swing_mode": [
                "AB1C2D3E4F55"
            ],
            "rotation_speed": [
                "AB1C2D3E4F54"
            ],
            "set_minStep": 1,
            "set_min": 0,
            "set_max": 100
        },
        "irair": {
            "hide_automode": true
        },
        "other": {
            "deviceType": "Fan",
            "commandOn": "On",
            "commandOff": "Off"
        }
    },
    "platform": "SwitchBot"
}
```