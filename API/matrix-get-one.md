# Matrix API: fetch one matrix

**Deprecated — Use `GET /find-matrix` [here](find-matrix) instead.**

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
**Deprecated — Use `GET /find-matrix` [here](find-matrix) instead.**
1. Anyone can search the database without logging in.
2. If not logged in, the token portion of the header should be omitted.
3. If logged in, the token portion of the header must be present to receiver ownership data in the response.

#### Response:

```md
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
{
  "version": "1.0",
  "matrix": {
    "code": "Linotype 7.5∆16",
    "normal_typeface": "7½ pt Opticon",
    "aux1_typeface": "italic",
    "aux2_typeface": "small cap"
    "owner": "Firefly Press",
    "quantity": "0"
  }
}
```

If no matrix is found:

```md
HTTP/1.1 204 No Content
```
**Deprecated — Use `GET /find-matrix` [here](find-matrix) instead.**
