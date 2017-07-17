# v0.2 Tables, Object Relationship Model, Entity Relationship Diagram
![Entity Relationship Diagram](data-structures-v0-2.png)

**Changes from v0.1 ERD highlighted in yellow**
<br>**Fallback plan for GA Project #4 to meet minimal requirements:  implement only the `Sources` table and its join with `Matrices.`**

### Owners (Users)
_Note:_ In the ERD, the Owners table is synonymous with the Users table employed for authentication.

* User authentication is provided with the template. It provides a `user_id` for authenticated users.
* The corresponding table was extended in v0.1 to include the user's Name (e.g., "Eric Scace") and organization (e.g., "Skaneateles Press"). This information is used to register ownership of matrix sets.
* Potential owners of matrices must register as a user, and hold a current authN token in order to claim/change ownership of matrices.

The Owners table contains:
* `owner_id: primary key`
* `email: text` email (employed as a username for authentication). Required.
* `name: text` Name provided by registered user. _Note:_ This name is unrelated to the `username` employed for authentication. Required.
* `organization: text` Optional name of the owner's organization. For future use in searching for existing owners of a matrix. Optional.

_Relationships:_
* A many-to-many relationship exists between owners and matrices, implemented through the `owners_matrices` join table.
* If all owners of a matrix are removed, the matrix listing still persists.
* If all matrices for an owner are removed, the user still persist.

_Data sources and updates_
* Client-side settings dialog allows registered users to change their name and organization details.

### owners_matrices
The owners-matrices table is a join that identifies which owners own which matrices. The table contains:
* `owner_matrix_id: primary key`
* `matrix_id: reference`
* `owner_id: reference`
* `quantity: integer` must be 0 or positive.

### Notes
The Notes table contains miscellaneous notes about the quirks of specific matrix sets; e.g., that a Linotype machine mold setting has to be adjusted slightly differently for a Teletypesetter matrix.

The Notes table contains:
* `note_id: primary key`
* `note: text` The note itself.

_Relationships:_
* A many-to-many relationshi exists between notes and matrices, implemented throuhg the `notes_matrices` join table.
* If all notes for a matrix are removed, the matrix listing persists.
* If all matrices for a note are removed, the note may be removed.

_Data sources and updates_
* Notes are set through table seeding.

### Sources
The Sources table contains description to the reference source data for each matrix; e.g., books, emails.

The Sources table contains:
* `source_id: primary key`
* `source: text` The source itself; e.g., book description. Mandatory.

_Relationships:_
* A many-to-many relationshi exists between sources and matrices, implemented throuhg the `sources_matrices` join table.
* If all sources for a matrix are removed, the matrix listing persists.
* If all matrices for a source are removed, the source may be removed.
* The join table includes:
  - `page: text` Page numbers (or, for a magazine, issue & page number) for a particular matrix's reference. Optional.

_Data sources and updates_
* Sources are set through table seeding.

### Matrices
The Matrices table contains:
* `matrix_id: primary key`
* `manufacturer: manufacturer_id` (belongs_to) mandatory
* `code_prefix: float` The digits before the manufacturer's symbol e.g., `5.5` in a matrix code of `5.5∆9`. Mandatory
* `code_suffix: integer` mandatory; e.g., `250`
* `is_emboss: boolean` True if the matrix casts type of extra height needed for embossing; e.g., to apply gold leaf to a page or cover. Mandatory.
* `is_teletypesetter: boolean` True if the matrix is used by a Teletypesetting machine (sets lines of type by reading paper tape, rather than using keyboard input). Mandatory.
* `is vertical: boolean` True if the matrix casts type in vertical orientation (column read from top to bottom). Typically used for advertising material or for Asian fonts read from top to bottom; e.g., some Japanese or Chinese. Mandatory.
* `size_normal: optical_size_id` Point size for the typeface in normal position. (has one) Optional.
* `size_aux1: optical_size_id` and `size_aux2: optical_size_id`  Point sizes for the typefaces in auxiliary position. (has one) Optional.
* `typeface_normal: typeface_id` (has_one) optional. This was mandatory in v0.1; however, an edge case was found — at least one matrix only casts type in the auxiliary position.
* `typeface_auxiliary1: typeface_id` (has_one) optional
* `typeface_auxiliary2: typeface_id` (has_one) optional

The values in the Matrices table are set via table seeding from a Linotype matrix database provided by Frank Romano. In v0.2 these values cannot be edited by users.

_Notes:_
2. The normal and auxiliary position may contain two entirely different typefaces. Example: 24∆142 contains Bodoni Book 24-pt in normal position, and Century 18-pt expanded in auxiliary position.
3. The auxiliary position may carry two faces; e.g., 14∆94 contains Bodoni 14-pt in the normal position, and Bodoni 14-pt italics & small caps in the auxiliary position. While these are represented as two typefaces in the table, in user presentation one only needs to present the name of the second face (assuming all other Typeface columns are identical).

_Relationships:_ Each of the 3 typeface columns in the Matrices table has only one typeface. A Typeface belongs to its entry in the matrix row. A Typeface may belong to many matrices.

#### Manufacturers
* `manufacturer_id: primary key`
* `name: text` e.g., `Linotype`. _Note:_ In v0.2 only Linotype matrices are loaded into the tables.
* `symbol: text` e.g., `∆` for all Linotype matrices.

#### Optical_Sizes
* `optical_size_id: primary key`
* `optical_size: float` e.g., `7.5` (in points)

### Typeface parameter tables
The values in these tables are set through table seeding. In v0.2 these tables cannot be edited by users. The parameter tables are, in alphabetical order:

> #### Faces
> * `face_id: primary key`
> * `face: text` e.g., `italic`
>
> #### Fonts
> * `font_id: primary key`
> * `font: text` e.g., `Bodini`
>
> #### Weights
> * `weight_id: primary key`
> * `weight: text` e.g., `bold`
>
> #### Widths
> * `width_id: primary key`
> * `width: text` e.g., `condensed`
>
> #### Figures
> * `figure_id: primary key`
> * `figure: text` contains a description of the style of digits; e.g., `old-style`, `proportional`, `lining`, `bank check` (OCR).

### Typefaces join table
A join table that unifies font, optical_size, weight, width, face and orientation:
* `typeface_id: primary key`
* `font: font_id`
* `weight: weight_id`
* `width: width_id`
* `face: face_id`
* `figure: figure_id`
* `is_outline: boolean` True if the typeface glyphs are outlines (i.e., not filled in solid.) Mandatory.
* `is_strikethrough` True if the typeface glyphs are strikethroughs (i.e., with a horizontal line through the character). Mandatory.
* `is_underline` True if the typeface glypes are underlined. Mandatory.

_Note:_ All typeface parameter relationships are has_many/belongs-to.
