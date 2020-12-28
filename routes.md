Routes

# User API
|Verb  |Path                        |Description                |
|------|----------------------------|---------------------------|
|GET   |/api/users/:userid          |Gets user profile object   |

# route API
|Verb  |Path                        |Description                |
|------|----------------------------|---------------------------|
|GET   |/api/routes/:routeId          |Gets route object          |
|POST  |/api/routes/:routeId          |Creates new route object   |
|PUT   |/api/routes/:routeId          |Updates a routes|
|DELETE|/api/routes/:routeId          |Deletes a route|

# Search API
|Verb  |Path                        |Description                |
|------|----------------------------|---------------------------|
|POST  |/api/search                 |Body is search term. Response is a list of routes |