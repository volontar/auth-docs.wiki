## GET `/api/v1/users`

Get a list of all users

#### Query parameters
| Name | Required | Value |
| --- | --- | --- |
| limit | No | A number limiting the number of returned results. Must be less than 200. Defaults to 25. |
| offset | No | A number offsetting the returned results. Defaults to 0. |

## GET `/api/v1/users/:id`

Get a specific user