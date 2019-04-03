## Users
### Fetching users

`GET /admin/realms/{realm}/groups/{id}/members`

#### Parameters
| Name | Description | Required/Optional | Type |
| --- | --- | --- | --- |
| realm | Name of realm you want to query in.| Required | path |
| id | Id of the group you want to query in.| Required | path |
| first | Paging offset. Query parameter | Optional | query |
| max | Max number of results. Defaults to 100 | Optional | query |
## User sessions
### Fetching user sessions

`GET /admin/realms/{realm}/clients/{id}/user-sessions`

#### Parameters
| Name | Description | Required/Optional | Type |
| --- | --- | --- | --- |
| realm | Name of realm you want to query in.| Required | path |
| id | Id of the client you want to query in.| Required | path |
| first | Paging offset | Optional | query |
| max | Max number of results. Defaults to 100 | Optional | query |

## Clients
### Fetching clients

`GET /admin/realms/{realm}/clients`

#### Parameters
| Name | Description | Required/Optional | Type |
| --- | --- | --- | --- |
| realm | Name of realm you want to query in.| Required | path |
| id | Id of the client you want to fetch| Optional | query |
 
## Auth
### Authenticating user
`GET auth/realms/{realm-name}/protocol/openid-connect/token`

#### Parameters
| Name | Description | Required/Optional | Type |
| --- | --- | --- | --- |
| realm | Name of realm you want to query in.| Required | path |
| response-type |  `code` for OAuth flow, `id_token` for implicit flow | Required | query |
| client_id | Id of the client | Required | query |
| scope | Space separated list of requested scopes. Must include `openid` | Required | query |
| redirect_uri | uri to which the response will be sent. Must be registered for the client | Required | query |
| state | Opaque value used to maintain state between request and callback | Optional | query | 




### Authorizing a user
`POST auth/realms/{realm-name}/protocol/openid-connect/token`

#### Parameters
| Name | Description | Required/Optional | Type |
| --- | --- | --- | --- |
| realm | Name of realm you want to query in.| Required | path |
| Authorization | Type and authorization code, `authorization_code` | Required | header |
| Content-Type | `application/x-www-form-urlencoded` | Required | header |
| grant-type | Type of grant | Required | body |
| code | Code retrived from auth endpoints | Required | body | 
| redirect-uri | Value of redirect_uri from original authentication request | Required | body |


## Getting user claims 
`GET auth/realms/{realm-name}/protocol/openid-connect/userinfo`

#### Parameters
| Name | Description | Required/Optional | Type |
| --- | --- | --- | --- |
| realm | Name of realm you want to query in.| Required | path |
| Authorization | Authorization header must send as a Bearer Token | Required | header |

### Validating token
`POST auth//realms/{realm-name}/protocol/openid-connect/token/introspect`

#### Parameters
| Name | Description | Required/Optional | Type |
| --- | --- | --- | --- |
| realm | Name of realm you want to query in.| Required | path |
| Authorization | Authorization header. | Required | header |
| Content-Type | `application/x-www-form-urlencoded` | Required | header |
| token | token to be introspected | Required | body |
| token_type | Specify type of token. May be ignored by server | Optional | body |
