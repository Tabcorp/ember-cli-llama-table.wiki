## Fields

Llama table can be configured with any of the following optional properties:

### `isSortable` (_boolean_)

Overrides the [[column isSortable|Column-definition#issortable-boolean-default--true]] value for every column.

### `isResizable` (_boolean_)

Overrides the [[column isResizable|Column-definition#isresizable-boolean-default--true]] value for every column.

### `sortAscending` (_boolean_)

Sorts table in ascending order if `true`. Sorts in descending order otherwise.

See [Ember.SortableMixin#sortAscending](http://emberjs.com/api/classes/Ember.SortableMixin.html#property_sortAscending).

### `sortFunction` (_function_)

Custom sorting function. Uses basic value comparison if not defined.

See [Ember.SortableMixin#sortFunction](http://emberjs.com/api/classes/Ember.SortableMixin.html#property_sortFunction).

### `sortProperties` (_string[]_)

Names of columns to sort by. Maps to [[column name|Column-definition#name-string]].

See [Ember.SortableMixin#sortAscending](http://emberjs.com/api/classes/Ember.SortableMixin.html#property_sortAscending).

### `types` (_object[]_)

An array of column type definitions. Each definition must have the following fields:
* `name` (string) - Maps to [[column name|Column-definition#name-string]]
* `view` (Ember.View) - View constructor to use for this cell