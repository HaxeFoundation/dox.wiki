Dox has several command line arguments and prints its usage options by running `haxelib run dox` without any arguments.

| Argument | description |
|---|---|
| `-o`, `--output-path` | Set the output path for generated pages |
| `-i`, `--input-path` | Set the xml input path (file names correspond to platform names) |
| `-t`, `--template-path` | Add template directory |
| `-res`, `--resource-path` | Add a resource directory whose contents are copied to the output directory |
| `-in`, `--include` | Add a path include filter |
| `-ex`, `--exclude` | Add a path exclude filter |
| `--title` | Set the page main title |
| `--toplevel-package` | Set the package which serves as top-level |
| `--no-markdown` | Disables the markdown rendering |
| `-theme` | Set the theme name or path |
| `-D`, `--define` | Defines key = value |

### Default theme settings

The `default` theme has some settings/defines:

| Define | description |
|---|---|
| `-D version` | Sets the version of the documentation |
| `-D source-path` | Sets the view-source button path, example: `https://github.com/HaxeFoundation/haxe/blob/development/std/` |
| `-D themeColor` | sets the background color of header/footer - default value 0xFAFAFA |
| `-D textColor` | sets the text color of header/footer  - defaults to a contrasting color to the themeColor |
| `-D website` | url to website for logo and footer. defaults to the root path in some cases |
| `-D logo` | path to image. if not provided no logo is shown |
| `-D description` | A paragraph at the landing page / toplevel package view |

Using these settings allows to style the API documentation very easily. Check out the [[Default theme examples]].
