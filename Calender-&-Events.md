## Calendar
Path: `/api/GoogleCalendar/GetEvents/<school>?timeMin=month/day/year hour:min:sec&timeMax=month/day/year hour:min:sec`

Method: GET

Note: URLEncode this for it to work, example: `/api/GoogleCalendar/GetEvents/<school>?timeMin=09%2F01%2F2022%2000%3A00%3A00&timeMax=09%2F30%2F2022%2023%3A59%3A59`

Details: Each event contains the creator email, event start/end, google calander link etc...

## Add Calendar Event
Path: `/api/GoogleCalendar/AddEvent`

Method: POST

<details>
<summary>Contents</summary>

```json
{
	"CalendarType": "Individual",
	"Event": {
		"anyoneCanAddSelf": null,
		"attachments": null,
		"attendees": null,
		"attendeesOmitted": null,
		"colorId": null,
		"conferenceData": null,
		"created": null,
		"creator": null,
		"description": "<description>",
		"end": {
			"date": null,
			"dateTime": "year-month-dayThour:minute:second.millis-UTCoffset:00",
			"timeZone": null,
			"ETag": null
		},
		"endTimeUnspecified": null,
		"etag": null,
		"extendedProperties": {
			"private": {},
			"shared": null
		},
		"gadget": null,
		"guestsCanInviteOthers": null,
		"guestsCanModify": null,
		"guestsCanSeeOtherGuests": null,
		"hangoutLink": null,
		"htmlLink": null,
		"iCalUID": null,
		"id": null,
		"kind": null,
		"location": null,
		"locked": null,
		"organizer": {
			"displayName": "<Name of user, last name first, example: Musk, Elon>",
			"email": null,
			"id": null,
			"self": null
		},
		"originalStartTime": null,
		"privateCopy": null,
		"recurrence": null,
		"recurringEventId": null,
		"reminders": {
			"overrides": [],
			"useDefault": false
		},
		"sequence": null,
		"source": null,
		"start": {
			"date": null,
			"dateTime": "year-month-dayThour:min:sec.millis-utcoffset:00",
			"timeZone": null,
			"ETag": null
		},
		"status": null,
		"summary": "<title>",
		"transparency": null,
		"updated": null,
		"visibility": null
	},
	"SchoolCode": "<school>"
}
```

</details>
Description: Adds an event to your google calander, returns with the event's metadata. Same thing you'll find in GetEvents, above.

## Update Event
Path: `/api/GoogleCalendar/UpdateEvent`

Method: PUT

Description: Contents should be the same as above

## Delete Event
Path: `/api/GoogleCalendar/DeleteEvent/<school>/Individual/<id>`

Description: Delete an event, id can be found in the `id` field for the GetEvents path.

Note: Returns a string, instead of json response: `"Successfully deleted Google calendar event."`
