(as of 2.0.133)

This summarizes in one place all that was elaborated in

- [https://github.com/aaFn/Bookmark-search-plus-2/issues/3](https://github.com/aaFn/Bookmark-search-plus-2/issues/3)
- [https://github.com/aaFn/Bookmark-search-plus-2/issues/44](https://github.com/aaFn/Bookmark-search-plus-2/issues/44)
- [https://github.com/aaFn/Bookmark-search-plus-2/issues/66](https://github.com/aaFn/Bookmark-search-plus-2/issues/66)
- [https://github.com/aaFn/Bookmark-search-plus-2/issues/136](https://github.com/aaFn/Bookmark-search-plus-2/issues/136)
- [https://github.com/aaFn/Bookmark-search-plus-2/issues/284](https://github.com/aaFn/Bookmark-search-plus-2/issues/284)
- [https://github.com/aaFn/Bookmark-search-plus-2/issues/320](https://github.com/aaFn/Bookmark-search-plus-2/issues/320)

and which is now active since 2.0.42, modified in 2.0.46, 2.0.73, 2.0.76, 2.0.133, 2.0.119 when clicking on bookmark items, folders and separators, or when drag & drop.

### Legend
* **select**: means that the cursor is set on the item, and any key action will go to it (like Del for item delete, Enter to activate the default action which is open the bookmark in current tab, arrow up or arrow down for moving the cursor by one ...) as long as it keeps the keyboard focus.
  * When the selected item is in the search pane, there is no move / show in the bookmark pane.
* **show**: means that the original item will be made visible in the bookmark pane, by opening necessary folders and scrolling it into view.

### Left click

<table>
  <tr>
    <th rowspan="2"><i>Key modifier</i></th>
    <th colspan="2"><i>Bookmark pane</i></th>
    <th colspan="2"><i>Result pane in simple mode</i></th>
    <th colspan="2"><i>Result pane in advanced mode</i></th>
  </tr>
  <tr>
    <th><i>Blank</i></th>
    <th><i>Image or text</i></th>
    <th><i>Blank</i></th>
    <th><i>Image or text</i></th>
    <th><i>Blank</i></th>
    <th><i>Image or text</i></th>
  </tr>
  <tr>
    <td><b>None</b></td>
    <td align="center">select</td>
    <td align="center">select + open in cur tab (*)(***)</td>
    <td colspan="2" align="center">select + show</td>
    <td align="center">select + show</td>
    <td align="center">select + open in cur tab (***)</td>
  </tr>
  <tr>
    <td><b>Shift</b></td>
    <td align="center">select</td>
    <td align="center">select + open in new window (*)(**)</td>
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

<i>(\*) If the object is a folder, this switches between open / closed instead</i>
<br>
<i>(\*\*) If the object is a folder, and the "Only 1 open folder at a time .." option is set, this forces sibbling folders to stay open and to ignore the option (since 2.0.119)</i>
<br>
<i>(\*\*\*) If BSP2 is running in a tab, "open in cur tab" is not acted, except when forced with Alt, to avoid losing the BSP2 page (since 2.0.87)</i>

### Middle click

<table>
  <tr>
    <th rowspan="2"><i>Key modifier</i></th>
    <th colspan="2"><i>Bookmark pane</i></th>
    <th colspan="2"><i>Result pane in simple mode</i></th>
    <th colspan="2"><i>Result pane in advanced mode</i></th>
  </tr>
  <tr>
    <th><i>Blank</i></th>
    <th><i>Image or text</i></th>
    <th><i>Blank</i></th>
    <th><i>Image or text</i></th>
    <th><i>Blank</i></th>
    <th><i>Image or text</i></th>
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

<i>(\*) Since 2.0.46</i>
<br>
<i>(\*\*) Actually, shift+right click shows the FF default right click context menu, this cannot be modified by any add-on or javascript .. Could not find a way to prevent it so far, this appears to be a feature of FF to avoid add-ons completely obscuring / preventing access to FF native functions, as a safety measure</i>

### Middle click on the magnifier glass button (left of search box)

Cycle displayed search results through Show all / Show folders only / Show bookmarks only

### Right click

<table>
  <tr>
    <th rowspan="2"><i>Key modifier</i></th>
    <th colspan="2"><i>Bookmark pane</i></th>
    <th colspan="2"><i>Result pane in simple mode</i></th>
    <th colspan="2"><i>Result pane in advanced mode</i></th>
  </tr>
  <tr>
    <th><i>Blank</i></th>
    <th><i>Image or text</i></th>
    <th><i>Blank</i></th>
    <th><i>Image or text</i></th>
    <th><i>Blank</i></th>
    <th><i>Image or text</i></th>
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

<i>(\*) Since 2.0.46</i>

### On drop (drag & drop)

<table>
  <tr>
    <th rowspan="2"><i>Key modifier</i></th>
    <th colspan="2"><i>Bookmark pane</i></th>
  </tr>
  <tr>
    <th><i>Move inside pane</i></th>
    <th><i>Drag from outside of pane</i></th>
  </tr>
  <tr>
    <td><b>None</b></td>
    <td rowspan="2" align="center">Move bookmark item</td>
    <td rowspan="3" align="center">Create new bookmark</td>
  </tr>
  <tr>
    <td><b>Shift</b></td>
  </tr>
  <tr>
    <td><b>Ctrl</b></td>
    <td align="center">Copy bookmark item</td>
  </tr>
  <tr>
    <td><b>Alt</b></td>
    <td align="center">Move bookmark item</td>
    <td align="center">Create new bookmark + open Property window for edit (*)</td>
  </tr>
</table>

<i>(\*) Since 2.0.76</i>

### On Context menu actions

<table>
  <tr>
    <th rowspan="2"><i>Key modifier</i></th>
    <th colspan="3"><i>Bookmark pane context menu</i></th>
  </tr>
  <tr>
    <th><i>Bookmark Tab Here</i></th>
    <th><i>Open All in Tabs</i></th>
    <th><i>New Bookmark<br>New Folder<br>New Separator</i></th>
  </tr>
  <tr>
    <td><b>None</b></td>
    <td align="center">Create bookmark</td>
    <td align="center">Open all bookmarks inside the folder in new tabs in same window</td>
    <td align="center">Create desired bookmark item</td>
  </tr>
  <tr>
    <td><b>Shift</b></td>
    <td align="center">When on a folder, create bookmark <i>before</i> the folder and not inside (**)</td>
    <td align="center">Open all bookmarks inside the folder in new tabs in a new window</td>
    <td align="center">When on a folder, create desired bookmark item <i>before</i> the folder and not inside (**)</td>
  </tr>
  <tr>
    <td><b>Ctrl</b></td>
    <td align="center">Create bookmark + open Property window for edit (*)</td>
    <td align="center">like <i>None</i></td>
    <td align="center">like <i>None</i></td>
  </tr>
  <tr>
    <td><b>Alt</b></td>
    <td colspan="3" align="center">n/a (close context menu)</td>
  </tr>
</table>

<i>(\*) Since 2.0.98</i>
<br>
<i>(\*\*) Since 2.0.133</i>