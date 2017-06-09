# Owner API: add new owner

Typically the client invokes this method on the API after:
* a successful new-user registration has occurred with the authentication API.
* new user has been logged in.

## `POST /owners`

#### Request:

```sh
curl --include --request POST http://localhost:4741/owners \
  --header "Authorization: Token token=$TOKEN"
  --header "Content-Type: application/json" \
  --data '{
      "version": "1.0",
      "name": '"$NAME"',
      "organization": '"$ORGANIZATION"'
      }
    }'
```

```sh
TOKEN=BAhJIiVlZDI……93b9f
NAME='John Smith'
ORGANIZATION='Firefly Press'
scripts/owner-new.sh
```
_Notes:_
1. See this [StackOverflow](https://stackoverflow.com/questions/17029902/using-curl-post-with-variables-defined-in-bash-script-functions) about quotes in `curl` scripts. This needs to be tested carefully.
2. The authentication utility provides the server with `user_id` associated with a valid authN token; therefore, the API does not require the client to provide `user_id`.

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
