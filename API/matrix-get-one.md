# Matrix API: fetch one matrix

## `GET /matrix`

#### Request:

```sh
curl --include --request GET http://localhost:4741/matrix \
  --header "Authorization: Token token=$TOKEN"
  --header "Content-Type: application/json" \
  --data '{
      "version": "1.0",
      "matrix": {
        "code_prefix": "'"$PREFIX"'",
        "symbol": "∆",
        "code_suffix": "'"$SUFFIX"'"
      }
    }'
```

```sh
TOKEN=BAhJIiVlZDI……93b9f
PREFIX=7.5
SUFFIX=16
scripts/matrix-get-one.sh
```
_Notes:_
Anyone can search the database without logging in.

#### Response:

```md
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
{
  "version": "1.0",
  "matrix": {
    "code": "7.5∆16",
    "normal_typeface": "7½ pt Opticon",
    "aux1_typeface": "italic",
    "aux2_typeface": "small cap"
  },
  "owners_matrices": {
    "owner": "Firefly Press",
    "quantity": "0"
  }
}
```

If no matrix is found:

```md
HTTP/1.1 204 No Content
```
