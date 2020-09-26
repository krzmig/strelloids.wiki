### Version 2020.9.26

**Features:**

- Markdown checklist support. [See more](Modules-%7C-Markdown-%7C-Checklist).
- Markdown table support. [See more](Modules-%7C-Markdown-%7C-Table).
- Expand/Collapse all list on the board.
- Auto collapse empty lists.
- Import/export plugin settings.
- Split popup settings into tabs.

**Bugfixs:**

- Add missing Favion in setting page.
- Other small code fixes.

**Code improvement:**
 
- Split "content scripts" into separated files.
- Own translation system. 

---

### Version 2019.10.23

**Bugfixs:**

- Missing scrum icons on firefox.
- Fixing stretching collapsed list.

---

### Version 2019.8.18.1

**Bugfixs:**

- No cache cleaning after disable colored lists.
- Color inputs didn't save value and didn't change color on reset.

---

### Version 2019.8.18

- Added module to allow use Tab key inside card description and comments.
- Added possibility to define own color schemes for module "Colored lists"
- Added link to global settings in popup.
- Rebuilt options page.
- Optimized module "Colored lists".
- Expanded view of your cards (click profile icon and select "cards") to full width.
- Fixed matches text like "1.0.0" as scrum times.

---

### Version 2019.6.13

- Fixed missing toggled labels on cards
- Fixed vertical position of inputs for custom tags

---

### Version 2019.3.10

- Added module for card prioritization.
- Added GUI in card edit for modules: Custom tags, Card prioritization, Scrum Times.
- Added possibility to scroll board in default view mode without holding shift key.
- Added global options to change scrum label colors.
- Added global options to change scrum sequence buttons in GUI card edit.
- Added setting which allow to hide scrum labels based on their type.
- Changed custom tags color algorithm to more "random".
- Fixed assigning single "?" in brackets into Team 2 in scrum times.
- Mucho code improvements.

---

### Version 2019.2.21

- Moved board settings into browser popup, which can be opened by clicking in extension icon.
- Added options page, with some global settings of the extension.
- Added toggle visibility button into left top corner of the list instead of position inside Trello list menu.
- Added new module for using cards as separator on list.
- Merged display mode options, into one select.
- Added some help messages for popup board options.
- Improvement in overall CSS styles.
- Replaced UTF-8 icons for scrum points (didn't appear on some versions) into SVG images.
- Fixed scrum sum points rounding for some values (like: 0.6000000000000001).