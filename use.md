# Use Table Fixer

## Choose a table

1. Open your document in InDesign.
2. Open **Table Fixer** from the **Plug-Ins** menu.
3. Choose a table from the **Table** menu. Each entry gives its table number and page.

You can also use **Previous** and **Next** to move between tables. Select **Refresh** to find tables again after changes to your document.

The panel shows a spreadsheet-style preview. Selecting cells in the preview also selects them in InDesign when possible. Selecting cells in InDesign updates the preview.

## Set up a simple table

Choose the pattern that fits your table:

| Control | Result |
| --- | --- |
| **One header** | Marks the first row as column headers |
| **Two headers** | Marks the first row as column headers and the first column as row headers. An empty corner cell remains a data cell |

These controls replace the current table's header choices and custom links. Set the pattern before making custom choices. Use **Undo** immediately if you applied the wrong pattern.

## Mark individual headers

1. Select the cells you want to mark.
2. Select **Make column header** or **Make row header**.
3. Review the result in the preview.

To select several cells, drag across them or hold Shift while selecting another cell. Select a row number or column letter to select a whole row or column. [Keyboard controls](keyboard.md) are also available.

When all selected cells already have the chosen header type, the button changes to **Remove column header** or **Remove row header**. Activate it to turn those cells back into data cells.

## Choose which cells a header labels

Use this for irregular tables or whenever a header needs to label a specific group of cells.

1. Select one header cell. If needed, mark it as a row or column header first.
2. Select **Choose labeled cells**.
3. Select the cells that the header labels. You can select individual cells, drag across a group, or select a row number or column letter.
4. Review the chosen cells. Selecting an already chosen cell removes it. Selecting a group removes the header from that group only when every cell in the group is already chosen.
5. Select **Done** to apply your choices, or **Cancel** to leave them unchanged.

Load additional rows with the **Show more rows** control when needed. Its label includes the number of rows to load. While choosing labeled cells, selecting a column letter applies to the whole column, including rows not yet shown.

### Grouped headers

You can choose other headers as labeled cells to place them under a parent header.

For example, in a balance sheet:

1. Make **Assets**, **Current Assets**, and **Cash** row headers.
2. Select **Assets**, choose **Choose labeled cells**, and choose **Current Assets**. Select **Done**.
3. Select **Current Assets**, choose **Choose labeled cells**, and choose **Cash**. Select **Done**.
4. Select the Cash value and review its headers in the **Screen reader preview**.

If the value is associated with the **2025** column header and the **Cash** row header, the preview can show the chain: "2025, Assets, Current Assets, Cash, 14,500".

A header cannot label itself or create a loop in a chain of parent headers.

## Review the screen reader preview

Select a cell to read its header text followed by its content in **Screen reader preview**. The panel also identifies the cell and its header relationships.

This is a text preview based on your choices. Actual announcements depend on the PDF reader and screen reader. Check the exported PDF with your intended tools.

## Save or undo changes

Table Fixer stores your header choices in the InDesign document. Save the document to keep them.

**Undo** reverses the most recent Table Fixer change when it is still the document's latest undoable action.

**Reset table** removes Table Fixer's saved header choices and attempts to restore the table's original InDesign header-row count. It does not restore edited text, deleted rows, or other document changes.

## Export your PDF

**Use Export accessible PDF in the Table Fixer panel.** InDesign's regular **File > Export** does not apply the Table Fixer repair step.

1. Finish choosing labeled cells by selecting **Done** or **Cancel**.
2. Save your InDesign document.
3. Check that the tables are on document pages and included in the tagged export. If you use the Articles panel for tagged PDF reading order, include each table's text frame in an article included in the export.
4. Select **Export accessible PDF**.
5. Choose a name and location for the PDF.
6. Review the completion message and any table warnings.
7. Select **Open PDF** to inspect the saved file.

The panel exports the document, then repairs table tags for tables with header choices that it can match in the PDF. It adds header-cell tags, row or column scope, header IDs, and cell-to-header associations.

The export uses Adobe PDF print export settings. It temporarily enables tags, exports all pages as individual pages rather than spreads, and turns off opening the initial export. It then restores those settings.

A saved PDF can still contain warnings about tables whose tags were not changed. Review those warnings and the [known limitations](limitations.md) before sharing the PDF.
