
Client Action|Data|Server Action
-------------|----|-------------
| POST credentials
||Basic-Auth header w/ Username, Password
||| creds exist, user exists, creds are valid, issue token
|| Response w/ token in body
| Send request
|| Token in "Authorization" header
||| Validate token; Perform op

