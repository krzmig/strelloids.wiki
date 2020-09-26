Tabulator key support module allow you to use tabulation inside card description or inside comments.

With tabulation, you can create eg. nested lists which are default supported by trello. 

### Settings

Module can be enabled in plugin settings in tab "Global Settings".

![Options page](img/tab_support/options.png)

### Example

Preview of nested lists:

![Preview](img/tab_support/preview.png)

Code of those lists:

```markdown
1. Board I
	1. List 1
	2. List 2
		1. Card A

---

- Board II
	- List 3
	- List 4
		- Card B 
```

_Protip:_ If you didn't know about this: `---` - makes a horizontal line.