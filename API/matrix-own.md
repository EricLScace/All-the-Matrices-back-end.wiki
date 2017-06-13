# Matrix API: change quantities owned for a set of matrices

## `PATCH /own-matrix`

#### Request:

```sh
curl --include --request PATCH http://localhost:4741/own-matrix \
  --header "Authorization: Token token=$TOKEN" \
  --header "Content-Type: application/json" \
  --data '{
      "version": "1.0",
      "matrix": {
        "code_prefix": "'"$PREFIX"'",
        "symbol": "∆",
        "code_suffix": "'"$SUFFIX"'",
        "quantity": "'"$QUANTITY"'"
      }
    }'
```

```sh
TOKEN=BAhJIiVlZDI……93b9f
QUANTITY=3
scripts/matrix-own.sh
```

_Note:_ The authentication utility provides the server with authenticated `user_id` associated with a valid authN token.

#### Response:

_Note:_ To allow the client to re-use code in rendering the result, the response is of the same form as that for viewing a matrix.

```md
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
{
  "version": "1.0",
  "matrix": {
    "matrix_id": "176",
    "code": "7.5∆16",
    "typeface_normal": "7½ point Opticon",
    "typeface_auxiliary1": "italics",
    "typeface_auxiliary2": "small caps"
    "owner": "Firefly Press",
    "quantity": "3"
  }
}
```

If no matrix is found:

```md
HTTP/1.1 204 No Content
```

If quantity is omitted, or not an integer >= 0:


```md
HTTP/1.1 400 Bad Request
```
