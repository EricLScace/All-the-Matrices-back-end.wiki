# UI: log-in

#### When
A user may log-in whenever the user is not already logged-in.

#### What
* Inputs:
  * log-in email
  * password
* Responses:
  * Success contains:
    * `user_id` and remainder of user record
    * authN token
  * Failure

#### Required data interchange
* To server:
  * log-in email
  * password
* From server:
  * success/failure
  * for successful log-in:
    * `user_id` and remainder of newly-created user record
    * authN token

#### References
[Authentication API: sign-in](authn-login)
