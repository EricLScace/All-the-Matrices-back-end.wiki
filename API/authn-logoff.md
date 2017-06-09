# Authentication API: sign-out
## DELETE /sign-out/:id

#### Request:

```sh
curl http://localhost:4741/sign-out/$ID \
  --include \
  --request DELETE \
  --header "Authorization: Token token=$TOKEN"
```

```sh
ID=1
TOKEN=BAhJIiV……cd9fe293b9f
scripts/sign-out.sh
```

#### Response:

```md
HTTP/1.1 204 No Content
```
