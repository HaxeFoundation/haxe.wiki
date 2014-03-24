Overview of modes
========

Default
-------

This mode is the default completion mode which is typically triggered on `obj.` where it returns a list of available fields, and `call(` where it returns a list of types representing the available overload types.

Output for fields:

```
<list>
	<i k="[kind]" t="[type]" p="[position]">[name]</i>
</list>
```

Output for call types:

```
<list>
	<type>[type]</type>
</list>
```


Position
-------

This mode is requested with `--display file@pos@position` where `pos` has to be at the end of an identifier (either `obj` or `obj.field`). It returns the position where the referenced field or local variable is defined.

Output:

```
<list>
	<pos>[position]</pos>
</list>
```

Usage
-------

This mode is requested with `--display file@pos@usage` where `pos` has to be at the end of an identfier (either `obj` or `obj.field`). It returns a list of positions where the field or local variable is referenced.

TODO: Request on field declarations

Output:

```
<list>
	<pos>[position]</pos>
</list>
```


Toplevel
-------

This mode is requested with `--display file@pos@toplevel` where `pos` is the current cursor position in the IDE. The compiler finds the last block-element place just before that position and collects all available identifiers.

Output:

```
<list>
	<i k="[kind]" t="[type]" p="[position]" ?tp="[type path]">[name]</i>
</list>
```

Attribute name conventions
========

1. `k` = kind. For fields this can be `member` or `static`, for toplevel it can also be `local`, `enum`, `global`, `type` or `package`.
2. `t` = type. For fields it is the type of the field, for toplevel it is the type of the identifier if applicable (types and packages don't have a type).
3. `p` = position. For fields it is the position of the field, for toplevel it is the position of the variable (for local), the field (for member, static, enum and global) or the type (for type). Packages do not have a position.
4. `tp` = type path. This is only defined for toplevel global and type where it's the path to the type.

I'm omitting `d` = doc because I think that would be a big overhead to have it part of individual completion requests. We should maybe have that as a distinct completion mode?

_NC note : we're just talking about printing text. While documentation occupy a big part of the output, it's not an overhead CPU/Memory wise_