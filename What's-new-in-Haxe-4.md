# New function type syntax

We're introducing the new syntax for specifying function types, now with clear separation of arguments from the return type and with support for argument names, which is very helpful for code self-documenting and better IDE support.

Example:

```haxe
// no arguments
() -> Void

// single argument
(name:String) -> Void

// multiple (also, optional) arguments
(name:String, ?age:Int) -> Void

// unnamed arguments
(Int, String) -> Bool

// mixed arguments, why not
(a:Int, ?String) -> Void
```

- [HXP-0003](https://github.com/HaxeFoundation/haxe-evolution/blob/master/proposals/0003-new-function-type.md#new-function-type-syntax)
- [Discussion](https://github.com/HaxeFoundation/haxe-evolution/pull/23)

Note that the old syntax is still supported, but the new one is preferable.

# Arrow function syntax

Haxe now finally has the long-awaited arrow function syntax (a.k.a. short lambdas)! This is useful for code that has a lot of "short-and-sweet" callback functions, especially for the code written in the functional paradigm or the code that has to deal with asynchronous operations.

Example:

```haxe
// no arguments
() -> trace("Haxe is great!")
// equivalent for `function() trace("Haxe is great!")`

// multiple arguments
(a, b) -> a + b
// equivalent for `function(a, b) return a + b;`

// explicit typing
(a:Float, b:Int) -> a + b
// equivalent for `function(a:Float, b:Int) return a + b;`
```

- [HXP-0002](https://github.com/HaxeFoundation/haxe-evolution/blob/master/proposals/0002-arrow-functions.md#arrow-functions)
- [Discussion](https://github.com/HaxeFoundation/haxe-evolution/pull/8)

# Null-safety (experimental opt-in)

```haxe
@:nullSafety
class Main {
	static var a:Array<Int>; // Null safety: Field "a" is not nullable thus should have an initial value.
	
	@:nullSafety(Off)
	static var b:Array<Int>;

	static function main() {}
}
```

Or in HXML:

```hxml
--macro nullSafety('package.to.null.check')
```

# Final 

## fields and locals

```haxe
final a = 5
```
(can't be mutated)

## Final functions

```haxe
final public function foo() { }
```
(can't be overridden)

## Final classes / interfaces without `@:`

```haxe
final class Foo {}
final interface Bar {}
```
(can't be extended)

# Unicode

```haxe
"人".length == 1
```

# Eval

Haxe built-in interpreter was rewritten from scratch and now is known as [Eval](https://haxe.org/blog/eval/). It is much faster and robust than the old one, meaning that macro and script execution just got faster!

Besides speed, the `eval` target has support for interactive debugging, currently available in our [VSCode Haxe extension](https://github.com/vshaxe/vshaxe/wiki/Debugging).

# HashLink

Haxe 4 goes with [HashLink](https://hashlink.haxe.org/) - the new high-performance run-time developed specifically for Haxe, featuring bytecode+JIT and C output, simple C interop and access to low-level numeric types and pointers.

# JVM

Java Virtual Machine (JVM) is added as new Haxe compiler target. Generate JVM byte code directly from Haxe bypassing Java compilation step by adding `-D jvm` to your project targeting Java. The compilation time is much faster due to the skipped Java step.

# Call-site inlining

It's now possible to inline function calls and inlineable class instantiations by specifying `inline` keyword before call/new expression:

```haxe
inline f()
inline new Obj()
```

- [HXP-0009](https://github.com/HaxeFoundation/haxe-evolution/blob/master/proposals/0009-inline-calls.md#inlining-functions-at-call-location)
- [Discussion](https://github.com/HaxeFoundation/haxe-evolution/pull/45)

# Key-value iterators

The `for` loop syntax now supports iteration over key+value pairs with a new syntax:

```haxe
for (key => value in collection) {}
```

User-defined structures can support this by conforming to the new [KeyValueIterable](https://api.haxe.org/v/development/KeyValueIterable.html) protocol.

- [HXP-0005](https://github.com/HaxeFoundation/haxe-evolution/blob/master/proposals/0005-key-value-iter.md#key--value-iteration-syntax)
- [Discussion](https://github.com/HaxeFoundation/haxe-evolution/pull/37)

# Inline Markup

```haxe
var a = <hi/>;
``` 
This will be available for macro processing as `@:markup "<hi/>"`.
Markup strings are supposed to be parsed with a custom parser.

Simple example to convert inline markup to a string with a macro function:

```haxe
class Test {
  static function main() {
    var dom = jsx(<hi/>);
    trace(dom);
  }
  static macro function jsx(expr) {
    return switch expr.expr {
      case EMeta({name: ":markup"}, {expr: EConst(CString(s))}):
      	macro $v{"XML MARKUP: " + s};
      case _:
        throw new haxe.macro.Expr.Error("not an xml literal", expr.pos);
    }
  }
}
```

- [HXP-0006](https://github.com/HaxeFoundation/haxe-evolution/blob/master/proposals/0006-inline-markup.md#inline-markup)
- [Discussion](https://github.com/HaxeFoundation/haxe-evolution/pull/26)

More complete examples of parsing JSX-like syntax:
 - in @ncannasse's DOMKit: https://github.com/ncannasse/domkit/blob/master/domkit/MarkupParser.hx
 - in @back2dos's tink_hxx: https://github.com/haxetink/tink_hxx/blob/master/src/tink/hxx/Parser.hx

# Syntax for optional fields in "full" anon structs notation

Optional fields in structure types defined in the "full" notation can now also be marked as such with `?`, just like in the short notation. Previously one had to use `@:optional` metadata which didn't look good and was error-prone.

```haxe
{ ?f:Int } // short notation
{ var ?f:Int; } // full notation
```

# Auto-"using" for types

It's now possible to enable [static extensions (a.k.a. `using`)](https://haxe.org/manual/lf-static-extension.html) for a type at that type's declaration place. This is particularly useful for adding additional methods for `enum` types, for example:

```haxe
@:using(Outcome.OutcomeTools)
enum Outcome<T> {
	Success(value:T);
	Failure(error:String);
}

class OutcomeTools {
	public static function sure<T>(outcome:Outcome<T>):T {
		switch outcome {
			case Success(value): return value;
			case Failure(error): throw error;
		}
	}
}
```

The static extension methods from `OutcomeTools` can then be used without adding explicit `using Outcome.OutcomeTools;` statement:

```haxe
class Main {
	static function main() {
		var outcome = load();
		outcome.sure();
	}
	static function load():Outcome<String> {
		return Success("Done!");
	}
}
```

# Enum values can be function argument default values

Allowed only for enum values without arguments ([related issue](https://github.com/HaxeFoundation/haxe/issues/4287)).

```haxe
function foo<T>(option:haxe.ds.Option<T> = None) {}
```

# Enum abstract without `@:`

```haxe
enum abstract E(T) {}
```

# Auto-numbering for enum abstracts

```haxe
enum abstract E(Int) {
  var A; // 0
  var B; // 1
}
```

```haxe
enum abstract E(String) {
  var A; // "A"
  var B; // "B"
}
```

# Abstract "resolved" field set support

Abstract types now support the "set" version of `@:op(a.b)` operator functions (aka "resolve")

```haxe
abstract DotAccess<T>(Map<String,T>) {
	public function new() {
		this = new Map();
	}

	@:op(a.b) function get(field:String):T {
		return this[field];
	}

	@:op(a.b) function set(field:String, value:T):T {
		return this[field] = value;
	}
}

...

var d = new DotAccess();
d.hello = 5;
trace(d.hello);
```

# Extern fields without `@:`

```haxe
extern inline function f(...) {}
```

# Removed `implements Dynamic`

Use custom abstracts if you need something like that.
Still available for extern classes.

# Added "type intersection" syntax

`A & B` (currently only for structures and type param constraints)

- [HXP-0004](https://github.com/HaxeFoundation/haxe-evolution/blob/master/proposals/0004-intersection-types.md#intersection-types)
- [Discussion](https://github.com/HaxeFoundation/haxe-evolution/pull/46)

# Custom property accessor is no longer supported.

Custom property accessors (using function names), which were deprecated 3.x releases have been removed.  Instead, use `set`, and `get` for property declarations.

Old-style (3.X era) example:
```haxe
class Test {
  
  @:isVar var myvar(get_var, set_var) : String = "Something";
  
  static function main() {
    trace (new Test().get_var());
  }
  
  public function new() {}
  
  public function get_var() : String { return myvar; }
  public function set_var(s:String) : String { return myvar = s;}
}
```

Change the property accessor types to `(set, get)`, and use the standard getter/setter names composed of the prefix `get_` or `set_` followed by the property name:
```haxe
class Test {
  
  @:isVar var myvar(get, set) : String = "Something";
  
  static function main() {
    trace (new Test().get_myvar());
  }
  
  public function new() {}
  
  public function get_myvar() : String { return myvar; }
  public function set_myvar(s:String) : String { return myvar = s; }
}
```

# Removed comma-separated type param constraints syntax

`C<T:(A,B)>` now should be `C<T:A&B>`

# Empty `Map` literals

```haxe
var map:Map<Int, String> = [];
```

# `haxe.ds.ReadOnlyArray`

```haxe
var a:haxe.ds.ReadOnlyArray<Int> = [1, 2, 3];
a.push(4); // haxe.ds.ReadOnlyArray<Int> has no field push
```

# Namespaced metadata

Metadata names now can have dots as identifier separators, allowing for more organized and clean metadata naming.

```haxe
@:prefix.name function() {...}
```

[Related issue](https://github.com/HaxeFoundation/haxe/issues/3959)

In future, we might use that feature to re-organize compiler metadata ([discussion](https://github.com/HaxeFoundation/haxe/issues/7772)).

# New IDE services protocol

more features, json-based, currently undocumented, implemented in haxe language server and used in vshaxe

https://github.com/vshaxe/vshaxe/wiki/What%27s-New-in-2.0.0

# Reworked command-line arguments and help message

[Related pull request](https://github.com/HaxeFoundation/haxe/pull/6862)

# Re-generated HTML externs

We updated our externs for Web APIs (`js.html`) to the latest definitions, fixing bugs and adding missing APIs.

# Removed @:fakeEnum

The `@:fakeEnum` meta on `extern enum` declaration was removed. In modern Haxe, `enum abstract` is a proper way to have enum-like behaviour for values that are not originally defined as Haxe enum.

```haxe
@:native("SomeClassWithStaticConsts")
@:fakeEnum(String)
extern enum SomeEnum {
  A;
  B;
}
```
should be changed to
```haxe
@:native("SomeClassWithStaticConsts")
extern enum abstract SomeEnum(String) {
  var A;
  var B;
}
```

The `@:fakeEnum` feature was used mostly in Flash extern, which were reworked to use enum abstract instead.

and 'Hatsune Miku' is a png now
<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/e648f3df-c2f0-4666-8f6f-835d6115042e" />

