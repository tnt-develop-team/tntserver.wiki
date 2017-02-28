# Brief introduction about token based authentication and authorization

Quote form Stormpath:

> Since HTTP is considered a stateless protocol, if your application authenticates a user for one HTTP request, a problem arises when the next request is sent and your application doesn’t know who the user is. This is why many applications today pass some information to tie the request to a user. Traditionally, this requires Server-based authentication, where state is stored on the server and only a session identifier is stored on the client.

> Token-based authentication is an alternate, stateless strategy. With token-based authentication, you secure an application based on a security token that is generated for the user on authentication and then stored on the client-side. Token-based Authentication is all about removing the need to store information on the server while giving extra security to keep the token secure on the client. This helps you as a developer build stateless and scalable applications.

> Stormpath’s approach to token-based authentication has two elements: JSON Web Tokens (JWTs) for authentication, and OAuth 2.0 for authorization.

# JWT (Json Web Token)

> A JSON Web Token (JWT) is a JSON object that is defined in RFC 7519 as a safe way to represent a set of information between two parties. The token is composed of a header, a payload, and a signature. 

see [here](https://jwt.io/) for how JWT token is constructed.

## How an application uses JWT to verify the authenticity of a user.

![Application use JWT](pictures/application_jwt.png)


# Using token based authentication and authorization with stormpath

## Stormpath settings:

* login to [Stormpath](https://api.stormpath.com/login), our tenant is narrow-boar
* find out DNS Label
* Applications->Tnt->Policies->Client API, there is an DNS Label shows there. our DNS Labeled host is tnt.apps.stormpath.io

![stormpath client api policy](pictures/stormpath_client_api_policy.png)

## Authenticate using username/password to get the tokens:

POST to https://tnt.apps.stormpath.io/oauth/token

```
POST /oauth/token HTTP/1.1
Accept: application/json
Content-Type: application/x-www-form-urlencoded
Host: tnt.apps.stormpath.io

grant_type=password&username={username}&password={password}
```
here {username}, {password} is URL encoded username and password

example response:
response status code: 200 OK
```JSON
{
"access_token": "eyJraWQiOiIyMTlWSlFFVFpKMUIzSVJQQjhIUjY3T0ZYIiwic3R0IjoiYWNjZXNzIiwiYWxnIjoiSFMyNTYifQ.eyJqdGkiOiIyczdueTlydlFqSkZDYjdJaG9TWWhnIiwiaWF0IjoxNDg3ODE3NTk5LCJpc3MiOiJodHRwczovL2FwaS5zdG9ybXBhdGguY29tL3YxL2FwcGxpY2F0aW9ucy8ydWNhRUVBWnlNNTdmWENvWTd2QjR1Iiwic3ViIjoiaHR0cHM6Ly9hcGkuc3Rvcm1wYXRoLmNvbS92MS9hY2NvdW50cy81V2lwZGxhZW52dVY0V1lidm5JNjZPIiwiZXhwIjoxNDg3ODIxMTk5LCJydGkiOiIyczdueTZYcVc5MEdabTFSVlliSTVjIn0.Ds2Rk-8QJRJ2JaRAEjSyQUaX_q8rfsYLG8tDVCQwxcI",
"refresh_token": "eyJraWQiOiIyMTlWSlFFVFpKMUIzSVJQQjhIUjY3T0ZYIiwic3R0IjoicmVmcmVzaCIsImFsZyI6IkhTMjU2In0.eyJqdGkiOiIyczdueTZYcVc5MEdabTFSVlliSTVjIiwiaWF0IjoxNDg3ODE3NTk5LCJpc3MiOiJodHRwczovL2FwaS5zdG9ybXBhdGguY29tL3YxL2FwcGxpY2F0aW9ucy8ydWNhRUVBWnlNNTdmWENvWTd2QjR1Iiwic3ViIjoiaHR0cHM6Ly9hcGkuc3Rvcm1wYXRoLmNvbS92MS9hY2NvdW50cy81V2lwZGxhZW52dVY0V1lidm5JNjZPIiwiZXhwIjoxNDkzMDAxNTk5fQ.f2i1_1sCzp6LVVMEaoNQ1Y-qDRkzVonTESGjvnjUbuQ",
"token_type": "Bearer",
"expires_in": 3600
}
```
**Curl command**
```
curl -H "application/x-www-form-urlencoded" \
  -H "accept: application/json" \
  -X POST \
  -d "grant_type=password&username={username}&password={password}" \
  https://tnt.apps.stormpath.io/oauth/token
```
## Use token to access authorized resource

GET https://tnt.apps.stormpath.io/me

```
GET /me HTTP/1.1
Content-Type: application/json; charset=utf-8
Authorization: Bearer {access_token}
Host: tnt.apps.stormpath.io
```

Example response:
```json
{
  "account": {
    "href": "https://api.stormpath.com/v1/accounts/5WipdlaenvuV4WYbvnI66O",
    "createdAt": "2017-01-17T16:55:11.472Z",
    "modifiedAt": "2017-02-23T15:23:37.916Z",
    "username": "batman",
    "email": "htxx2009@gmail.com",
    "givenName": "Batman",
    "middleName": "",
    "surname": "The",
    "status": "ENABLED",
    "fullName": "Batman The",
    "emailVerificationStatus": "UNVERIFIED",
    "passwordModifiedAt": "2017-02-23T15:22:36.000Z"
  }
}
```
**Curl command**
```
curl -H "content-type: application/json" \
  -H "accept: application/json" \
  -H "Authorization: Bearer {access_token}" \
  https://tnt.apps.stormpath.io/me
```

# Stormpath client api

Only a subset of api list here. For full details check [Stormpath Client API Guide](https://docs.stormpath.com/client-api/product-guide/latest/index.html)

## User registration
### Get Registration View Model

* **GET** https://tnt.apps.stormpath.io/register
* **Header:** `Accept: application/json`
* **Curl command**
```
curl -H "accept: application/json" \
  https://tnt.apps.stormpath.io/register
```

### Create New Account

* **POST** https://tnt.apps.stormpath.io/register
* **Header:** `Content-Type: application/json`
* **Body:**
```json
{
  "email": "htxx2009@gmail.com",
  "password": "Mn12345678#",
  "givenName": "San",
  "surname": "Zhang"
}
```
* **Curl command**
```
curl -H "content-Type: application/json" \
  -X POST \
  -d "{\"email\": \"htxx2009@gmail.com\", \"password\": \"Mn12345678#\", \"givenName\": \"San\", \"surname\": \"Zhang\"}" \
  https://tnt.apps.stormpath.io/register
```
## Authentication
### Get Login View Model

* **GET** https://tnt.apps.stormpath.io/login
* **Header:** `Accept: application/json`
* **Curl command**
```
curl -H "accept: application/json" \
  https://tnt.apps.stormpath.io/login
```
### OAuth 2.0 Login 

* **POST** https://tnt.apps.stormpath.io/oauth/token
* **Header:** 
```
Accept: application/json
Content-Type: application/x-www-form-urlencoded
```
* **Body:**
`grant_type=password&username={username}&password={password}`

* **Curl command**
```
curl -H "application/x-www-form-urlencoded" \
  -H "accept: application/json" \
  -X POST \
  -d "grant_type=password&username={username}&password={password}" \
  https://tnt.apps.stormpath.io/oauth/token
```

## User Context

* **GET** https://tnt.apps.stormpath.io/me
* **Header:**
```
Content-Type: application/json; charset=utf-8
Accept: application/json
Authorization: Bearer {access_token}
```
* **Curl command**
```
curl -H "content-type: application/json; charset=utf-8" \
  -H "accept: application/json" \
  -H "authorization: bearer {access_token}" \
  https://tnt.apps.stormpath.io/me
```
## Logging Out
### OAuth 2.0 Logout

* **POST** https://tnt.apps.stormpath.io/oauth/revoke
* **Header:** 
```
Accept: application/json
Content-Type: application/x-www-form-urlencoded; charset=utf-8
```
* **Body:**
```
token={refresh_token}&token_type_hint=refresh_token
```
or
```
token={access_token}&token_type_hint=access_token
```
* **Curl command**
```
curl -H "content-type: application/x-www-form-urlencoded; charset=utf-8" \
  -H "accept: application/json" \
  -X POST \
  -d "token={refresh_token}&token_type_hint=access_token" \
  https://tnt.apps.stormpath.io/oauth/revoke
```

## Email Verification
This function requires:

1. Email verification workflow is enabled:
![enable email workflow](pictures/stormpath_email_workflow.png)

1. User status is `unverified`
![user status unverified](pictures/stormpath_user_status.png)

* **POST** https://tnt.apps.stormpath.io/verify
* **Header:** 
```
Accept: application/json
Content-Type: text/plain; charset=utf-8
```
* **Body:**
```
{
  "login": "htxx2009@gmail.com"
}
```
* **Curl command**
```
curl -H "content-type: application/json" \
  -H "accept: application/json" \
  -X POST \
  -d "{\"login\": \"htxx2009@gmail.com\"}" \
  https://tnt.apps.stormpath.io/verify
```
