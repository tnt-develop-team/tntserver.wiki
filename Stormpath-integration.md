Token based configuration

Stormpath settings:

* login to [Stormpath](https://api.stormpath.com/login), our tenant is narrow-boar
* find out DNS Label
* Applications->Tnt->Policies->Client API, there is an DNS Label shows there. our DNS Labeled host is tnt.apps.stormpath.io

Authentication to get the tokens:
POST to https://tnt.apps.stormpath.io/oauth/token
```
POST /oauth/token HTTP/1.1
Accept: application/json
Content-Type: application/x-www-form-urlencoded
Host: tnt.apps.stormpath.io

grant_type=password&username=<username>&password=<password>
```
here <username>, <password> is URL encoded username and password