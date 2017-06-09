# UI: log-out

#### When
A user may log-out whenever the user is logged-in.

#### What
* Inputs:
  * `user_id`
  * authN token
* Responses:
  * Success
  * Failure

#### Required data interchange
* To server:
  * `user_id`
  * authN token
* From server:
  * success/failure

#### References
[Authentication API: sign-out](../API/authn-logoff.md)
