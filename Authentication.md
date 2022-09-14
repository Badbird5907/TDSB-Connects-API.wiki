# Some Info:
Note: Most of this (authentication) info from [tylertian123/pytdsbconnects/](https://github.com/tylertian123/pytdsbconnects/)

Send requests with the `Content-Type: x-www-form-urlencoded` header unless noted.

# Logging in
Path: `/token` POST

Body: 
|     key    	| value                  	|
|:----------:	|------------------------	|
| username   	| <9 digit student id #> 	|
| password   	| <password\>             	|
| grant_type 	| password               	|
