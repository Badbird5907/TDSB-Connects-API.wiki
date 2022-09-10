## Announcements
Path: `/api/Announcement/D2L/GetNews/<school id, if there is a zero in front, remove it>/filter/Published/skip/<start>/take/<end>`
<details>
<summary>Notes</summary>
This one's interesting...
Looks like how they do pagination.
Path looks like this: 

![Screenshot of path](https://cdn.carbonhost.cloud/6201479d7b237373ab269385/screenshots/Charles_5TCE8zzxaZ.png)

`/skip/0/take/10` returns a json array of the news that is displayed in the announcements tab on the app, `/skip/10/take/10` returns an empty json array. I assume this is selecting announcements 0-10 and 10-10?
</description>