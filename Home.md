Welcome to the TDSB-API-Mappings wiki!
This project is still under construction so feel free to contribute!

| Path |
|---|
| [Account](https://github.com/Badbird5907/TDSB-API-Mappings/wiki/Account-Path) |
| [Announcements](https://github.com/Badbird5907/TDSB-API-Mappings/wiki/Announcements) |
| [Calender & Events](https://github.com/Badbird5907/TDSB-API-Mappings/wiki/Calender-&-Events) |
| [Help & Feedback](https://github.com/Badbird5907/TDSB-API-Mappings/wiki/Help-&-Feedback) |
| [My Day](https://github.com/Badbird5907/TDSB-API-Mappings/wiki/My-Day) |
| [Timetable](https://github.com/Badbird5907/TDSB-API-Mappings/wiki/Time-Table) |

App Download:
[Google Play](https://play.google.com/store/apps/details?id=ca.on.tdsb.mobile&hl=en_CA&gl=US)
[Apple](https://apps.apple.com/ca/app/tdsb-connects/id1490314883)

# API Info
API base url: `https://zappsmaprd.tdsb.on.ca`

All requests should have a `X-Client-App-Info` header, or the server will respond with the following:
<details>
<summary>Response</summary>

```json
{
    "error": "invalid_grant",   
    "errorDescription": "You are using an older version of the TDSB Connects app. Please download the latest version from the play store.",
    "httpStatusCode": "911"
}
```

</details>
Example header:

X-Client-App-Info: `Android||2022Sep09194044P|False|1.0.6|False|197|False)`

or

X-Client-App-Info: `TDSBConnectsAPI||||0.0.0||2147483647|`


Authenticated requests use Bearer Authentication.

Example header:
`Authentication: Bearer <token>`

Please see [Authentication](https://github.com/Badbird5907/TDSB-Connects-API/wiki/Authentication#logging-in) for info on obtaining an authentication token.

School IDs are a four digit number, for example 0110

Dates (in paths) are represented like this: DDMMYYYY, so for example 12092022, for 12/09/2022 or 12th of September, 2022

Date & Time is represented in the [iso 8601 datetime format](https://en.wikipedia.org/wiki/ISO_8601) (`year-month-dayThour:minute:second-offset:00`)