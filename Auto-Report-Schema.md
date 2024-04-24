## Config File

Opt-in to auto-reporting by creating a `<modid>/neruina/auto_report.json` file in your `data` folder.

## Fields
| Field | Type | Description |
| --- | --- | --- |
| `modid` | mandatory | The modid of the mod you want to be associated with `repo` |
| `repo` | mandatory | Defined by `Owner/Name` (**NOT A URL**) and is the repo where you want the automatic reports to go |
| `title` | optional | Title of the created issues. See [Issue Title](#issue-title) |
| `body` | optional | Body of the issue report. See [Body Title](#issue-body) |

Unfortunately labels and assignees cannot be added as github's api requires the issue creator to have write permissions to the repository. I recommend using https://github.com/marketplace/actions/regex-issue-labeler to automatically label the generated issues.

### Issue Title
Default:
```
[Neruina]: Ticking Exception Auto Report (<type>: <name>)
```
Accepts:
| Parameter | Replacement | Modifiable |
| --- | --- | --- |
| `<date>` | The current date in `Month. Day, Year` format | `false` |
| `<time>` | The current time in `hour:minute:second a.m./p.m.` format | `false` |
| `<modid>` | The modid | `true` |
| `<type>` | The cause of the ticking exception. One of `Entity`, `BlockEntity`, `BlockState`, `ItemStack` or `Unknown` | `true` |
| `<name>` | The name of the errored object | `true` |
| `<modloader>` | The mod loader being used | `true` |
| `<modversion>` | The version of the mod specified with the `modid` entry | `false` |
| `<mcversion>` | The Minecraft version | `false` |

The modifiable parameters can be modified in the following ways:
```
<Parameter> -> Captilised replacement
<PARAMETER> -> SCREAMING CASE REPLACEMENT
```

### Issue Body
Default:
```
### Automatic Report Created by **NeruinaAutoReporter**
Neruina detected a ticking exception in "<modid>" (<type>: <name>)
            
Generated Report:
<report>
```
Accepts:

All of `Issue Title` and 
| Parameter | Replacement | Modifiable |
| --- | --- | --- |
| `<report>` | The generated report | `false` |

## Example:
```json
{
  "modid": "neruina",
  "repo": "Bawnorton/NeruinaAutoReports",
  "body": "<report>",
  "title": "<modid> - <date>"
}
```