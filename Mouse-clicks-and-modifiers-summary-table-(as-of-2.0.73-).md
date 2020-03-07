This summarizes in one place all that was elaborated in

- [https://github.com/aaFn/Bookmark-search-plus-2/issues/3](https://github.com/aaFn/Bookmark-search-plus-2/issues/3)
- [https://github.com/aaFn/Bookmark-search-plus-2/issues/44](https://github.com/aaFn/Bookmark-search-plus-2/issues/44)
- and [https://github.com/aaFn/Bookmark-search-plus-2/issues/66](https://github.com/aaFn/Bookmark-search-plus-2/issues/66)

and which is now active since 2.0.42, modified in 2.0.46 and then in 2.0.73, when click on bookmarks items (not folders nor separators).

### Legend
* **select**: means that the cursor is set on the item, and any key action will go to it (like Del for item delete, Enter to activate the default action which is open the bookmark in current tab, arrow up or arrow down for moving the cursor by one ...) as long as it keeps the keyboard focus.
  * When the selected item is in the search pane, there is no move / show in the bookmark pane.
* **show**: means that the original item will be made visible in the bookmark pane, by opening necessary folders and scrolling it into view.

### Left click

<table>
  <tr>
    <th></td>
    <th colspan="2"><i>Bookmark pane</i></td>
    <th colspan="2"><i>Result pane in simple mode</i></td>
    <th colspan="2"><i>Result pane in advanced mode</i></td>
  </tr>
  <tr>
    <th><i>Key modifier</i></td>
    <th><i>Blank</i></td>
    <th><i>Image or text</i></td>
    <th><i>Blank</i></td>
    <th><i>Image or text</i></td>
    <th><i>Blank</i></td>
    <th><i>Image or text</i></td>
  </tr>
  <tr>
    <td><b>None</b></td>
    <td align="center">select</td>
    <td align="center">select + open in cur tab (*)</td>
    <td colspan="2" align="center">select + show</td>
    <td align="center">select + show</td>
    <td align="center">select + open in cur tab</td>
  </tr>
  <tr>
    <td><b>Shift</b></td>
    <td align="center">select</td>
    <td align="center">select + open in new window (*)</td>
    <td colspan="2" align="center">select</td>
    <td align="center">select</td>
    <td align="center">select + open in new window</td>
  </tr>
  <tr>
    <td><b>Ctrl</b></td>
    <td align="center">select</td>
    <td align="center">select + open in new tab (*)</td>
    <td colspan="2" align="center">select</td>
    <td align="center">select</td>
    <td align="center">select + open in new tab</td>
  </tr>
  <tr>
    <td><b>Alt</b></td>
    <td colspan="2" align="center">select + open in cur tab (*)</td>
    <td colspan="2" align="center">select + open in cur tab</td>
    <td colspan="2" align="center">select + open in cur tab</td>
  </tr>
</table>

<i>(*) If the object is a folder, that switches the Folder between open / closed instead</i>

### Middle click

<table>
  <tr>
    <th></td>
    <th colspan="2"><i>Bookmark pane</i></td>
    <th colspan="2"><i>Result pane in simple mode</i></td>
    <th colspan="2"><i>Result pane in advanced mode</i></td>
  </tr>
  <tr>
    <th><i>Key modifier</i></td>
    <th><i>Blank</i></td>
    <th><i>Image or text</i></td>
    <th><i>Blank</i></td>
    <th><i>Image or text</i></td>
    <th><i>Blank</i></td>
    <th><i>Image or text</i></td>
  </tr>
  <tr>
    <td><b>None</b></td>
    <td colspan="2" align="center">select(*) + open in new tab</td>
    <td colspan="2" align="center">select(*) + open in new tab</td>
    <td colspan="2" align="center">select(*) + open in new tab</td>
  </tr>
  <tr>
    <td><b>Shift</b></td>
    <td colspan="2" align="center">same(**)</td>
    <td colspan="2" align="center">same(**)</td>
    <td colspan="2" align="center">same(**)</td>
  </tr>
  <tr>
    <td><b>Ctrl</b></td>
    <td colspan="2" align="center">same</td>
    <td colspan="2" align="center">same</td>
    <td colspan="2" align="center">same</td>
  </tr>
  <tr>
    <td><b>Alt</b></td>
    <td colspan="2" align="center">same</td>
    <td colspan="2" align="center">same</td>
    <td colspan="2" align="center">same</td>
  </tr>
</table>

<i>(*) Since 2.0.46</i>

<i>(**) Actually, shift+right click shows the FF default right click context menu without any modification by any add-on or javascript .. Could not find a way to prevent it so far, this appears to be a feature of FF to avoid add-ons completely obscuring / preventing access to FF native functions, as a safety measure</i>

### Right click

<table>
  <tr>
    <th></td>
    <th colspan="2"><i>Bookmark pane</i></td>
    <th colspan="2"><i>Result pane in simple mode</i></td>
    <th colspan="2"><i>Result pane in advanced mode</i></td>
  </tr>
  <tr>
    <th><i>Key modifier</i></td>
    <th><i>Blank</i></td>
    <th><i>Image or text</i></td>
    <th><i>Blank</i></td>
    <th><i>Image or text</i></td>
    <th><i>Blank</i></td>
    <th><i>Image or text</i></td>
  </tr>
  <tr>
    <td><b>None</b></td>
    <td colspan="2" align="center">select(*) + context menu</td>
    <td colspan="2" align="center">select(*) + context menu</td>
    <td colspan="2" align="center">select(*) + context menu</td>
  </tr>
  <tr>
    <td><b>Shift</b></td>
    <td colspan="2" align="center">same</td>
    <td colspan="2" align="center">same</td>
    <td colspan="2" align="center">same</td>
  </tr>
  <tr>
    <td><b>Ctrl</b></td>
    <td colspan="2" align="center">same</td>
    <td colspan="2" align="center">same</td>
    <td colspan="2" align="center">same</td>
  </tr>
  <tr>
    <td><b>Alt</b></td>
    <td colspan="2" align="center">same</td>
    <td colspan="2" align="center">same</td>
    <td colspan="2" align="center">same</td>
  </tr>
</table>

<i>(*) Since 2.0.46</i>