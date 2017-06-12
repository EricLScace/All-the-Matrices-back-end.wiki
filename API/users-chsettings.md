# Users API: change owner settings

## `PATCH /user/:id`

#### Request:

Both name or organization field must be present.

```sh
curl --include --request PATCH http://localhost:4741/users/$ID \
  --header "Authorization: Token token=$TOKEN" \
  --header "Content-Type: application/json" \
  --data '{
    "credentials": {
      "name": ""'"$NAME"'"",
      "organization": ""'"$ORGANIZATION"'""
    }
  }'
```

```sh
ID=1
TOKEN=BAhJIiVlZDI……93b9f
NAME='John Smith'
ORGANIZATION='Firefly Press'
scripts/owner-change.sh
```

#### Response:

```md
HTTP/1.1 204 No Content
```
