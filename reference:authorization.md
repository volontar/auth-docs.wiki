### GET `/oauth/authorize`

Upon authorization the user-agent should be redirected to this endpoint with the required query parameters.  
After successful authentication and authorization the user-agent will be redirected back to the provided `redirect_uri`.

#### Query parameters
| Name | Required | Value |
| --- | --- | --- |
| client_id | Yes | The id of your registered client |
| scope | Yes | The scopes to request as a string, separated by whitespace |
| response_type | Yes | `code` |
| redirect_uri | Yes | A registered URI for callback |
| state | Yes | An opaque value to be included in the response for verification |

***

_Additional content will be added to this page shortly_