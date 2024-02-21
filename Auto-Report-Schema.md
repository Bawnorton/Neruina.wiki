Opt-in to auto-reporting by creating a `neruina/auto_report.json` file in your `data` folder.

| Field | Type | Description |
| --- | --- | --- |
| `modid` | mandatory | The modid of the mod you want to be associated with `repo` |
| `repo` | mandatory | Defined by `Owner/Name` (**NOT A URL**) and is the repo where you want the automatic reports to go |
| `title` | optional | Title of the created issues. See [Issue Title]() |
| `body` | optional | Body of the issue report. See [Body Title]() |
| `labels` | optional | List of labels to assign to the issue. <br>Default: `["bug", "auto-report"]` |
| `assignees` | optional | List of usernames for who to assign to the issue. <br>Default: `[]` |