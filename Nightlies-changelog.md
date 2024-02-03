Changes available in nightlies, that will be included in next release of Haxe
(5.0). This list mostly includes breaking changes and main new features for now.

* _(breaking change)_ [#11168](https://github.com/HaxeFoundation/haxe/pull/11168): Rework module resolution

* _(breaking change)_ [#11318](https://github.com/HaxeFoundation/haxe/pull/11318): Don't infer string on concat

* _(breaking change)_ [#11323](https://github.com/HaxeFoundation/haxe/pull/11323): Delay typer creation to after init macros

* _(breaking change)_ [#11452](https://github.com/HaxeFoundation/haxe/pull/11452): Don't create a class field for every enum field.
  This can have an impact on macros that look at the anon fields (TODO link to instructions in breaking changes page)

* _(breaking change)_ [#11462](https://github.com/HaxeFoundation/haxe/pull/11462): Only set cf_expr_unoptimized if we think we need it

* _(breaking change)_ [#11533](https://github.com/HaxeFoundation/haxe/pull/11533): Fix the way optional arguments are handled when
  using `bind`. This will lead to errors which should be easy to fix (see
  [`bind` typing with optional arguments](https://github.com/HaxeFoundation/haxe/wiki/Breaking-changes-in-Haxe-5.0.0#bind-typing-with-optional-arguments))

* _(breaking change)_ [#11540](https://github.com/HaxeFoundation/haxe/pull/11540): Remove some API from haxe.macro.Compiler

### Upcoming changes

* _(breaking change)_ [#11338](https://github.com/HaxeFoundation/haxe/pull/11338): Remove weird partial resolution

* _(breaking change)_ [#XXXXX](https://github.com/HaxeFoundation/haxe/pull/XXXXX): Cleanup `TDAbstract` signature (see [comment](https://github.com/HaxeFoundation/haxe/pull/11230#issuecomment-1619679280))