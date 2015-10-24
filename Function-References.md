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

#### &nbsp; FindEvents

> format: {"method": "FindEvents", "params": [sessionid, trackerids], "id": 1}

> return: {"events": a list of TrackerEvent}

> &nbsp;

> difference between FindLastEvents & FindEvents:

> FindEvents contains more info such as features info and some realtime statistical data like today

> mileage, today engine running and etc.

> FindEvents can correctly handle offline trackers. Due to unstable mobile network, trackers might be

> offline from time to time, For any offline tracker, FindEvents will return a null value. So once

> received a null, it indicates this tracker has been offline. 

> FindLastEvents always return the last available tracker event. 



 