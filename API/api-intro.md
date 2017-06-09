# APIs

Click on the links to view the details of each API function.
## Authentication API
| function        | Verb   | URI Pattern            | Controller#Action |
|-----------------|--------|------------------------|-------------------|
| [register](./authn-signup.md) | POST | `/sign-up` | `users#signup`    |
| [log in](./authn-login.md) | POST | `/sign-in`    | `users#signin`    |
| [change password](./authn-chpwd.md) | PATCH  | `/change-password/:id` | `users#changepw` |
| [log off](./authn-logoff.md) | DELETE | `/sign-out/:id` | `users#signout`   |

## Users API
| function        | Verb   | URI Pattern            | Controller#Action |
|-----------------|--------|------------------------|-------------------|
| [fetch all users](./users-get-all.md) | GET  | `/users` | `users#index` |
| [fetch 1 user](./users-get-one.md) | GET  | `/users/1` | `users#show` |
