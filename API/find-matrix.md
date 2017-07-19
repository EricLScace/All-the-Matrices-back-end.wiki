# Matrix API: find matrices

The `/find-matrix` improves upon the now-deprecated `/matrix`. `/matrix` simply returned the first matrix which matched the supplied code prefix, suffix and manufacturer's symbol. However, in some cases multiple different matrices were manufactured with the same code — a situation which could not be reflected in the response to `/matrix`. While a version 1.1 for `/matrix` could have been developed, the design decision was made to represent the more powerful search and more comprehensive response capabilities in a new API exchange: `/find-matrix`.

## `GET /find-matrix`

#### Request:

```sh
curl --include --request GET http://localhost:4741/find-matrix \
  --header "Authorization: Token token=$TOKEN"
  --header "Content-Type: application/json" \
  --data '{
      "version": "1.0",
      "matrix": {
        "optical_size": ["12", "10"],
        "font_aux": ["Helvetica"]
        "font_normal": ["Helvetica"]
        …etc…see Note 4
      }
    }'
```

```sh
TOKEN=BAhJIiVlZDI……93b9f
PREFIX=7.5
SUFFIX=16
scripts/find-matrix.sh
```
_Notes:_
1. Anyone can search the database without logging in.
2. If not logged in, the token portion of the header should be omitted.
3. If logged in, the token portion of the header must be present to receiver ownership data in the response.
4. The following keys are permitted for search terms. One or more search values may be listed; the values _must_ be in an array. The search result is an AND for each key, and an OR for each value. In the example above, the search is for `Helvetica` font in either the `_aux` or `_normal` position on the matrix, AND (`optical_size` = `12` OR `10`). Omitted keys match any value. Keys with empty arrays also match any value.

**Permitted Keys:**

| Key        | Description |
|------------|---------------------------------------------------|
| `code_prefix` |  prefix number engraved on a matrix; e.g., the `7.5` for a matrix engraved with 7.5∆16.|
| `code_suffix` |  suffix number engraved on a matrix; e.g., the `16` for a matrix engraved with 7.5∆16.|
| `face_aux` and `face_normal` |  face for the typeface in the auxiliary or normal position, respectively; e.g., `italic`, `normal`.<br><br>_Note_ `italic` has no `s` at the end!|
| `figures_aux` and `figures_normal` |  style of figures for the typeface in the auxiliary or normal position, respectively; e.g., `lining`, `old-style`.|
| `font_aux` and `font_normal` |  name of the typeface in the  auxiliary or normal position, respectively. Before searching, the server will regularize the name using <br>– Headline capitalization; e.g., `Gothic No.1`<br>– No space between `No.` and the digits following; e.g., `1`.|
| `includes_aux`| `true` or `false`. `false` returns only matrices that have _no_ typeface in the auxiliary position; e.g., 1-line or large display typefaces. If absent, the search results include both matrices with and without auxiliary typefaces.|
| `is_emboss`| `true` or `false`. `true` for matrices that cast type with extra heights intended for embossing e.g., gold leaf.|
| `is_teletypesetter`| `true` or `false`. `true` for matrices used for setting type with paper tape (Linotype Teletypesetter).|
| `is_vertical`| `true` or `false`. `true` for matrices that cast vertical characters; e.g., for advertising or certain Asian fonts that are read vertically.
| `manufacturer` | name of manufacturer; e.g., `Linotype`.|
| `size_aux` and `size_normal` |  optical point size of the typeface in the auxiliary or normal position, respectively; i.e., with the aux1 and aux2 typeface, if present. Float format used for fractional point sizes; e.g., `7.5` for 7½ pt.
| `symbol`| the symbol engraved on the matrix between the prefix and suffix; e.g, the `∆` for a matrix engraved with 7.5∆16. _Note_ Linotype's symbol is represented by the Unicode representation of an upper-case Greek delta.|
| `weight_aux` and `weight_normal` |  name of weight for the typeface in the auxiliary or normal position, respectively; e.g., `normal`, `bold`.|
| `width_aux` and `width_normal` |  name of width for the typeface in the auxiliary or normal position, respectively; e.g., `normal`, `condensed`, `expanded`.|

#### Response:

Matching matrices are described in list of `matrix` objects.

For simple search results, three key values (`code_description`, `normal_typeface_description`, and `aux_typeface_description`) provide descriptive text strings of the matrix code and the typeface(s) contained on the matrix.

Ownership data is provided only to a logged-in user.

To support clients that populate local sortable/searchable tables, the `matrix` object also includes a full key-value list.

```md
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
{
  "version": "1.0",
  "matrix": {
    "code_description": "Linotype 7.5∆16",
    "normal_typeface_description": "7½ pt Opticon",
    "aux_typeface_description": "italic with small cap",
    "aux2_typeface": "small cap",
    "owner": "Firefly Press",
    "quantity": "0",
    "code_prefix": "7.5",
    "code_suffix": "16",
    "face_aux1": "normal",
    "face_aux2": "italic",
    "face_normal": "small cap",
    "figures_aux1": "lining",
    "figures_aux2": "lining",
    "figures_normal": "lining",
    "font_aux1": "Opticon",
    "font_aux2": "Opticon",
    "font_normal": "Opticon",
    "is_emboss": "false",
    "is_teletypesetter": "false:",
    "is_vertical": "false:",
    "manufacturer": "Linotype",
    "size_aux1": "7.5",
    "size_aux2": "7.5",
    "size_normal": "7.5",
    "symbol": "∆",
    "weight_aux1": "normal",
    "weight_aux2": "normal",
    "weight_normal": "normal",
    "width_aux1": "normal",
    "width_aux2": "normal",
    "width_normal": "normal"
  }
  "matrix": { … },
  …
}
```

If no matrix is found:

```md
HTTP/1.1 204 No Content
```
