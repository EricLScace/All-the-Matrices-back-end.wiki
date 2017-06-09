# APIs

Click on the links to view the details of each API function.

## Authentication API

| Function        | Verb   | URI Pattern            | Controller#Action |
|-----------------|--------|------------------------|-------------------|
| [register](authn-signup) | POST | `/sign-up` | `users#signup`    |
| [log in](authn-login) | POST | `/sign-in`    | `users#signin`    |
| [change password](authn-chpwd) | PATCH  | `/change-password/:id` | `users#changepw` |
| [log off](authn-logoff) | DELETE | `/sign-out/:id` | `users#signout`   |

_Notes:_
1. The authN utility verifies tokens provided with client requests on the following APIs. The authN utility does not deliver client requests containing invalid tokens to these APIs.
2. Although the authentication API tags one of the credential fields as `email`, the client dialog should solicit a generic `log-in ID` that is neither an email address nor the name of the user. A user's name and email address can change over the lifetime of the user.

## Users API

While defined by the authentication utility, these API calls are not employed in v1 of this web app.

| Function        | Verb   | URI Pattern            | Controller#Action |
|-----------------|--------|------------------------|-------------------|
| [fetch all users](users-get-all) | GET  | `/users` | `users#index` |
| [fetch 1 user](users-get-one) | GET  | `/users/:id` | `users#show` |

## Owner API

This API is used during user registration and user updates to settings.

| Function        | Verb   | URI Pattern            | Controller#Action |
|-----------------|--------|------------------------|-------------------|
| [register new owner](owner-new) | POST | `/owners` | `owners#register` |
| [view my owner info](owner-show) | GET | `/owners` | `owners#show` |
| [change settings](owner-chsettings) | PATCH | `/owners` | `owners#changesettings` |

_Note:_ v1 does not include a procedure for a user to remove herself from the owner or user-authentication tables.

## Matrix API

| Function        | Verb   | URI Pattern            | Controller#Action |
|-----------------|--------|------------------------|-------------------|
| [fetch 1 matrix](matrix-get-one) | GET | `/matrix` | `matrices#show` |
| [set quantity owned](matrix-own) | PATCH | `/matrix/:id` | `matrices#own` |
