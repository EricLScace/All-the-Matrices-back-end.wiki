# v0.2 APIs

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
2. Although the authentication API tags one of the credential fields as `email`, the client dialog should solicit a generic `log-in ID` that is neither an email address nor the name of the user. A user's name and email address can change over the lifetime of the user. See issue [#194](https://github.com/EricLScace/All-the-Matrices-back-end/issues/194) that will decouple email address from log-in name.

## Users API

While defined by the authentication utility, these API calls are not employed in v0.2 of this web app.

| Function        | Verb   | URI Pattern            | Controller#Action |
|-----------------|--------|------------------------|-------------------|
| [fetch all users](users-get-all) | GET  | `/users` | `users#index` |
| [fetch 1 user](users-get-one) | GET  | `/users/:id` | `users#show` |
| [change settings](users-chsettings) | PATCH | `/users/:id` | `users#update` |

_Note:_ v0.2 does not include a procedure for a user to remove herself from the owner or user-authentication tables.

## Matrix API

| Function        | Verb   | URI Pattern            | Controller#Action |
|-----------------|--------|------------------------|-------------------|
| [fetch 1 matrix](matrix-get-one)<br>**Deprecated: see Note** | GET | `/matrix` | `matrices#show` |
| [find matrices](find-matrix)| GET | `/find-matrix` | `matrices#show` |
| [set quantity owned](matrix-own) | PATCH | `/own-matrix` | `matrices#own` |

_Note:_ The `/matrix` GET has been deprecated. On rare occasions a matrix code may be associated with multiple matrices, or source documents may disagree as to which matrix information was associated with a matrix code. The deprecated `/matrex` GET will only return an arbitrary matrix from the set of matrices sharing the same code. Use the more general `/find-matrix` GET.
