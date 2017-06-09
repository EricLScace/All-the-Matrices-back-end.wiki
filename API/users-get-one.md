# Users API: fetch one user
## `GET /users/:id`

#### Request:

```sh
curl --include --request GET http://localhost:4741/users/$ID \
  --header "Authorization: Token token=$TOKEN"
```

```sh
ID=2
TOKEN=BAhJIiVlZDI……93b9f
scripts/user.sh
```

#### Response:

```md
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{
  "user": {
    "id": 2,
    "email": "bob@ava.com"
  }
}
```
