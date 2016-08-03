Overview
--------

Generating documentation is a three-step process:

1. Document types and fields in the .hx files by annotating them with block comments.
2. Compile the application or library using the Haxe compiler with appropriate parameters to generate .xml information.
3. Invoke Dox an point it to the .xml files generated in step 2.

We will expand on each of these steps in this tutorial.

1. Documenting source code
-------------------

A typical source code documentation may look like this:

```haxe
/**
    This class serves as a documentation example.
**/
class YourClass {
    /**
        This field also serves as a documentation example.

        It also uses parameter `s`.
    **/
    public function doSomething(s:String):Void { }
}
```

Both class `YourClass` and its field `doSomething` are preceded by a block comment which describes their purpose. Everything between the opening `/*` and closing `*/` is parsed as a string, which means it can contain anything.

Dox supports github-flavored markdown using haxe-markdown (https://github.com/dpeek/haxe-markdown) in these text blocks. Check out https://help.github.com/articles/github-flavored-markdown for details on the supported markdown format. There is also limited support for Javadoc-style `@param` annotations.

2. Generating documentation XML files using Haxe
-------------------------

Given a documented Haxe project or library, the next step is to generate documentation XML files using Haxe. This is done by using the `-xml outputFile` Haxe command, which works like a regular Haxe target but generates XML content instead of any real code output.

This command is complemented by the `-D doc-gen` compiler switch, which tells the compiler to process documentation information. It also often makes sense to add `--no-output` because we do not want to generate any actual output. However, we still have to provide a target command such as `-neko dummy.n` so the Haxe compiler knows which target we are generating documentation for.

When generating documentation for a library, it is often necessary to tell the Haxe compiler which classes to process in absence of a main-method. This can be achieved by listing classes directly on the command line such as `haxe ... YourClass pack.YourOtherClass`. If a full package content should be included, the `--macro include('your.pack')` argument can be used.

If the library can be used on multiple Haxe targets with subtle differences (such as a `#if` conditional compilation making certain methods (un)available), one XML per target should be generated. Dox then merges these XMLs and displays "Available on target" messages accordingly.

A typical HXML file to generate documentation may look like this:

```
-cp src
-D doc-gen
--macro include('pack')
--no-output
--each

--next
-xml bin/neko.xml
-neko dummy.n

--next
-xml bin/flash.xml
-swf dummy.swf
```

3. Generating HTML documentation using Dox
----------------

With the XML files in place, everything is ready for the Dox invocation. For this we have to tell it two main things:

1. Where to find the XMLs by using the `-i path` argument.
2. Where to output documentation to using the `-o path` argument.

Assuming our XML files from step 2 ended up in `bin` and we want to generate our output to `bin/pages`, the command would be `haxelib run dox -i bin -o bin/pages`.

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

The `default` theme has some settings/defines:

| Define | description |
|---|---|
| `-D version` | Sets the version of the documentation |
| `-D source-path` | Sets the view-source button path, example: `https://github.com/HaxeFoundation/haxe/blob/development/std/` |
| `themeColor` | sets the background color of header/footer - default value 0xFAFAFA |
| `textColor` | sets the text color of header/footer  - defaults to a contrasting color to the themeColor |
| `website` | url to website for logo and footer. defaults to the root path in some cases |
| `logo` | path to image. if not provided no logo is shown |
| `description` | A paragraph at the landing page / toplevel package view |
