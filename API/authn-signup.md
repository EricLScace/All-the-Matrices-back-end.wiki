# Authentication API: sign-up
## `POST /sign-up`

#### Request:

```sh
curl http://localhost:4741/sign-up \
  --include \
  --request POST \
  --header "Content-Type: application/json" \
  --data '{
    "credentials": {
      "email": "'"${EMAIL}"'",
      "password": "'"${PASSWORD}"'",
      "password_confirmation": "'"${PASSWORD}"'"
      "name": ""'"$NAME"'"",
      "organization": ""'"$ORGANIZATION"'""
    }
  }'
```

```sh
EMAIL=ava@bob.com
PASSWORD=hannah
NAME="Alice Ava"
ORGANIZATION="Alice & Bob Typesetting"
scripts/sign-up.sh
```

#### Response:

```md
HTTP/1.1 201 Created
Content-Type: application/json; charset=utf-8

{
  "user": {
    "id": 1,
    "email": "ava@bob.com",
    "name": "Alice Ava",
    "organization": "Alice & Bob Typesetting"
  }
}
```

#### Duplicate registration:

```md
HTTP/1.1 400 Bad Request
Content-Type: application/json; charset=utf-8
{
  "email":["has already been taken"]
}
```
