## Fields

Columns are expected to be defined with the following properties:

### `name` (_string_)

Identifier for column. Used to bind data. Must be unique.

### `label` (_string_, default = `""`)

Column header text. For display purposes only. Does not need to be unique.

### `order` (_number_)

Column index. Must be unique.

### `type` (_string_, default = `"text"`)

Column data type. Can be one of the following:
* `'text'`
* `'number'`

### `isSortable` (_boolean_, default = `true`)

Column can be sorted (by clicking column header or other method).

### `isEditable` (_boolean_, default = `false`)

Fields in column can be edited.

### `isHidden` (_boolean_, default = `false`)

Column is hidden from view.

### `isFixed` (_boolean_, default = `false`)

If `true`, column's show/hide state cannot be modified.

### `isResizable` (_boolean_, default = `true`)

If `false`, column's width cannot be modified.

### `isClickable` (_boolean_, default = `true`)

If `false`, cell click events will not propagate.