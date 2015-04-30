These are the current config options (as of v0.5.1) in alphabetical order, with their default values.

```js
{

	// Show headers at the bottom of the table as well as the top.
	"dualHeaders": true,

	// Show this text when the table is empty and not in a loading state.
	"emptyText": "No records to display",

	// When true, triggers "rowClick" action every time a row is clicked.
	"enableRowClick": false,

	// Used as the data source for the footer row.
	// Passed the table data as its `content`.
	"footerController": null,

	// Enable sub-tables.
	"hasSubcontent": false,

	// Data loading state. Used to toggle empty message.
	"isLoading": false,

	// Global override for column resizing.
	"isResizable": true,

	// Global override for column sorting.
	"isSortable": true,

	// Show this text when the table data is still loading.
	"loadingText": "Loading...",

	// Only allow this table to reach a certain height in pixels.
	"maxHeight": null,

	// Restrict cell focus to editable cells only.
	"onlyFocusEditable": false,

	// Horizontal scroll amount. Is bound both ways.
	"scrollLeft": 0,

	// Vertical scroll amount. Like above, bound both ways.
	"scrollTop": 0,

	// Show a footer row below all body. Is sticky.
	"showFooter": false,

	// Sort rows in ascending order. False is descending.
	"sortAscending": true,

	// Array of properties to sort on.
	"sortProperties": null,

	// Allow focus to wrap horizontally.
	"wrapFocusHorizontal": false,

	// Allow focus to wrap vertically.
	"wrapFocusVertical": false

}
```