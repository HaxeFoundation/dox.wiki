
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

Dox supports github-flavored markdown using haxe-markdown (https://github.com/dpeek/haxe-markdown) in these text blocks. Check out https://help.github.com/articles/github-flavored-markdown for details on the supported markdown format. There is also limited support for Javadoc-style `@param` annotations. This markdown rendering can be disabled with `--no-markdown`.

---

Continue reading: [[Generating documentation XML files using Haxe]]
