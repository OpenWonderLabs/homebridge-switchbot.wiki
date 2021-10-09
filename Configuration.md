### Manual Install

```
npm install -g --unsafe-perm @switchbot/homebridge-switchbot
```
### Sample Configuration
```
{
    "name": "SwitchBot",
    "credentials": {
        "openToken": "7b485f740bf85f2ca3453fadb0491c0b6329b553a3c9326e580df533b5ca8a3e8cda0585f1c7e96b6fe623c60e0ba21f",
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