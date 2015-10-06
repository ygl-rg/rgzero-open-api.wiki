Data Type References
===============

###Group
> {
> "id": string,
> "name": string
> }

###Tracker
> {

> "id": string, usually length is between 8 and 32,

> "name": string, might be empty,

> "name1": string, tracker alias,

> "timezone": string, default value is UTC

> }

### User
> {
> "id": user id/account,
> "groupids": [a list of groupid]
> }

###GroupInfo

> {

> "ids": [a list of groupids],

> "groups": [a list of group objects],

> "group_trackers": {key-> groupid value -> a list of tracker objects binding to this group}

> "features": [a list of features, it is empty]

> }



