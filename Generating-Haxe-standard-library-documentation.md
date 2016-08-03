
	haxelib install hxcpp
	haxelib install hxjava
	haxelib install hxcs

	haxelib dev dox .

	// Compile dox's run.n
	haxe run.hxml
	
	// Generate .xml files of Haxe standard library
	haxe gen.hxml
	
	// Generate documentation
	haxe std.hxml
