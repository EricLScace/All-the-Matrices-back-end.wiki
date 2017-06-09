# Tables, Object Relationship Model, Entity Relationship Diagram

## v1.0
![Entity Relationship Diagram](./data_structures_v1.png)
### Users
User authentication is provided with the template. It provides a `user_id` for authenticated users.

### Owners
Potential owners of matrices must register as a user, and hold a current authN token in order to claim/change ownership of matrices.

The Owners table contains:
* `owner_id: primary key`
* `name: text` Name provided by registered user. _Note:_ This name is unrelated to the `username` employed for authentication. Required.
* `organization: text` Optional name of the owner's organization. For future use in searching for existing owners of a matrix.

_Relationships:_
* A 1:1 relationship exists between owners and registered users.
* A many-to-many relationship exists between owners and matrices, implemented through the `owners_matrices` join table.
* If all owners of a matrix are removed, the matrix listing still persists.
* If a matrix is deleted, its owners still persist.

_Data sources and updates_
* The client-side sign-up (registration) dialog also solicits user name and organization.
* Client-side settings dialog allows users to change their name and organization details.

### owners_matrices
The owners-matrices table is a join that identifies which owners own which matrices. The table contains:
* `owner_matrix_id: primary key`
* `matrix_id: reference`
* `owner_id: reference`
* `quantity: integer` must be 0 or positive.

### Matrices
The Matrices table contains:
* `matrix_id: primary key`
* `manufacturer: manufacturer_id` (belongs_to) mandatory
* `code_prefix: float` The digits before the manufacturer's symbol e.g., `5.5` in a matrix code of `5.5∆9`. Mandatory
* `code_suffix: integer` mandatory; e.g., `250`
* `typeface_normal: typeface_id` (has_one) mandatory
* `typeface_auxiliary1: typeface_id` (has_one) optional
* `typeface_auxiliary2: typeface_id` (has_one) optional

The values in the Matrices table are set via table seeding from a Linotype matrix database provided by Frank Romano. In v1 these values cannot be editted by users.

_Notes:_
2. The normal and auxiliary position may contain two entirely different typefaces. Example: 24∆142 contains Bodoni Book 24-pt in normal position, and Century 18-pt expanded in auxiliary position.
3. The auxiliary position may carry two faces; e.g., 14∆94 contains Bodoni 14-pt in the normal position, and Bodoni 14-pt italics & small caps in the auxiliary position. While these are represented as two typefaces in the table, in user presentation one only needs to present the name of the second face (assuming all other Typeface columns are identical).

_Relationships:_ Each of the 3 typeface columns in the Matrices table has only one typeface. A Typeface belongs to its entry in the matrix row. A Typeface may belong to many matrices.

### Typeface parameter tables
The values in these tables are set through table seeding. In v1 these tables cannot be edited by users. The parameter tables are, in alphabetical order:

> #### Faces
> * `face_id: primary key`
> * `face: text` e.g., `italic`
>
> #### Fonts
> * `font_id: primary key`
> * `font: text` e.g., `Bodini`
>
> #### Optical_Sizes
> * `optical_size_id: primary key`
> * `optical_size: float` e.g., `7.5` (in points)
>
> #### Orientations
> * `orientation_id: primary key`
> * `orientation: text` e.g., `vertical`
>
> #### Weights
> * `weight_id: primary key`
> * `weight: text` e.g., `bold`
>
> #### Widths
> * `width_id: primary key`
> * `width: text` e.g., `condensed`

#### Manufacturers
* `manufacturer_id: primary key`
* `name: text` e.g., `Linotype`. _Note:_ In this version only Linotype matrices are loaded into the tables.
* `symbol: text` e.g., `∆`

### Typefaces join table
A join table that unifies font, optical_size, weight, width, face and orientation:
* `typeface_id: primary key`
* `font: font_id`
* `optical_size: optical_size_id`
* `weight: weight_id`
* `width: width_id`
* `face: face_id`
* `orientation: orientation_id`

_Notes:_
2. Only rarely is a typeface oriented vertically.
3. All typeface parameter relationships are has_many/belongs-to.
