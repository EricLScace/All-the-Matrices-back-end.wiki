# Tables, Object Relationship Model, Entity Relationship Diagram

## v1.0 minimum compliant version

### Admin user authentication
User authentication is provided with the template.

### Matrices
* primary key
* code_prefix: float; e.g., 7.5
* manufacturer: manufacturer_id (has_one)
* code_suffix: integer; 250
* normal_typeface: typeface_id (has_one)
* auxiliary_typeface_1: typeface_id (has_one)
* auxiliary_typeface_2: typeface_id (has_one)

_Notes:_
2. The normal and auxiliary position may contain two entirely different typefaces. Example: 24∆142 contains Bodoni Book 24-pt in normal position, and Century 18-pt expanded in auxiliary position.
3. The auxiliary position may carry two faces; e.g., 14∆94 contains Bodoni 14-pt in the normal position, and Bodoni 14-pt italics & small caps in the auxiliary position. While these are represented as two typefaces in the table, in user presentation one only needs to present the name of the second face (assuming all other Typeface columns are identical).
4. Each of the 3 typeface columns in the Matrices table has only one typeface. A typeface belongs to its entry in the Matrix. A Typeface may belong to many matrices.

### Typeface parameter tables
> In alphabetical order:
#### Fonts
* primary key
* font: text; e.g., Bodini
>
#### Optical_Sizes
* primary key
* optical_size: float; e.g., 7.5 (points)
>
#### Weights
* primary key
* weight: text; e.g., bold
>
#### Widths
* primary key
* width: text; e.g., condensed
>
#### Faces
* primary key
* face: text; e.g., italic
>
### Orientations
* primary key
* orientation: text; e.g., vertical
>
### Manufacturers
* primary key
* name: text; e.g., 'Linotype'
* symbol: text; e.g., '∆'

### Typefaces join table
A join table that unifies font, optical_size, weight, width, face and orientation:
* primary key
* font: font_id
* optical_size: optical_size_id
* weight: weight_id
* width: width_id
* face: face_id
* orientation: orientation_id

_Notes:_
1. The columns are in the order normally used in a typeface description presented to users; e.g., "Bodoni 7½ pt bold condensed italic". Note the use of vulgar fractions for representing fractional point sizes.
2. Only rarely is a typeface oriented vertically.
3. All relationships are many-to-many bi-directional.

### Matrices_Typefaces join table
This join table faciliates look-ups; e.g., "which matrices contain a specific (or partially-described) typeface"
* primary key
* matrix_id
* typeface_id

### Matrices_Manufacturers join tabkle
