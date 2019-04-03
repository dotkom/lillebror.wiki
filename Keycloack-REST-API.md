## Users
### Fetching users

`GET /admin/realms/{realm}/groups/{id}/members?`

#### Parameters
| Name | Description | Required/Optional |
| --- | --- | --- |
| realm | Name of realm you want to query in.| Required |
| id | Id of the you want to query in.| Required |
| first | Paging offset | Optional |
| max | Max number of results. Defaults to 100 | Optional |
## User sessions
### Fetching user sessions

`GET /admin/realms/{realm}/clients/{id}/user-sessions`

#### Parameters
| Name | Description | Required/Optional |
| --- | --- | --- |
| realm | Name of realm you want to query in.| Required |
| id | Id of the you want to query in.| Required |
| first | Paging offset | Optional |
| max | Max number of results. Defaults to 100 | Optional |
