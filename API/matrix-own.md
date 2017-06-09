# Matrix API: change quantities owned for a set of matrices

## `PATCH /matrix/:id`

#### Request:

```sh
curl --include --request PATCH http://localhost:4741/matrix/"$MATRIXID" \
  --header "Authorization: Token token=$TOKEN"
  --header "Content-Type: application/json" \
  --data '{
      "version": "1.0",
      "quantity": '"$QUANTITY"',
      "user_id": '"$ID"'
      }
    }'
```

```sh
MATRIXID=176
ID=1
TOKEN=BAhJIiVlZDI……93b9f
QUANTITY=3
scripts/user.sh
```
_Note:_ See this [StackOverflow](https://stackoverflow.com/questions/17029902/using-curl-post-with-variables-defined-in-bash-script-functions) about quotes in `curl` scripts. This needs to be tested carefully.

#### Response:

To allow the client to re-use code in rendering the result, the response is of the same form as that for viewing a matrix.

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
  },
  "owners_matrices": {
    "owner": "Firefly Press",
    "quantity": "3"
  }
}
```
