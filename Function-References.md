API References
===================

### Tenant API

##### &nbsp; url: http://server-url/openapi/tenant for http, "id" is always 1

#### &nbsp; Login

> format: {"method": "Login", "params":[userid, password], "id": 1}

> return: {"u": user object, "sid": session id}

> if user id  or password is incorrect, following error msgs might be returned

> {"error": {"declaredType": "NoUser"}} or {"error": {"declaredType": "PwdErr"}}

#### &nbsp; GetGroupInfo

> format: {"method": "GetGroupInfo", "params":[sessionid], "id": 1}

> return: GroupInfo object check data types

#### &nbsp; FindLastEvents

> format: {"method": "FindLastEvents", "params": [sessionid, trackerids], "id": 1}

> return: {"events": a list of TrackerEvent}




 