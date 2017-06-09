# Owner API: show current owner

Typically the client invokes this method to render the user's existing name & organization.

## `GET /owners`

#### Request:

```sh
curl --include --request GET http://localhost:4741/owners \
  --header "Authorization: Token token=$TOKEN" \
  --header "Content-Type: application/json" \
  --data '{
      "version": "1.0",
      }
    }'
```

```sh
TOKEN=BAhJIiVlZDI……93b9f
scripts/owner-show.sh
```
_Notes:_
2. The authentication utility provides the server with `user_id` associated with a valid authN token; therefore, the API does not require the client to provide `user_id`.

#### Response:

```md
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
{
  "owners": {
      "version": "1.0",
      "name": "John Smith",
      "organization": "Firefly Press"
    }
}```
