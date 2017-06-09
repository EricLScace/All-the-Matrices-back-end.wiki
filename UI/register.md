# User registration

#### When
* Registration may be invoked anytime when not logged in.
* A logged-in user may register another new user while logged in.

#### What
* Inputs
  * _authentication credentials:_
    * `log-in ID`: poorly named `email` in the authentication API.
    * `password` (entered twice)
  * `name` of user; e.g., `John Smith`.
  * `organization`: optional
  * `email`: optional, enhancement to v1.
* Responses:
  * Registered successfully. _Note:_ If user was not logged in, user will be automatically logged in. If user is logged in, the registration of another user will be acknowledged but the logged-in user does not change.
  * Passwords not identical.

#### Required data interchange
* To server:
  * Inputs. _Note:_ Client is expected to verify both password entries are equal before calling server.
  * `user_id` if logged in
* From server:
  * Success/failure
  * `user_id` if user was logged-in as a result of registration

#### References
1. [Authentication API: sign-up](../API/authn-signup.md)
2. [Owner API: new](../API/owner-new.md)
