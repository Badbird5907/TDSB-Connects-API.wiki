## Announcements

**9/8/2024:** This endpoint seems to be removed.

Path: `/api/Announcement/D2L/GetNews/<school id>/filter/Published/skip/<start>/take/<end>`

For school id, if there's a zero in front of it, remove it.

<details>
<summary>Notes</summary>
This one's interesting...
Looks like how they do pagination.
Path looks like this: 

![Screenshot of path](https://user-images.githubusercontent.com/50347938/189463893-7ef51467-446a-4ab5-96e4-52657044d236.png)

`/skip/0/take/10` returns a json array of the news that is displayed in the announcements tab on the app, `/skip/10/take/10` returns an empty json array. I assume this is selecting announcements 0-10 and 10-10?
</description>