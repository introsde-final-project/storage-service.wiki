### Supported API Requests

All the response of these APIs are in `JSON` format.

`Request #1: GET /user`

Lists all the user in the database.

`Request #2: GET /user/{uId}`

Gives all the personal information plus health profile of user identified by {uid}.

`Request #3: POST /user`

Creates a new user and returns the newly created person.

`Request #4: PUT /user/{uId}`

Updates the personal information of the user identified by {uId}.

`Request #5: DELETE /user/{uId}`

Deletes the user identified by {uId}.

`Request #6: GET /user/{uId}/{measureType}`

Returns the list of values of {measureType} for user identified by {uId}.

`Request #7: GET /user/{uId}/{measureType}/{hmhId}`

Returns the value of {measureType} identified by {hmhId} for user identified by {uId}.

`Request #8: POST /user/{uId}/{measureType}`

Saves a new value for the {measureType} of user identified by {uId} and archive the old value in the history.

`Request #9: PUT /user/{uId}/{measureType}/{hmhId}`

Updates value for the {measureType} of user identified by {uId} and health measure history with id {hmhId} .

`Request #10: DELETE /user/{uId}/{measureType}/{hmhId}`

Deletes the health measure history with id {hmhId} of user with id {uId}.

`Request #11: GET /goal`

Lists all the goals in the database.

`Request #12: GET /goal/{goalId}`

Gives all the information of goal identified by {goalId}.

`Request #13: GET /goal/name/{goalName}`

Gives all the information of goal identified by {goalName}.

`Request #14: POST /goal`

Creates a new goal and returns the newly created goal.

`Request #15: PUT /goal/{goalId}`

Updates the goal identified by {goalId}.

`Request #16: DELETE /goal/{goalId}`

Deletes the goal identified by {goalId}.

`Request #17: GET /activity`

Lists all the activities in the database.

`Request #18: GET /activity/{activityId}`

Gives all the information of activity identified by {activityId}.

`Request #19: GET /activity/name/{activityName}`

Gives all the information of activity identified by {activityName}.

`Request #20: POST /activity`

Creates a new activity and returns the newly created activity.

`Request #21: PUT /activity/{activityId}`

Updates the activity identified by {activityId}.

`Request #22: DELETE /activity/{activityId}`

Deletes the activity identified by {activityId}.

`Request #23: GET /quote`

Gives daily quote.

`Request #24: GET /foodrecomm`

Gives food recommendation.
