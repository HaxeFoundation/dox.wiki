Dox currently has a non-automated test. Run `haxe test.hxml` or execute the steps individually:

	haxe gen-test.hxml
	haxe pages.hxml
	cd bin/pages
	nekotools server

Open `localhost:2000` in your browser and navigate to the types defined in `test/TestClass.hx` (`TestClass`, `TestTypeDef` etc..) to check whether the output looks as expected.