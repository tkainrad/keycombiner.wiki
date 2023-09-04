Many KeyCombiner users like to build custom collections with hundreds of manually defined shortcuts. This enables interesting and diverse use cases.

Note: Individual collections are currently restricted to 500 combinations for performance reasons. However, as a _Pro_ user, you can have as many collections as you want.

## Different Approaches


## Importing from public collections

KeyCombiner makes it very easy to create a collection with all your shortcuts by importing them from [public collections](https://keycombiner.com/collections/). Similar to how you create playlists in music software, KeyCombiner lets you import shortcuts into your collections.

## Using *Save as New*

Another simple approach for avoiding most manual typing is the *Save as New* feature. When editing an existing combination in one of your collections, you can make modifications and then choose *Save as New*.
Via this approach, you can keep most of the fields and only edit what you need to be different. The most common use case for this technique is creating many combinations with the same [Context and Category](Context-VS-Category).



## CSV Import

Another option is KeyCombiner's CSV import, which is probably the most efficient method to build large collections of custom shortcuts.

Use your favorite spreadsheet editor, such as [Microsoft Excel](https://keycombiner.com/collections/excel/) or [Google Sheets](https://keycombiner.com/collections/sheets/), to create large collections. Then, click the dots icon in the top right of a personal collection page and choose *Import CSV Data*:

![Text snippet input](https://github.com/tkainrad/keycombiner/blob/40b1f150c05aae7a344e422a9ebec9f83f7699db/Resources/csv-import/csv-import-modal.png)


The modal contains download links for exemplary CSV files. The basic structure is straightforward:

```csv
"Description","Keys","Keys (macOS)","Context","Category"
"Open File...","ctrl+o","cmd+o","Essential","File Management"
"Save","ctrl+s","cmd+s","Essential","File Management"
```