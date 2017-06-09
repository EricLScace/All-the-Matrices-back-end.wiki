# Authentication API: change-password
## `PATCH /change-password/:id`
#### Request:

```sh
curl --include --request PATCH "http://localhost:4741/change-password/$ID" \
  --header "Authorization: Token token=$TOKEN" \
  --header "Content-Type: application/json" \
  --data '{
    "passwords": {
      "old": "'"${OLDPW}"'",
      "new": "'"${NEWPW}"'"
    }
  }'
```

```sh
ID=1
OLDPW=hannah
NEWPW=elle
TOKEN=BAhJIiVlZDIwZTMz……cd9fe293b9f
scripts/change-password.sh
```

#### Response:

```md
HTTP/1.1 204 No Content
```
