### Dialect Selection ###

M2Sharp supports the following Modula-2 dialects:
* following Wirth's 3rd Edition (PIM3)
* following Wirth's 4th Edition (PIM4)
* a PIM subset with language extensions (Ext)

#### Selecting PIM3 Mode ####
To select the PIM3 dialect, use ...

    m2sharp --pim3 sourcefile

#### Selecting PIM4 Mode ####
To select the PIM4 dialect, use ...

    m2sharp --pim4 sourcefile

#### Selecting Extended Mode ####
To select the PIM3 dialect, use ...

    m2sharp --ext sourcefile

### Language Features of the PIM Dialects ###
When a PIM dialect is selected, certain outdated or unsafe language features specified in Wirth's language reports are disabled by default:
* synonyms
* octal literals
* cast syntax
* coroutines
* variant records
* local modules

Any of these features may be individually enabled using [compiler options](https://github.com/m2sf/m2sharp/wiki/Compiler-Options). For full PIM compliance use ...

    m2sharp --pim3 --compliant sourcefile
    m2sharp --pim4 --compliant sourcefile

#### Synonyms ###
In place of PIM synonyms `~` and `&`, reserved words `NOT` and `AND` should be used.
```modula-2
foo := NOT bar; (* in place of ~ *)
foo := bar AND baz; (* in place of & *)
```
In place of PIM synonym `<>`, symbol `#` should be used.
```modula-2
foo := bar # baz; (* in place of <> *)
```
#### Octal Literals ###
In place of octal character code literals, the built-in `CHR` function should be used.
```modula-2
CONST NewLine = CHR(10); (* in place of 12C *)
```
In place of octal number literals, decimal number literals should be used.
```modula-2
CONST foo = 255; (* in place of 377B *)
```

#### Cast Syntax ###
In place of PIM cast syntax, the PIM dialect modes provide a CAST function which may be imported from module SYSTEM.

```modula-2
IMPORT SYSTEM;

foo := SYSTEM.CAST(FooType, bar); (* in place of FooType(bar) *)
bar := SYSTEM.CAST(BarType, foo); (* in place of BarType(foo) *)
```

### Language Features of the Extended Dialect ###

TO DO ...
