# UI: log-in

#### When
A user may log-in whenever the user is not already logged-in.

#### What
* Inputs:
  * log-in ID
  * password
* Responses:
  * Success contains:
    * `user_id`
    * authN token
  * Failure

#### Required data interchange
* To server:
  * log-in ID
  * password
* From server:
  * success/failure
  * for successful log-in:
    * `user_id`
    * authN token

#### References
[Authentication API: sign-in](../API/authn-login.md)
