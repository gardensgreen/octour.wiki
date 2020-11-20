Routes

# User API
|Verb  |Path                        |Description                |
|------|----------------------------|---------------------------|
|GET   |/api/users/:userid          |Gets user profile object (includes songs)  |

# Song API
|Verb  |Path                        |Description                |
|------|----------------------------|---------------------------|
|GET   |/api/songs/:songId          |Gets song object          |
|POST  |/api/songs/:songId          |Creates new song object   |
|PUT   |/api/songs/:songId          |Updates song title or artwork|
|DELETE|/api/songs/:songId          |Deletes a song|

# Search API
|Verb  |Path                        |Description                |
|------|----------------------------|---------------------------|
|POST  |/api/search                 |Body is search term. Response is a list of songs or users|