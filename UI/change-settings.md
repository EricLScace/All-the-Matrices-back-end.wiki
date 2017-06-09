# UI: settings

#### When
Settings may be accessed anytime the user is logged in.

#### What
Settings dialog allows the user to:
* change his authentication password. _Note:_ The authentication log-in ID cannot be changed without re-registration as a different user for authentication purposes.
  * Input: `old password`, `new password` (entered twice identically)
  * Responses:
    * Password changed
    * New passwords not identical.
    * Old password not correct.
* change name
  * Input: `new name`
  * Response:
    * Name changed from `old name` to `new name`
* change email address (enhancement for v1)
  * Input: `new email address`
  * Response:
    * Email changed from `old email` to `new email`
* change organization
  * Input: `new organization name`
  * Response:
    * Organization changed from `old organization name` to `new organization name`.

#### Required data interchange
* To server:
  * Inputs for each setting being changed. _Note:_ Client is expected to verify both password entries are equal before calling server.
  * `user_id`
  * authN token
* From server:
  * Success/failure.
  * If success, server returns old and new field values. Client need not cache these between its request and the server's response.


#### References
1. [Authentication API: change-password](../API/authn-chpwd.md)
1. [Owner API: change-settings](../API/owner-chsettings.md)
