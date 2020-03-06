This is only required if you want to modify any of the `.hx` sources.

### Install dependencies

	haxelib git hxparse https://github.com/Simn/hxparse development src
	haxelib git hxtemplo https://github.com/Simn/hxtemplo master src
	haxelib install run.hxml

### Compile run.n:

	haxe run.hxml

### Test your changes

	haxelib dev dox [dox-directory]

This will use the dox version from the specified directory for all `haxelib run dox` executions. To reverse this configuration, run `haxelib dev dox`.