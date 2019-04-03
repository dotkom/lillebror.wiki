## Users
### Fetching users

`GET /admin/realms/{realm}/groups/{id}/members`

#### Parameters
| Name | Description | Required/Optional | Type |
| --- | --- | --- | --- |
| realm | Name of realm you want to query in.| Required | path |
| id | Id of the you want to query in.| Required | path |
| first | Paging offset. Query parameter | Optional | query |
| max | Max number of results. Defaults to 100 | Optional | query |
## User sessions
### Fetching user sessions

`GET /admin/realms/{realm}/clients/{id}/user-sessions`

#### Parameters
| Name | Description | Required/Optional | Type |
| --- | --- | --- | --- |
| realm | Name of realm you want to query in.| Required | path |
| id | Id of the you want to query in.| Required | path |
| first | Paging offset | Optional | query |
| max | Max number of results. Defaults to 100 | Optional | query |

## Clients
### Fetching clients

`GET /admin/realms/{realm}/clients`

#### Parameters
| Name | Description | Required/Optional | Type |
| --- | --- | --- | --- |
| realm | Name of realm you want to query in.| Required | path |
| id | Id of the you want to query in.| Optional | query |
 
## Auth
### Getting a temporary auth code
`auth/realms/{realm-name}/protocol/openid-connect/token`

#### Parameters
| Name | Description | Required/Optional | Type |
| --- | --- | --- | --- |
| realm | Name of realm you want to query in.| Required | path |

### Getting an auth token
`auth/realms/{realm-name}/protocol/openid-connect/auth`

#### Parameters
| Name | Description | Required/Optional | Type |
| --- | --- | --- | --- |
| realm | Name of realm you want to query in.| Required | path |
| Authorization | Type and authorization code | Required | header |
| Content-Type | must be application/x-www-form-urlencoded | Required | header |
| grant-type | Type of grant | Required | body |
| code | Code retrived from auth endpoints | Required | body | 
| redirect-uri | Value of redirect_uri from original authentication request | Required | body |


## Getting user claims 
`POST auth/realms/{realm-name}/protocol/openid-connect/userinfo`

#### Parameters
| Name | Description | Required/Optional | Type |
| --- | --- | --- | --- |
| realm | Name of realm you want to query in.| Required | path |

