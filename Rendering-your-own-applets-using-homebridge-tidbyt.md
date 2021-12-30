## Current Features

* Control brightness of Tidbyt using a Lightbulb control
* Schedule and render Starlark-based applets using pixlet
* Dynamic `config` values using JS modules

## Possible Features

* Custom app triggered by virtual switch devices in Homekit?
* Previews using Cameras?

## Prerequisites 

* [Node.js 12+](https://www.nodejs.org)
* [Homebridge 1.3.0+](https://www.homebridge.io)
* [Pixlet](https://www.github.com/tidbyt/pixlet) installed in your `$PATH`

## Setup

#### Via [Homebridge Config UI X](https://www.npmjs.com/package/homebridge-config-ui-x):

![](https://penr.ee/FWbZIY/Screen-Shot-2021-12-23-23-00-29.png)

#### Via JSON:

```json
{
    ...
    "platforms": [
        {
            "authToken": "...",
            "discoverFrequency": 60000,
            "managedDevices": [
                {
                    "id": "mainly-awesome-viking-rabbit-2e1"
                }
            ],
            "customApps": [
                {
                    "id": "TwitterFollowers",
                    "enabled": true,
                    "updateOnStartup": true,
                    "script": "/home/pi/tidbyt/twitter.star",
                    "schedule": "*/30 * * * *",
                    "config": [
                        {
                            "key": "screen_name",
                            "value": "npenree"
                        }
                    ]
                }
            ],
            "platform": "Tidbyt"
        }
    ]
}
```

## Demos

### Brightness Control

![](https://penr.ee/pfK1AK/IMG_3879.PNG)
![](https://penr.ee/td1O6Q/IMG_3880.PNG)
![](https://penr.ee/Dbu9FD/IMG_3881.PNG)


### Custom Apps

The Custom Apps feature allows you to render a pixlet and push it to your device on a schedule using cron-like expressions. Use this feature to install all the cool stuff the [Tidbyt Community](https://discuss.tidbyt.com) comes up with!

#### Twitter Followers

Using [tidbyt-twitter](https://github.com/drudge/tidbyt-twitter) and the configuration above, I have a nice custom applet that updates every 30 minutes with my current Twitter follower count:

![](https://penr.ee/7LiXoE/IMG_3878.jpg)



