# UI: view matrix

#### When
A user may view a matrix at any time, even if not logged in.

For logged-in users, viewing a matrix also shows the number of sets of that matrix owned by the user's organization (if defined in the user's profile) or by the user personally (if the organization field is blank). _Note:_ For v1, if the user profile includes an organization name, assume the organization owns the matrix sets. Also assume only one person in the organization has registered matrix set ownership; i.e., the server does not need to scan all users with the same organization name to compile a total number of claimed sets.

While viewing a matrix, logged-in users can update the number of owned sets. If the user has not claimed ownership before, the logged-in user can claim ownership now by supplying the number of sets owned.

#### What
* Inputs:
  * _Note:_ Manufacturer limited to Linotype for v1.
  * Code prefix
  * Code suffix
* Responses:
  * Matrix code not found.
  * If matrix code is in the database, return:
    * Normal typeface parameters: compiled into a text string
    * If Auxiliary1 typeface exists on this matrix, then the server compiles these into a text string, removing any parameter values (e.g., font) identical the Normal Typeface parameters.
    * If Auxiliary2 typeface exists on this matrix, then append `and` plus only the parameters that differ from the Auxiliary1 typeface.
    * If the user is logged-in, show the number of sets of this matrix that this user/organization owns. This field may be updated by the user from the response.

_Notes:_
1. Server orders the typeface text strings in canonical typographer syntax:
  * optical size. _Note:_ Server will convert fractional `optical_size` values into a text string with vulgar fractions; e.g., `7½ pt`. Client must render with a font that includes vulgar fractions for half, quarters and thirds: `½ ¼ ¾ ⅓ ⅔`
  * font (leading caps)
  * face: omitted if `roman` for Latin fonts
  * weight: omitted if `regular`
  * width: omitted if `normal`
  * orientation: omitted if `horizontal`
  _Example:_ 5¼ point Bodini Book italics bold condensed vertical
1. Following canonical typographer syntax, the server delivers a reduced Auxiliary1 typeface text string when parameter values are identical to the Normal typeface; i.e., by dropping the identical parameters.
2. Following canonical typographer syntax, the server delivers a reduced Auxiliary2 typeface text string when parameter values are identical to the Auxiliary1 typeface; i.e., by dropping the identical parameters.
1. Canonical typographer syntax is for the client to display:
  * the Normal Typeface text string;
  * if an Auxiliary1 Typeface is present, append `with` followed by the Auxiliary1 typeface text string;
  * if an Auxiliary2 Typeface is present, append `and` followed by the Auxiliary2 typeface text string.
1. Clients may display the face of Latin fonts in the corresponding face; e.g., _italic_. The common Face values are: `roman` (default, usually omitted), `italics`, `small caps`, and `strike through` (termed _cancelled_ by Linotype).
2. In contrast, the following Client behavior is discouraged:
  * using the Typeface's weight (e.g., bold) when displaying the Typeface text string
  * using the Typeface's font (e.g., Century Schoolbook) when display the Typeface text string. Not only can this result in difficult to read presentation to the user, but can be confusing for fonts containing glyphs for languages different from the user's working language(s). Furthermore, some typefaces contain only specialized glyphs; e.g., for mathematical formulæ.


  _Example:_
  User enters `10∆4`. Client shows:
  ```
  12 pt Original Old Style
     with
  italics and small caps

  Firefly Press owns 2 sets of this matrix.
  ```

#### Required data interchange: view a matrix
_To server:_
* Matrix code prefix, manufacturer_symbol & suffix. _Note:_ Although v1 assumes Linotype as the manufacturer, the symbol is included in the API call now for future compatibility.
* If logged-in:
  * `user_id`
  * authN token

_From server:_
* Normal, Auxiliary1, Auxiliary2 Typeface parameters as three strings.
* For logged-in users with valid authN tokens:
  * Quantity-owned
  * Owner (user's `organization` if defined; else user's `name`)

#### Required data interchange: define ownership of a matrix sets

_To server:_
* `user_id`
* authN token
* 'matrix_id'
* number of sets owned

_From server:_
* Success or failure.


#### References
[Matrix API: get-one](../API/matrix-get-one.md)
