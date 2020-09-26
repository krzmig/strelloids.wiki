Markdown checklist module allow you to create checklist in markdown style.

List can be created in card description or comments.

### Settings

Module can be enabled in whole plugin settings in tab "Global Settings".

![Options page](img/markdown_checklist/options.png)

### Examples

To do list like this:

![Preview](img/markdown_checklist/preview.png)

	
You need to make list and then type `[ ]` for not done tasks and `[x]` for did ones.

```markdown
- [x] task done!
	- [x] sub-task done
- [ ] task not done...
	- [x] another sub-task done
```

This one will **not** works, because standard list is needed:

```markdown
[x] no checkbox, list is needed
``` 

### Nested list
To easier make nested list you can use module: [Tab key support](Modules-|-Tab-key-support)  