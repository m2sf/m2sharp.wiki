## Dialect Selection ##

M2Sharp supports the following Modula-2 dialects:
* following Wirth's 3rd Edition (PIM3)
* following Wirth's 4th Edition (PIM4)
* a PIM subset with language extensions (Ext)

### Selecting PIM3 Mode ###
To select the PIM3 dialect, use ...

    m2sharp --pim3 sourcefile

### Selecting PIM4 Mode ###
To select the PIM4 dialect, use ...

    m2sharp --pim4 sourcefile

### Selecting Extended Mode ###
To select the PIM3 dialect, use ...

    m2sharp --ext sourcefile

## Language Features of the PIM Dialects ##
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

### Synonyms ###
In place of PIM synonyms `~` and `&`, reserved words `NOT` and `AND` should be used.
```modula-2
foo := NOT bar; (* in place of ~ *)
foo := bar AND baz; (* in place of & *)
```
In place of PIM synonym `<>`, symbol `#` should be used.
```modula-2
foo := bar # baz; (* in place of <> *)
```
### Octal Literals ###
In place of octal character code literals, the built-in `CHR` function should be used.
```modula-2
CONST newLine = CHR(10); (* in place of 12C *)
```
In place of octal number literals, decimal number literals should be used.
```modula-2
CONST foo = 255; (* in place of 377B *)
```

### Cast Syntax ###
In place of PIM cast syntax, the PIM dialect modes provide a CAST function which may be imported from module SYSTEM.

```modula-2
IMPORT SYSTEM;

foo := SYSTEM.CAST(FooType, bar); (* in place of FooType(bar) *)
bar := SYSTEM.CAST(BarType, foo); (* in place of BarType(foo) *)
```

### Module Priority ###
Module priority syntax is recognised but ignored.

## Language Features of the Extended Dialect ##

### Omissions ###
Outdated and unsafe PIM language features are omitted in the extended dialect:
* no synonyms
* no postfix literals
* no octal literals
* no unqualified import
* no implicit cast
* no variant records
* no local modules
* no WITH statement

### Changes ###
Some changes relative to PIM3 and PIM4 apply:
* the set difference operator is `\` instead of `-`
* Opaque type definitions are marked by reserved word `OPAQUE`
* the `|` symbol within `CASE` statements is a branch prefix, not a separator
* pseudo-module `SYSTEM` is renamed to `UNSAFE`
* `INC`, `DEC` and `HALT` need to be imported from module `UNSAFE`
* cardinal types are not subrange types of integer types (same as in PIM3)
* `ARRAY OF CHAR` values are always terminated by ASCII NUL (same as in PIM4)
* global variables are always read-only when imported (following a recommendation in PIM)
* `TSIZE` is a built-in function with return type `LONGCARD`, the result is measured in `OCTET`s

### Extensions ###
In addition to the basic PIM subset, the extended dialect supports a number of language extensions drawn from Oberon and Modula-2 R10 which are described below.

#### Line Comments ####
In addition to block comments, the extended dialect supports Fortran-style line comments.
```fortran
! this is a line comment, terminating and the end-of-line
```

#### Prefix Literals ####
Instead of PIM-style postfix literals, the extended dialect uses C-style prefix literals.
```modula-2
CONST int = 0xFF00; (* whole number *)
CONST newLine = 0uA; (* character *)
```

#### Escaped Tab and Newline ####
The extended dialect supports C-style `\t` and `\n` escaped character codes within string literals.
```modula-2
CONST header = "Foo\tBar\tBaz";
CONST newLine = "This is the end of the line\n";
```
This feature may be disabled by compiler option `--no-escape-tab-and-newline`.

#### CONST Parameters ####
The extended dialect supports the `CONST` attribute in formal types and formal parameters.
```modula-2
TYPE P = PROCEDURE ( CONST ARRAY OF CHAR );
PROCEDURE WriteString ( CONST s : ARRAY OF CHAR );
```
