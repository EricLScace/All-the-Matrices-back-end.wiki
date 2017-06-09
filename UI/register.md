# User registration

#### When
* Registration may be invoked anytime when not logged in.

#### What
Successful user registration requires the client to successfully complete 3 API events:
1. Authentication: `POST sign-up`
1. Authentication: `POST sign-in`
1. Owner: `POST owners`

The following applies to the last step:

_Inputs_
* authn token
* `name` of user; e.g., `John Smith`.
* `organization`: optional

_Response:_
* Success or failure.

#### Required data interchange
_To server:_
* authn token
* `name` of user; e.g., `John Smith`.
* `organization`: optional

_From server:_
* Success/failure

#### References
1. [Authentication API: sign-up](../API/authn-signup.md)
2. [Authentication API: sign-in](../API/authn-signin.md)
2. [Owner API: new](../API/owner-new.md)
