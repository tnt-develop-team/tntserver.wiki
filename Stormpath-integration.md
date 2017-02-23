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

example response:
response status code: 200 OK
```
{
"access_token": "eyJraWQiOiIyMTlWSlFFVFpKMUIzSVJQQjhIUjY3T0ZYIiwic3R0IjoiYWNjZXNzIiwiYWxnIjoiSFMyNTYifQ.eyJqdGkiOiIyczdueTlydlFqSkZDYjdJaG9TWWhnIiwiaWF0IjoxNDg3ODE3NTk5LCJpc3MiOiJodHRwczovL2FwaS5zdG9ybXBhdGguY29tL3YxL2FwcGxpY2F0aW9ucy8ydWNhRUVBWnlNNTdmWENvWTd2QjR1Iiwic3ViIjoiaHR0cHM6Ly9hcGkuc3Rvcm1wYXRoLmNvbS92MS9hY2NvdW50cy81V2lwZGxhZW52dVY0V1lidm5JNjZPIiwiZXhwIjoxNDg3ODIxMTk5LCJydGkiOiIyczdueTZYcVc5MEdabTFSVlliSTVjIn0.Ds2Rk-8QJRJ2JaRAEjSyQUaX_q8rfsYLG8tDVCQwxcI",
"refresh_token": "eyJraWQiOiIyMTlWSlFFVFpKMUIzSVJQQjhIUjY3T0ZYIiwic3R0IjoicmVmcmVzaCIsImFsZyI6IkhTMjU2In0.eyJqdGkiOiIyczdueTZYcVc5MEdabTFSVlliSTVjIiwiaWF0IjoxNDg3ODE3NTk5LCJpc3MiOiJodHRwczovL2FwaS5zdG9ybXBhdGguY29tL3YxL2FwcGxpY2F0aW9ucy8ydWNhRUVBWnlNNTdmWENvWTd2QjR1Iiwic3ViIjoiaHR0cHM6Ly9hcGkuc3Rvcm1wYXRoLmNvbS92MS9hY2NvdW50cy81V2lwZGxhZW52dVY0V1lidm5JNjZPIiwiZXhwIjoxNDkzMDAxNTk5fQ.f2i1_1sCzp6LVVMEaoNQ1Y-qDRkzVonTESGjvnjUbuQ",
"token_type": "Bearer",
"expires_in": 3600
}
```