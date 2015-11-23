Routes
------

### API Url Structure
URL	Method	Parameters	Description

URL                             | Method        |  Parameters       | Description                   |Purpose
-------------                   | ------------- | -------------     | -------------                 | -------------
/Authorized | POST | client_id, hash(client_id,client_secret) | receive access_token to use | Release
/register | POST | access_token, URL, MAC, frendlyName | register to app | Release
/sensortag/random | GET | | Retrived one random set of data | Test
/sensortag/random/{number} | GET | Retriver x data | | Test
