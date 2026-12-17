# Known limitations

These notes apply to Adobe Table Fixer version 0.1.13.

## Export through the panel

Use **Export accessible PDF** in Table Fixer. A PDF made with InDesign's regular **File > Export** does not receive Table Fixer's header associations.

The panel exports all pages using Adobe PDF print export, then repairs table tags. It does not provide an Interactive PDF or selected-page export workflow.

## Some table tags may be unchanged

The plugin reports a warning when it cannot find a table in the exported PDF or when the exported rows, columns, or merged cells do not match the document. That table's tags are not repaired.

A PDF may still be saved when some table repairs are skipped. Read the warnings before using or sharing it.

Tables that are not on a page are excluded from repair. Tables also need to be present in the PDF tag structure. Review the Articles panel and export inclusion settings if a table is missing.

## Check headers after structural edits

Adding or removing rows or columns can invalidate earlier header choices. If the panel reports that the table has changed, review the headers and labeled cells again before exporting.

Selecting **One header** or **Two headers** replaces custom header choices and links for that table.

## Merged cells

Merged cells are included in the preview and export matching. InDesign may refuse to convert the first rows into its built-in header rows when cells are merged. The panel reports this and can still mark headers during its PDF repair step when the exported table matches.

## Large table previews

The preview initially shows up to 50 rows. Load more rows to inspect additional content. Keyboard selection of all cells applies only to the rows shown.

While choosing labeled cells, selecting a column letter with the pointer includes the entire column, including rows not yet shown.

## Screen reader output varies

The screen reader preview shows text based on your chosen header relationships. It does not establish how a specific PDF reader and screen reader will announce the exported table.

Table Fixer writes header relationships according to the PDF specification. It does not add screen reader-specific workarounds.

## Other accessibility work remains

Table Fixer repairs table header tags and associations. It does not repair all document reading order, headings, alternative text, form fields, color contrast, PDF title settings, or page tab order.

Review the final PDF for these and other document-specific requirements.

## Temporary files

Export creates a temporary PDF containing your document content on your computer before writing the repaired PDF to your chosen location. The plugin attempts to remove the temporary file afterward. An interruption or cleanup failure may leave it behind.
