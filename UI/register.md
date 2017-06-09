# User registration

#### When
* Registration may be invoked anytime when not logged in.

#### What
* Inputs
  * _authentication credentials:_
    * `log-in ID`: poorly named `email` in the authentication API.
    * `password` (entered twice)
  * `name` of user; e.g., `John Smith`.
  * `organization`: optional
  * `email`: optional, enhancement to v1.
* Responses:
  * Registered successfully. Since the new user was not logged in, user will be automatically logged in.
  * Passwords not identical.

#### Required data interchange
* To server:
  * Inputs. _Note:_ Client is expected to verify both password entries are equal before calling server.
  * `user_id` if logged in
* From server:
  * Success/failure
  * `user_id`

#### References
1. [Authentication API: sign-up](../API/authn-signup.md)
2. [Owner API: new](../API/owner-new.md)
