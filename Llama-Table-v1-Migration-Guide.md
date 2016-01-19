# Llama Table v1 Migration Guide

This guide will cover the migration of Llama Table from v0.6.0 to v1.0.0.

## 0. Things to keep in mind

Before upgrading, please be aware:

* This upgrade has not been tested on Ember 2.0. Things may change again in the future.
* The project no longer contains any views. Views have been deprecated in Ember 1.13 and removed in Ember 2.0. All views are now components. Please ensure you are across the differences between views and components in Ember.

If you have any questions, comments or concerns, you can:

* [Raise a GitHub issue](https://github.com/luxbet/ember-cli-llama-table/issues)
* [Contact @j- directly](mailto:j@skeoh.com)

## 1. Install v1 of Llama Table

```sh
$ npm install --save ember-cli-llama-table@v1.0.0
```

## 2. Update import module paths

The tree structure of Llama Table has changed. As an example, here are the relative structures and the location of component and template files for the body cell, header cell, and table component.

**v0.6.0**:
```
addon/
  components/
    llama-table.js
  views/
    llama-body-cell.js
    llama-header-cell.js
    ...
  ...
app/
  templates/
    components/
      llama-table.hbs
    llama-body-cell.hbs
    llama-header-cell.hbs
    ...
  ...
```

**v1.0.0**:
```
addon/
  components/
    llama-body-cell/
      component.js
      template.hbs
    llama-header-cell/
      component.js
      template.hbs
    llama-table/
      component.js
      template.hbs
    ...
  ...
app/
  components/
    llama-body-cell/
      component.js
    llama-header-cell/
      component.js
    llama-table/
      component.js
```

When extending the base body cell, paths should be updated to import from the v1 structure:

```js
// Old style
import LlamaBodyCell from 'llama-table/views/llama-body-cell';

// New style
import LlamaBodyCell from 'llama-table/components/llama-body-cell/component';
```

## 3. Replace `templateName` with `layout` in component subclasses

Since cells are now components and no longer views, each cell must define a layout instead of a template.

Subclasses of Llama Table components must specify a `layout` to override the default appearance:

```js
import LlamaBodyCell from 'llama-table/components/llama-body-cell/component';
// Import .hbs file as if it were a JS module
import layout from 'foo-project/templates/components/fancy-cell';

const FancyCell = LlamaBodyCell.extend({
    layout,
    // ...
});

export default FancyCell;
```

## 4. Update references to `controller` in component subclasses

Since previous versions of Llama Table used views to define cells, each view could reference a `controller` (which was the Llama Table component instance). `controller` is now a self-referential property.

As such, a new property called `root` has been introduced.

```js
const TestCell = LlamaBodyCell.extend({
    init: function () {
        this._super();
        // Output Llama Table component configuration
        console.log(this.get('root.config'));
    },
});
```

## 5. Update references to `llama-table` view

v0.6.0 had both a `llama-table` component and a `llama-table` view. Since views are deprecated and everything must be a component, there is now a naming conflict between the two.

Thusly, `llama-table-main` is the new name of the view. Please update any references accordingly.

## 6. Custom view configuration _must_ be a string

v0.6.0 allowed you to define custom cell view types as a string that could be looked up in the resolver to find the view constructor, or a constructor could be passed directly.

As of v1.0.0, custom cell types can **only** be defined as a string. All custom cell types must be resolvable. For example:

```js
// No need to import cell class
import CustomCellComponent from 'foo-project/components/custom-cell';

const IndexController = Em.Controller.extend({
    tableData: Em.computed.alias('model'),
    tableColumns: [
        { name: 'foo', label: 'Foo', type: 'custom' },
    ],
    tableConfig: {
        types: [
            // Cannot pass reference to `view`, must be given a string
            { name: 'custom', view: 'custom-cell' },
        ],
    },
});
```

For a practical example, see [`addon/mixins/view-constructors.js` v1 diff](https://github.com/luxbet/ember-cli-llama-table/pull/30/files#diff-c0c76b54d7f530768f25e7edec0e9f47).

## 7. Ember component inbound actions has been removed

The [`ember-component-inbound-actions`](https://www.npmjs.com/package/ember-component-inbound-actions) addon has been removed as a dependency of Llama Table.

If you relied on this addon, please add it as a dependency to your own project, extend the `llama-table` component and apply `ember-component-inbound-actions` as a mixin to that subclass.

## 8. `sortFunction` configuration is removed

v0.6.0 allowed custom sorting logic for table rows. This is no longer supported, and the `sortFunction` configuration option will be ignored.

## 9. `sortAscending` configuration is removed

As of v1.0.0, sort properties must be defined in a single array of column names, optionally appended with `:asc` (default sort order) or `:desc`.

The `sortAscending` property has been deprecated in Ember 1.13 and will no longer be supported in Llama Table.

## 10. Remove references to child views

Subview instance references are no longer maintained by parent views. The table component no longer maintains a reference to its header/body/footer, the body no longer maintains a reference to its columns, the column its cells etc.

v1.0.0 does not have any references to properties named 'view' eg. `bodyView`, `cellViews` etc. Please also remove references to `childViews` from any Llama Table subclass.
