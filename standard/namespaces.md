# 14 Namespaces

## 14.1 General

C# programs are organized using namespaces. Namespaces are used both as an “internal” organization system for a program, and as an “external” organization system—a way of presenting program elements that are exposed to other programs.

Using directives ([§14.6](namespaces.md#146-using-directives)) and global using directives ([§14.5](namespaces.md#145-global-using-directives)) are provided to facilitate the use of namespaces.

## 14.2 Compilation units

A C# program consists of one or more compilation units. When a C# program is compiled, all of the compilation units are processed together. Thus, compilation units can depend on each other, possibly in a circular fashion.

The structure of a single compilation unit is defined by *compilation_unit*:

```ANTLR
compilation_unit
    : extern_alias_directive* global_using_directive* using_directive* global_attributes? compilation_unit_body
    ;

compilation_unit_body
    : statement_list? namespace_member_declaration*
    | file_scoped_namespace_declaration
    ;
```

The *extern_alias_directive*s ([§14.4](namespaces.md#144-extern-alias-directives)) of a compilation unit affect the *global_using_directive*s, *using_directive*s, *global_attributes* and *compilation_unit_body* of that compilation unit, but have no effect on other compilation units.

The *using_directive*s ([§14.6](namespaces.md#146-using-directives)) of a compilation unit affect the *global_attributes* and *compilation_unit_body* of that compilation unit, but have no effect on other compilation units.

The *global_using_directive*s of a compilation unit affect the *global_attributes*, *statement_list*, and *namespace_member_declaration*s of all compilation units in the program.

The *global_attributes* ([§23.3](attributes.md#233-attribute-specification)) of a compilation unit permit the specification of attributes for the target assembly and module. Assemblies and modules act as physical containers for types. An assembly may consist of several physically separate modules.

The optional *statement_list* ([§13.3.2](statements.md#1332-statement-lists)) specifies statements to be used as an application entry point ([§7.1.3](basic-concepts.md#713-using-top-level-statements)). Only one compilation unit in a program may contain a *statement_list*.

The *namespace_member_declaration*s or *file_scoped_namespace_declaration* of each compilation unit of a program contribute members to a single declaration space called the global namespace.

A *file_scoped_namespace_declaration* contributes members corresponding to the *namespace_declaration* to which it is semantically equivalent ([§14.3](namespaces.md#143-namespace-declarations)).
> *Example*:
>
> <!-- Example: {template:"standalone-lib-without-using", name:"CompilationUnits"} -->
> ```csharp
> // File A.cs:
> class A {}
> // File B.cs:
> class B {}
> ```
>
> The two compilation units contribute to the single global namespace, in this case declaring two classes with the fully qualified names `A` and `B`. Because the two compilation units contribute to the same declaration space, it would have been an error if each contained a declaration of a member with the same name.
>
> *end example*

## 14.3 Namespace declarations

A *namespace_declaration* consists of the keyword namespace, followed by a namespace name and body, optionally followed by a semicolon. A *file_scoped_namespace_declaration* consists of the keyword `namespace`, followed by a namespace name, a semicolon, and an optional list of *extern_alias_directive*s, *using_directive*s and *type_declaration*s.

```ANTLR
namespace_declaration
    : 'namespace' qualified_identifier namespace_body ';'?
    ;

file_scoped_namespace_declaration
    : 'namespace' qualified_identifier ';' extern_alias_directive* using_directive*
      type_declaration*
    ;

qualified_identifier
    : identifier ('.' identifier)*
    ;

namespace_body
    : '{' extern_alias_directive* using_directive*
      namespace_member_declaration* '}'
    ;
```

A *namespace_declaration* may occur as a top-level declaration in a *compilation_unit* or as a member declaration within another *namespace_declaration*. When a *namespace_declaration* occurs as a top-level declaration in a *compilation_unit*, the namespace becomes a member of the global namespace. When a *namespace_declaration* occurs within another *namespace_declaration*, the inner namespace becomes a member of the outer namespace. In either case, the name of a namespace shall be unique within the containing namespace.

A *file_scoped_namespace_declaration* may only occur as a top-level declaration in a *compilation_unit*. As such, the declared namespace becomes a member of the global namespace.

Namespaces are implicitly `public` and the declaration of a namespace cannot include any access modifiers.

Within a *namespace_body*, the optional *using_directive*s import the names of other namespaces, types and members, allowing them to be referenced directly instead of through qualified names. The optional *namespace_member_declaration*s contribute members to the declaration space of the namespace. Note that all *using_directive*s shall appear before any member declarations.

Within a *file_scoped_namespace_declaration*, the optional *using_directive*s import the names of other namespaces, types and members, allowing them to be referenced directly instead of through qualified names. The optional *type_declaration*s contribute members to the declaration space of the namespace. Note that all *using_directive*s shall appear before any type declarations.

The *qualified_identifier* of a *namespace_declaration* and *file_scoped_namespace_declaration* may be a single identifier or a sequence of identifiers separated by “`.`” tokens. The latter form permits a program to define a nested namespace without lexically nesting several namespace declarations.

> *Example*:
>
> <!-- Example: {template:"standalone-lib-without-using", name:"NamespaceDeclarations1"} -->
> ```csharp
> namespace N1.N2
> {
>     class A {}
>     class B {}
> }
> ```
>
> is semantically equivalent to
>
> <!-- Example: {template:"standalone-lib-without-using", name:"NamespaceDeclarations2"} -->
> ```csharp
> namespace N1
> {
>     namespace N2
>     {
>         class A {}
>         class B {}
>     }
> }
> ```
>
> *end example*

Namespaces are open-ended, and two namespace declarations with the same fully qualified name ([§7.7.3](basic-concepts.md#773-fully-qualified-names)) contribute to the same declaration space ([§7.2](basic-concepts.md#72-declarations)).

> *Example*: In the following code
>
> <!-- Example: {template:"standalone-lib-without-using", name:"NamespaceDeclarations3"} -->
> ```csharp
> namespace N1.N2
> {
>     class A {}
> }
>
> namespace N1.N2
> {
>     class B {}
> }
> ```
>
> the two namespace declarations above contribute to the same declaration space, in this case declaring two classes with the fully qualified names `N1.N2.A` and `N1.N2.B`. Because the two declarations contribute to the same declaration space, it would have been an error if each contained a declaration of a member with the same name.
>
> *end example*

A *file_scoped_namespace_declaration* permits a namespace declaration to be written without an accompanying `{ … }` block.

> *Example*:
>
> <!-- Example: {template:"standalone-lib-without-using", name:"FileScopedNamespaces3"} -->
> ```csharp
> namespace Name;
> using System;
> class C
> {
> }
> ```
>
> is semantically equivalent to
>
> <!-- Example: {template:"standalone-lib-without-using", name:"FileScopedNamespaces4"} -->
> ```csharp
> namespace Name
> {
>     using System;
>     class C
>     {
>     }
> }
> ```
>
> *end example*

A *file_scoped_namespace_declaration* is treated the same as a *namespace_declaration* at the same location in the *compilation_unit* with the same *qualified_identifier*.  The *extern_alias_directive*s, *using_directive*s and *type_declaration*s of that *file_scoped_namespace_declaration* act as if they were declared in the same order inside the *namespace_body* of that *namespace_declaration*.

> *Note*: As determined by the grammar, a compilation unit cannot contain both a *file_scoped_namespace_declaration* and a *namespace_declaration*. It cannot contain multiple *file_scoped_namespace_declaration*s. It cannot contain both a *file_scoped_namespace_declaration* and any top level *statement*s. *type_declaration*s cannot precede a *file_scoped_namespace_declaration*. *end note*

Different compilation units may contribute to the same namespace using either or both of the *namespace_member_declaration* or *file_scoped_namespace_declaration* syntax.

## 14.4 Extern alias directives

An *extern_alias_directive* introduces an identifier that serves as an alias for a namespace. The specification of the aliased namespace is external to the source code of the program and applies also to nested namespaces of the aliased namespace.

```ANTLR
extern_alias_directive
    : 'extern' 'alias' identifier ';'
    ;
```

The scope of an *extern_alias_directive* is described in [§7.6](basic-concepts.md#76-scopes).

Within a compilation unit or namespace body that contains an *extern_alias_directive*, the identifier introduced by the *extern_alias_directive* can be used to reference the aliased namespace. It is a compile-time error for the *identifier* to be the word `global`.

The alias introduced by an *extern_alias_directive* is very similar to the alias introduced by a *using_alias_directive*. See [§14.6.2](namespaces.md#1462-using-alias-directives) for more detailed discussion of *extern_alias_directive*s and *using_alias_directive*s.

`alias` is a contextual keyword ([§6.4.4](lexical-structure.md#644-keywords)) and only has special meaning when it immediately follows the `extern` keyword in an *extern_alias_directive*.

An error occurs if a program declares an extern alias for which no external definition is provided.

> *Example*: The following program declares and uses two extern aliases, `X` and `Y`, each of which represent the root of a distinct namespace hierarchy:
>
> <!-- Example: {template:"extern-lib", name:"ExternAliasDirectives", project:"ExampleProject"} -->
> ```csharp
> extern alias X;
> extern alias Y;
> 
> class Test
> {
>     X::N.A a;
>     X::N.B b1;
>     Y::N.B b2;
>     Y::N.C c;
> }
> ```
>
> The program declares the existence of the extern aliases `X` and `Y`, but the actual definitions of the aliases are external to the program. The identically named `N.B` classes can now be referenced as `X.N.B` and `Y.N.B`, or, using the namespace alias qualifier, `X::N.B` and `Y::N.B`.
> *end example*

## 14.5 Global using directives

### 14.5.1 General

A ***global using directive*** is a using directive ([§14.6](namespaces.md#146-using-directives)) at the top level of a compilation unit.

```ANTLR
global_using_directive
    : global_using_alias_directive
    | global_using_namespace_directive
    | global_using_static_directive
    ;
```

> *Note*: The scope of a *global_using_directive* extends over the *global_attributes*, *statement_list*, and *namespace_member_declaration*s of all compilation units within the program. The scope of a *global_using_directive* specifically does not include other *global_using_directive*s. Thus, peer *global_using_directive*s or those from a different compilation unit do not affect each other, and the order in which they are written is insignificant. The scope of a *global_using_directive* specifically does not include *using_directive*s immediately contained in any compilation unit of the program.
>
> The effect of adding a *global_using_directive* to a program can be thought of as the effect of adding a similar *using_directive* that resolves to the same target namespace or type to every compilation unit of the program. However, the target of a *global_using_directive* is resolved in the context of the compilation unit that contains it. *end note*
>
> *Example*: Global imports in one file are available to top-level statements in another file. Imported static methods with the same name form a method group, so overload resolution can select methods from different imported types. The namespace-local `Text` alias in `Helpers` hides the global alias there: `Text` names `int` inside `Helpers`, but `string` in the top-level statements.
>
> <!-- Example: {template:"standalone-console-without-using", name:"GlobalUsingDirectives1", inferOutput:true} -->
> ```csharp
> // File Imports.cs:
> global using System;
> global using Text = System.String;
> global using static Helpers.Numbers;
> global using static Helpers.Words;
>
> // File Main.cs:
> Console.WriteLine(typeof(Text).Name);
> Console.WriteLine(Value);
> Console.WriteLine(Describe(3));
> Console.WriteLine(Describe("word"));
> Console.WriteLine(Echo(4));
> Console.WriteLine(Echo<Text>("text"));
> Console.WriteLine(typeof(Box<int>).Name);
>
> namespace Helpers
> {
>     using Text = System.Int32;
>
>     public static class Numbers
>     {
>         public static Text Value => Text.Parse("7");
>         public static int Describe(int value) => value;
>         public static T Echo<T>(T value) => value;
>         public class Box<T> { }
>     }
>
>     public static class Words
>     {
>         public static string Describe(string value) => value;
>     }
> }
> ```
>
> The output is:
>
> ```console
> String
> 7
> 3
> word
> 4
> text
> Box`1
> ```
>
> *end example*

### 14.5.2 Global using alias directives

A *global_using_alias_directive* introduces an identifier that serves as an alias for a namespace or type within the program.

```ANTLR
global_using_alias_directive
    : 'global' using_alias_directive
    ;
```

Within global attributes, top-level statements, and member declarations in any compilation unit of a program that contains a *global_using_alias_directive*, the *identifier* introduced by the *global_using_alias_directive* can be used to reference the given namespace or type.

The *identifier* of a *global_using_alias_directive* shall be unique within the declaration space of any compilation unit of a program that contains the *global_using_alias_directive*.

Just like regular members, names introduced by *global_using_alias_directive*s are hidden by similarly named members in nested scopes.

The order in which *global_using_alias_directive*s are written has no significance, and resolution of the namespace or type referenced by a *global_using_alias_directive* is not affected by the *global_using_alias_directive* itself or by other *global_using_directive*s or *using_directive*s in the program. In other words, the namespace or type referenced by a *global_using_alias_directive* is resolved as if the immediately containing compilation unit had no *using_directive*s and the entire containing program had no *global_using_directive*s. A *global_using_alias_directive* may however be affected by *extern_alias_directive*s in the immediately containing compilation unit.

A *global_using_alias_directive* can create an alias for any namespace or type.

The restrictions on alias target types and the effect of `unsafe` are the same as for a *using_alias_directive* ([§14.6.2](namespaces.md#1462-using-alias-directives)).

Accessing a namespace or type through an alias yields exactly the same result as accessing that namespace or type through its declared name.

Using aliases can name a closed constructed type, but cannot name an unbound generic type declaration without supplying type arguments.

### 14.5.3 Global using namespace directives

A *global_using_namespace_directive* imports the types contained in a namespace into the program, enabling the identifier of each type to be used without qualification.

```ANTLR
global_using_namespace_directive
    : 'global' using_namespace_directive
    ;
```

Within global attributes, top-level statements, and member declarations in a program that contains a *global_using_namespace_directive*, the types contained in the given namespace can be referenced directly.

A *global_using_namespace_directive* imports the types contained in the given namespace, but specifically does not import nested namespaces.

Unlike a *global_using_alias_directive*, a *global_using_namespace_directive* may import types whose identifiers are already defined within a compilation unit of the program. In effect, in a given compilation unit, names imported by any *global_using_namespace_directive* in the program are hidden by similarly named members in the compilation unit.

When more than one namespace or type imported by *global_using_namespace_directive*s or *global_using_static_directive*s in the same program contain types by the same name, references to that name as a *type_name* are considered ambiguous.

Furthermore, when more than one namespace or type imported by *global_using_namespace_directive*s or *global_using_static_directive*s in the same program contain types or members by the same name, references to that name as a *simple_name* are resolved as described in [§12.8.4](expressions.md#1284-simple-names). Imported methods may form a method group; other conflicting candidates make the reference ambiguous.

> *Example*: A type name ignores imported non-type members, but a simple name considers them. Methods imported from different types participate in overload resolution, which may itself be ambiguous:
>
> <!-- Example: {template:"standalone-console-without-using", name:"GlobalUsingDirectives2", expectedErrors:["CS0229", "CS0121"]} -->
> ```csharp
> global using Models;
> global using static First;
> global using static Second;
>
> Item item = new Item();
> System.Console.WriteLine(Item); // Error: imported type and property
> Pick(1);                       // Error: equally applicable methods
>
> namespace Models
> {
>     public class Item { }
> }
>
> static class First
> {
>     public static int Item => 1;
>     public static void Pick(int value) { }
> }
>
> static class Second
> {
>     public static void Pick(int value) { }
> }
> ```
>
> *end example*

The *namespace_name* referenced by a *global_using_namespace_directive* is resolved in the same way as the namespace or type referenced by a *global_using_alias_directive*. Thus, *global_using_namespace_directive*s in the same program do not affect each other and can be written in any order.

### 14.5.4 Global using static directives

A *global_using_static_directive* imports the nested types and static members contained directly in a type declaration into the containing program, enabling the identifier of each member and type to be used without qualification.

```ANTLR
global_using_static_directive
    : 'global' using_static_directive
    ;
```

The *type_name* referenced by a *global_using_static_directive* is resolved in the same way as the namespace or type referenced by a *global_using_alias_directive* ([§14.5.2](namespaces.md#1452-global-using-alias-directives)). The effect of `unsafe` is the same as for a *using_static_directive* ([§14.6.4](namespaces.md#1464-using-static-directives)).

Within global attributes, top-level statements, and member declarations in a program that contains a *global_using_static_directive*, the accessible nested types and static members (except extension methods) contained directly in the declaration of the given type can be referenced directly.

A *global_using_static_directive* makes extension methods and members of extension blocks in the given type available for extension access ([§15.14.3](classes.md#15143-extension-member-lookup)). Implementation methods are imported as specified in [§15.14.2](classes.md#15142-implementation-methods).

A *global_using_static_directive* only imports members and types declared directly in the given type, not members and types declared in base classes.

Ambiguities between multiple *global_using_namespace_directive*s and *global_using_static_directives* are discussed in [§14.5.3](namespaces.md#1453-global-using-namespace-directives).

It is a compile-time error to use a file-local type in a *global_using_static_directive*.

## 14.6 Using directives

### 14.6.1 General

A ***using directive*** facilitates the use of namespaces and types defined in other namespaces. Using directives impact the name resolution process of *namespace_or_type_name*s ([§7.7](basic-concepts.md#77-namespace-and-type-names)) and *simple_name*s ([§12.8.4](expressions.md#1284-simple-names)), but unlike declarations, *using_directive*s do not contribute new members to the underlying declaration spaces of the compilation units or namespaces within which they are used.

```ANTLR
using_directive
    : using_alias_directive
    | using_namespace_directive
    | using_static_directive    
    ;
```

A *using_alias_directive* ([§14.6.2](namespaces.md#1462-using-alias-directives)) introduces an alias for a namespace or type.

A *using_namespace_directive* ([§14.6.3](namespaces.md#1463-using-namespace-directives)) imports the type members of a namespace.

A *using_static_directive* ([§14.6.4](namespaces.md#1464-using-static-directives)) imports the nested types and static members of a type.

The scope of a *using_directive* is described in [§7.6](basic-concepts.md#76-scopes).

### 14.6.2 Using alias directives

A *using_alias_directive* introduces an identifier that serves as an alias for a namespace or type within the immediately enclosing compilation unit or namespace body.

```ANTLR
using_alias_directive
    : 'using' 'unsafe'? identifier '=' (namespace_name | type) ';'
    ;
```

Within global attributes and member declarations in a compilation unit or namespace body that contains a *using_alias_directive*, the identifier introduced by the *using_alias_directive* can be used to reference the given namespace or type.

> *Example*:
>
> <!-- Example: {template:"standalone-lib-without-using", name:"UsingAliasDirectives1"} -->
> ```csharp
> namespace N1.N2
> {
>     class A {}
> }
> namespace N3
> {
>     using A = N1.N2.A;
>
>     class B: A {}
> }
> ```
>
> Above, within member declarations in the `N3` namespace, `A` is an alias for `N1.N2.A`, and thus class `N3.B` derives from class `N1.N2.A`. The same effect can be obtained by creating an alias `R` for `N1.N2` and then referencing `R.A`:
>
> <!-- Example: {template:"standalone-lib-without-using", name:"UsingAliasDirectives2", additionalFiles:["N1N2.cs"]} -->
> ```csharp
> namespace N3
> {
>     using R = N1.N2;
>
>     class B : R.A {}
> }
> ```
>
> *end example*

Within using directives, global attributes and member declarations in a compilation unit or namespace body that contains an *extern_alias_directive*, the identifier introduced by the *extern_alias_directive* can be used to reference the associated namespace.

> *Example*: For example:
>
> <!-- Example: {template:"extern-lib", name:"UsingAliasDirectives3", project:"ExampleProject"} -->
> ```csharp
> namespace N1
> {
>     extern alias N2;
>
>     class B : N2::A {}
> }
> ```
>
> Above, within member declarations in the `N1` namespace, `N2` is an alias for some namespace whose definition is external to the source code of the program. Class `N1.B` derives from class `N2.A`. The same effect can be obtained by creating an alias `A` for `N2.A` and then referencing `A`:
>
> <!-- Example: {template:"extern-lib", name:"UsingAliasDirectives4", project:"ExampleProject"} -->
> ```csharp
> namespace N1
> {
>     extern alias N2;
>
>     using A = N2::A;
>
>     class B : A {}
> }
> ```
>
>*end example*

An *extern_alias_directive* or *using_alias_directive* makes an alias available within a particular compilation unit or namespace body, but it does not contribute any new members to the underlying declaration space. In other words, an alias directive is not transitive, but, rather, affects only the compilation unit or namespace body in which it occurs.

> *Example*: In the following code
>
> <!-- Example: {template:"extern-lib", name:"UsingAliasDirectives5", project:"ExampleProject", expectedErrors:["CS0246","CS0432"], additionalFiles:["N1N2.cs"]} -->
> ```csharp
> namespace N3
> {
>     extern alias R1;
>
>     using R2 = N1.N2;
> }
>
> namespace N3
> {
>     class B : R1::A, R2.I {} // Error, R1 and R2 unknown
> }
> ```
>
> the scopes of the alias directives that introduce `R1` and `R2` only extend to member declarations in the namespace body in which they are contained, so `R1` and `R2` are unknown in the second namespace declaration. However, placing the alias directives in the containing compilation unit causes the alias to become available within both namespace declarations:
>
> <!-- Example: {template:"extern-lib", name:"UsingAliasDirectives6", project:"ExampleProject", additionalFiles:["N1N2.cs"]} -->
> ```csharp
> extern alias R1;
>
> using R2 = N1.N2;
>
> namespace N3
> {
>     class B : R1::A, R2.I {}
> }
>
> namespace N3
> {
>     class C : R1::A, R2.I {}
> }
> ```
>
> *end example*

Each *extern_alias_directive* or *using_alias_directive* in a *compilation_unit* or *namespace_body* contributes a name to the alias declaration space ([§7.2](basic-concepts.md#72-declarations)) of the immediately enclosing *compilation_unit* or *namespace_body*. The *identifier* of the alias directive shall be unique within the corresponding alias declaration space. The alias identifier need not be unique within the global declaration space or the declaration space of the corresponding namespace.

> *Example*:
>
> <!-- Example: {template:"extern-lib", name:"UsingAliasDirectives7", project:"ExampleProject", expectedErrors:["CS1537"], additionalFiles:["N1N2.cs"]} -->
> ```csharp
> extern alias X;
> extern alias Y;
>
> using X = N1.N2; // Error: alias X already exists
>
> class Y {} // Ok
> ```
>
> The using alias named `X` causes an error since there is already an alias named `X` in the same compilation unit. The class named `Y` does not conflict with the extern alias named `Y` since these names are added to distinct declaration spaces. The former is added to the global declaration space and the latter is added to the alias declaration space for this compilation unit.
>
> When an alias name matches the name of a member of a namespace, usage of either shall be appropriately qualified:
>
> <!-- Example: {template:"standalone-lib-without-using", name:"UsingAliasDirectives8", expectedErrors:["CS0576","CS0576"]} -->
> ```csharp
> namespace N1.N2
> {
>     class B {}
> }
>
> namespace N3
> {
>     class A {}
>     class B : A {}
> }
>
> namespace N3
> {
>     using A = N1.N2;
>     using B = N1.N2.B;
>
>     class W : B {} // Error: B is ambiguous
>     class X : A.B {} // Error: A is ambiguous
>     class Y : A::B {} // Ok: uses N1.N2.B
>     class Z : N3.B {} // Ok: uses N3.B
> }
> ```
>
> In the second namespace body for `N3`, unqualified use of `B` results in an error, since `N3` contains a member named `B` and the namespace body that also declares an alias with name `B`; likewise for `A`. The class `N3.B` can be referenced as `N3.B` or `global::N3.B`. The alias `A` can be used in a *qualified-alias-member* ([§14.9](namespaces.md#149-qualified-alias-member)), such as `A::B`. The alias `B` is essentially useless. It cannot be used in a *qualified_alias_member* since only namespace aliases can be used in a *qualified_alias_member* and `B` aliases a type.
>
> *end example*

Just like regular members, names introduced by *alias_directives* are hidden by similarly named members in nested scopes.

> *Example*: In the following code
>
> <!-- Example: {template:"standalone-lib-without-using", name:"UsingAliasDirectives9", expectedErrors:["CS0426"], additionalFiles:["N1N2.cs"]} -->
> ```csharp
> using R = N1.N2;
>
> namespace N3
> {
>     class R {}
>     class B: R.A {} // Error, R has no member A
> }
> ```
>
> the reference to `R.A` in the declaration of `B` causes a compile-time error because `R` refers to `N3.R`, not `N1.N2`.
>
> *end example*

The order in which *extern_alias_directive*s are written has no significance. Likewise, the order in which *using_alias_directive*s are written has no significance, but all *using_alias_directives* shall come after all *extern_alias_directive*s in the same compilation unit or namespace body. Resolution of the `(namespace_name | type)` referenced by a *using_alias_directive* is not affected by the *using_alias_directive* itself or by other *using_directive*s in the immediately containing compilation unit or namespace body, but may be affected by *extern_alias_directive*s in the immediately containing compilation unit or namespace body. And, if the *using_alias_directive* is immediately contained in a compilation unit, is not affected by the *global_using_directive*s in the program. In other words, the `(namespace_name | type)` of a *using_alias_directive* is resolved as if the immediately containing compilation unit or namespace body had no *using_directive*s and, if the *using_alias_directive* is immediately contained in a compilation unit, the program had no *global_using_directive*s but has the correct set of *extern_alias_directive*s.

> *Example*: In the following code
>
> <!-- Example: {template:"extern-lib", name:"UsingAliasDirectives10", project:"ExampleProject", expectedErrors:["CS0246"]} -->
> ```csharp
> namespace N1.N2 {}
>
> namespace N3
> {
>     extern alias X;
>
>     using R1 = X::N; // OK
>     using R2 = N1; // OK
>     using R3 = N1.N2; // OK
>     using R4 = R2.N2; // Error, R2 unknown
> }
> ```
>
> the last *using_alias_directive* results in a compile-time error because it is not affected by the previous *using_alias_directive*. The first *using_alias_directive* does not result in an error since the scope of the extern alias X includes the *using_alias_directive*.
>
> *end example*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Note*: Allowing the creation of an alias to a *type* rather than just to a *type_name* (as was previously the restriction in earlier editions of this specification) allows both named and unnamed types to be aliased. *end note*

The presence of `unsafe` establishes an unsafe context for the target *type* ([§24.2](unsafe-code.md#242-unsafe-contexts)), permitting pointer types ([§24.3](unsafe-code.md#243-pointer-types)) to be aliased.

> *Example*:
>
> <!-- Example: {template:"standalone-lib-without-using", name:"UsingAliasDirectives14"} -->
> ```csharp
> namespace N
> {
>     using A1 = (int, string);
>     using A2 = int[];
>     using unsafe A3 = int*;
>     using unsafe A4 = delegate*<void>*;
> }
> ```
>
> *end example*

When making an alias to a *type*, *type* shall not be a *nullable_reference_type*.

> *Example*:
>
> <!-- Example: {template:"standalone-lib", name:"UsingAliasDirectives15", expectedErrors:["CS9132"]} -->
> ```csharp
> namespace N
> {
>     using A1 = string?;       // Error; nullable reference type not permitted
>     using A2 = List<string?>; // OK; List is a non-nullable reference type
>                               // even though string? is not
>     using A3 = int?;          // OK; int? is a nullable value type
>     using A4 = (string?, string?)?; // OK; tuple is a nullable value type
> }
> ```
>
> *end example*

A *using_alias_directive* can create an alias for any namespace or type, including the namespace within which it appears and any namespace or type nested within that namespace.

Accessing a namespace or type through an alias yields exactly the same result as accessing that namespace or type through its declared name.

> *Example*: Given
>
> <!-- Example: {template:"standalone-lib-without-using", name:"UsingAliasDirectives11", ignoredWarnings:["CS0169"]} -->
> ```csharp
> namespace N1.N2
> {
>     class A {}
> }
>
> namespace N3
> {
>     using R1 = N1;
>     using R2 = N1.N2;
>
>     class B
>     {
>         N1.N2.A a; // refers to N1.N2.A
>         R1.N2.A b; // refers to N1.N2.A
>         R2.A c; // refers to N1.N2.A
>     }
> }
> ```
>
> the names `N1.N2.A`, `R1.N2.A`, and `R2.A` are equivalent and all refer to the class declaration whose fully qualified name is `N1.N2.A`.
>
> *end example*

Although each part of a partial type ([§15.2.7](classes.md#1527-partial-type-declarations)) is declared within the same namespace, the parts are typically written within different namespace declarations. Thus, different *extern_alias_directive*s and *using_directive*s can be present for each part. When interpreting simple names ([§12.8.4](expressions.md#1284-simple-names)) within one part, only the *extern_alias_directive*s and *using_directive*s of the namespace bodies and compilation unit enclosing that part are considered. This may result in the same identifier having different meanings in different parts.

> *Example*:
>
> <!-- Example: {template:"standalone-lib", name:"UsingAliasDirectives12", ignoredWarnings:["CS0169"], additionalFiles:["WidgetsLinkedList.cs"]} -->
> ```csharp
> namespace N
> {
>     using List = System.Collections.ArrayList;
>
>     partial class A
>     {
>         List x; // x has type System.Collections.ArrayList
>     }
> }
>
> namespace N
> {
>     using List = Widgets.LinkedList;
>
>     partial class A
>     {
>         List y; // y has type Widgets.LinkedList
>     }
> }
> ```
>
> *end example*

Using aliases can name a closed constructed type, but cannot name an unbound generic type declaration without supplying type arguments.

> *Example*:
>
> <!-- Example: {template:"standalone-lib-without-using", name:"UsingAliasDirectives13", expectedErrors:["CS0305","CS0305","CS0116","CS0246","CS0246","CS1002","CS1022","CS1022"]} -->
> ```csharp
> namespace N1
> {
>     class A<T>
>     {
>         class B {}
>     }
> }
>
> namespace N2
> {
>     using W = N1.A;       // Error, cannot name unbound generic type
>     using X = N1.A.B;     // Error, cannot name unbound generic type
>     using Y = N1.A<int>;  // Ok, can name closed constructed type
>     using Z<T> = N1.A<T>; // Error, using alias cannot have type parameters
> }
> ```
>
> *end example*

### 14.6.3 Using namespace directives

A *using_namespace_directive* imports the types contained in a namespace into the immediately enclosing compilation unit or namespace body, enabling the identifier of each type to be used without qualification.

```ANTLR
using_namespace_directive
    : 'using' namespace_name ';'
    ;
```

Within member declarations in a compilation unit or namespace body that contains a *using_namespace_directive*, the types contained in the given namespace can be referenced directly.

> *Example*:
>
> <!-- Example: {template:"standalone-lib-without-using", name:"UsingNamespaceDirectives1"} -->
> ```csharp
> namespace N1.N2
> {
>     class A {}
> }
>
> namespace N3
> {
>     using N1.N2;
>
>     class B : A {}
> }
> ```
>
> Above, within member declarations in the `N3` namespace, the type members of `N1.N2` are directly available, and thus class `N3.B` derives from class `N1.N2.A`.
>
> *end example*

A *using_namespace_directive* imports the types contained in the given namespace, but specifically does not import nested namespaces.

> *Example*: In the following code
>
> <!-- Example: {template:"standalone-lib-without-using", name:"UsingNamespaceDirectives2", expectedErrors:["CS0246"]} -->
> ```csharp
> namespace N1.N2
> {
>     class A {}
> }
>
> namespace N3
> {
>     using N1;
>     class B : N2.A {} // Error, N2 unknown
> }
> ```
>
> the *using_namespace_directive* imports the types contained in `N1`, but not the namespaces nested in `N1`. Thus, the reference to `N2.A` in the declaration of `B` results in a compile-time error because no members named `N2` are in scope.
>
> *end example*

Unlike a *using_alias_directive*, a *using_namespace_directive* may import types whose identifiers are already defined within the enclosing compilation unit or namespace body. In effect, names imported by a *using_namespace_directive* are hidden by similarly named members in the enclosing compilation unit or namespace body.

> *Example*:
>
> <!-- Example: {template:"standalone-lib-without-using", name:"UsingNamespaceDirectives3"} -->
> ```csharp
> namespace N1.N2
> {
>     class A {}
>     class B {}
> }
>
> namespace N3
> {
>     using N1.N2;
>     class A {}
> }
> ```
>
> Here, within member declarations in the `N3` namespace, `A` refers to `N3.A` rather than `N1.N2.A`.
>
> *end example*

Because names may be ambiguous when more than one imported namespace introduces the same type name, a *using_alias_directive* is useful to disambiguate the reference.

> *Example*: In the following code
>
> <!-- Example: {template:"standalone-lib-without-using", name:"UsingNamespaceDirectives4", expectedErrors:["CS0104"]} -->
> ```csharp
> namespace N1
> {
>     class A {}
> }
>
> namespace N2
> {
>     class A {}
> }
>
> namespace N3
> {
>     using N1;
>     using N2;
>
>     class B : A {} // Error, A is ambiguous
> }
> ```
>
> both `N1` and `N2` contain a member `A`, and because `N3` imports both, referencing `A` in `N3` is a compile-time error. In this situation, the conflict can be resolved either through qualification of references to `A`, or by introducing a *using_alias_directive* that picks a particular `A`. For example:
>
> <!-- Example: {template:"standalone-lib-without-using", name:"UsingNamespaceDirectives5", additionalFiles:["N1.cs","N2.cs"]} -->
> ```csharp
> namespace N3
> {
>     using N1;
>     using N2;
>     using A = N1.A;
>
>     class B : A {} // A means N1.A
> }
> ```
>
> *end example*

Furthermore, when more than one namespace or type imported by *using_namespace_directive*s or *using_static_directive*s in the same compilation unit or namespace body contain types or members by the same name, references to that name as a *simple_name* are resolved as described in [§12.8.4](expressions.md#1284-simple-names). Imported methods may form a method group; other conflicting candidates make the reference ambiguous.

> *Example*:
>
> <!-- Example: {template:"standalone-lib-without-using", name:"UsingNamespaceDirectives6", expectedErrors:["CS0229"], ignoredWarnings:["CS0649"]} -->
> ```csharp
> namespace N1
> {
>     class A {}
> }
>
> class C
> {
>     public static int A;
> }
>
> namespace N2
> {
>     using N1;
>     using static C;
>
>     class B
>     {
>         void M()
>         {
>             A a = new A();   // Ok, A is unambiguous as a type-name
>             A.Equals(2);     // Error, A is ambiguous as a simple-name
>         }
>     }
> }
> ```
>
> `N1` contains a type member `A`, and `C` contains a static field `A`, and because `N2` imports both, referencing `A` as a *simple_name* is ambiguous and a compile-time error.
>
> *end example*

Like a *using_alias_directive*, a *using_namespace_directive* does not contribute any new members to the underlying declaration space of the compilation unit or namespace, but, rather, affects only the compilation unit or namespace body in which it appears.

The *namespace_name* referenced by a *using_namespace_directive* is resolved in the same way as the `(namespace_name | type)` referenced by a *using_alias_directive*. Thus, *using_namespace_directive*s in the same compilation unit or namespace body do not affect each other and can be written in any order.

### 14.6.4 Using static directives

A *using_static_directive* imports the nested types and static members contained directly in a type declaration into the immediately enclosing compilation unit or namespace body, enabling the identifier of each member and type to be used without qualification.

```ANTLR
using_static_directive
    : 'using' 'static' 'unsafe'? type_name ';'
    ;
```

Within member declarations in a compilation unit or namespace body that contains a *using_static_directive*, the accessible nested types and static members (except extension methods) contained directly in the declaration of the given type can be referenced directly.

> *Example*:
>
> <!-- Example: {template:"standalone-lib-without-using", name:"UsingStaticDirectives1"} -->
> ```csharp
> namespace N1
> {
>    class A 
>    {
>         public class B {}
>         public static B M() => new B();
>    }
> }
>
> namespace N2
> {
>     using static N1.A;
>
>     class C
>     {
>         void N()
>         {
>             B b = M();
>         }
>     }
> }
> ```
>
> In the preceding code, within member declarations in the `N2` namespace, the static members and nested types of `N1.A` are directly available, and thus the method `N` is able to reference both the `B` and `M` members of `N1.A`.
>
> *end example*

A *using_static_directive* makes extension methods and members of extension blocks in the given type available for extension access ([§15.14.3](classes.md#15143-extension-member-lookup)). Implementation methods are imported as specified in [§15.14.2](classes.md#15142-implementation-methods).

> *Example*:
>
> <!-- Example: {template:"standalone-lib-without-using", name:"UsingStaticDirectives2", expectedErrors:["CS0103"]} -->
> ```csharp
> namespace N1 
> {
>     static class A 
>     {
>         public static void M(this string s){}
>     }
> }
>
> namespace N2
> {
>     using static N1.A;
>
>     class B
>     {
>         void N()
>         {
>             M("A");      // Error, M unknown
>             "B".M();     // Ok, M known as extension method
>             N1.A.M("C"); // Ok, fully qualified
>         }
>     }
> }
> ```
>
> the *using_static_directive* imports the extension method `M` contained in `N1.A`, but only as an extension method. Thus, the first reference to `M` in the body of `B.N` results in a compile-time error because no members named `M` are in scope.
>
> *end example*

A *using_static_directive* only imports members and types declared directly in the given type, not members and types declared in base classes.

> *Example*:
>
> <!-- Example: {template:"standalone-lib-without-using", name:"UsingStaticDirectives3", expectedErrors:["CS0103"]} -->
> ```csharp
> namespace N1 
> {
>     class A 
>     {
>         public static void M(string s){}
>     }
>
>     class B : A
>     {
>         public static void M2(string s){}
>     }
> }
>
> namespace N2
> {
>     using static N1.B;
>
>     class C
>     {
>         void N()
>         {
>             M2("B");      // OK, calls B.M2
>             M("C");       // Error. M unknown 
>         }
>     }
> }
> ```
>
> the *using_static_directive* imports the method `M2` contained in `N1.B`, but does not import the method `M` contained in `N1.A`. Thus, the reference to `M` in the body of `C.N` results in a compile-time error because no members named `M` are in scope. Developers must add a second `using static` directive to specify that the methods in `N1.A` should also be imported.
>
> *end example*

Ambiguities between multiple *using_namespace_directives* and *using_static_directives* are discussed in [§14.6.3](namespaces.md#1463-using-namespace-directives).

The presence of `unsafe` establishes an unsafe context for the target *type_name* ([§24.2](unsafe-code.md#242-unsafe-contexts)), permitting pointer types ([§24.3](unsafe-code.md#243-pointer-types)) within that target type syntax.

## 14.7 Namespace member declarations

A *namespace_member_declaration* is either a *namespace_declaration* ([§14.3](namespaces.md#143-namespace-declarations)) or a *type_declaration* ([§14.8](namespaces.md#148-type-declarations)).

```ANTLR
namespace_member_declaration
    : namespace_declaration
    | type_declaration
    ;
```

A compilation unit or a namespace body can contain *namespace_member_declaration*s, and such declarations contribute new members to the underlying declaration space of the containing compilation unit or namespace body.

## 14.8 Type declarations

A *type_declaration* is a *class_declaration* ([§15.2](classes.md#152-class-declarations)), a *struct_declaration* ([§16.2](structs.md#162-struct-declarations)), an *interface_declaration* ([§19.2](interfaces.md#192-interface-declarations)), an *enum_declaration* ([§20.2](enums.md#202-enum-declarations)), or a *delegate_declaration* ([§21.2](delegates.md#212-delegate-declarations)).

```ANTLR
type_declaration
    : class_declaration
    | struct_declaration
    | interface_declaration
    | enum_declaration
    | delegate_declaration
    ;
```

A *type_declaration* can occur as a top-level declaration in a compilation unit or as a member declaration within a namespace, class, or struct.

When a type declaration for a type `T` occurs as a top-level declaration in a compilation unit, the fully qualified name ([§7.7.3](basic-concepts.md#773-fully-qualified-names)) of the type declaration is the same as the unqualified name of the declaration ([§7.7.2](basic-concepts.md#772-unqualified-names)). When a type declaration for a type `T` occurs within a namespace, class, or struct declaration, the fully qualified name ([§7.7.3](basic-concepts.md#773-fully-qualified-names)) of the type declaration is `S.N`, where `S` is the fully qualified name of the containing namespace, class, or struct declaration, and `N` is the unqualified name of the declaration.

A type declared within a class, interface, or struct is called a nested type ([§15.3.9](classes.md#1539-nested-types)).

The permitted access modifiers and the default access for a type declaration depend on the context in which the declaration takes place ([§7.4.2](basic-concepts.md#742-declared-accessibility)):

- Types declared in compilation units or namespaces can have `public` or `internal` access. The default is `internal` access.
- Types declared in classes can have `public`, `protected internal`, `protected`, `private protected`, `internal`, or `private` access. The default is `private` access.
- Types declared in structs can have `public`, `internal`, or `private` access. The default is `private` access.

## 14.9 Qualified alias member

### 14.9.1 General

The ***namespace alias qualifier*** `::` makes it possible to guarantee that type name lookups are unaffected by the introduction of new types and members. The namespace alias qualifier always appears between two identifiers referred to as the left-hand and right-hand identifiers. Unlike the regular `.` qualifier, the left-hand identifier of the `::` qualifier is looked up only as an extern or using alias.

A *qualified_alias_member* provides explicit access to the global namespace and to extern or using aliases that are potentially hidden by other entities.

```ANTLR
qualified_alias_member
    : identifier '::' identifier type_argument_list?
    ;
```

A *qualified_alias_member* can be used as a *namespace_or_type_name* ([§7.7](basic-concepts.md#77-namespace-and-type-names)) or as the left operand in a *member_access* ([§12.8.7](expressions.md#1287-member-access)).

A *qualified_alias_member* consists of two identifiers, referred to as the left-hand and right-hand identifiers, seperated by the `::` token and optionally followed by a *type_argument_list*. When the left-hand identifier is global then the global namespace is searched for the right-hand identifier. For any other left-hand identifier, that identifier is looked up as an extern or using alias ([§14.4](namespaces.md#144-extern-alias-directives) and [§14.6.2](namespaces.md#1462-using-alias-directives)). A compile-time error occurs if there is no such alias or the alias references a type. If the alias references a namespace then that namespace is searched for the right-hand identifier.

A *qualified_alias_member* has one of two forms:

- `N::I<A₁, ..., Aₑ>`, where `N` and `I` represent identifiers, and `<A₁, ..., Aₑ>` is a type argument list. (`e` is always at least one.)
- `N::I`, where `N` and `I` represent identifiers. (In this case, `e` is considered to be zero.)

Using this notation, the meaning of a *qualified_alias_member* is determined as follows. The namespace searched for the right-hand identifier is subject to the file-local type filtering rules in [§7.7.1](basic-concepts.md#771-general).

- If `N` is the identifier `global`, then the global namespace is searched for `I`:
  - If the global namespace contains a namespace named `I` and `e` is zero, then the *qualified_alias_member* refers to that namespace.
  - Otherwise, if the global namespace contains a non-generic type named `I` and `e` is zero, then the *qualified_alias_member* refers to that type.
  - Otherwise, if the global namespace contains a type named `I` that has `e` type parameters, then the *qualified_alias_member* refers to that type constructed with the given type arguments.
  - Otherwise, the *qualified_alias_member* is undefined and a compile-time error occurs.
- Otherwise, starting with the namespace declaration ([§14.3](namespaces.md#143-namespace-declarations)) immediately containing the *qualified_alias_member* (if any), continuing with each enclosing namespace declaration (if any), and ending with the compilation unit containing the *qualified_alias_member*, the following steps are evaluated until an entity is located:
  - If the namespace declaration or compilation unit contains a *using_alias_directive* that associates N with a type, or when a compilation unit is reached, the program contains a *global_using_alias_directive* that associates `N` with a type, then the *qualified_alias_member* is undefined and a compile-time error occurs.
  - Otherwise, if the namespace declaration or compilation unit contains an *extern_alias_directive* or *using_alias_directive* that associates `N` with a namespace, or when a compilation unit is reached, the program contains a *global_using_alias_directive* that associates `N` with a namespace, then:
    - If the namespace associated with `N` contains a namespace named `I` and `e` is zero, then the *qualified_alias_member* refers to that namespace.
    - Otherwise, if the namespace associated with `N` contains a non-generic type named `I` and `e` is zero, then the *qualified_alias_member* refers to that type.
    - Otherwise, if the namespace associated with `N` contains a type named `I` that has `e` type parameters, then the *qualified_alias_member* refers to that type constructed with the given type arguments.
    - Otherwise, the *qualified_alias_member* is undefined and a compile-time error occurs.
- Otherwise, the *qualified_alias_member* is undefined and a compile-time error occurs.

> *Example*: In the code:
>
> <!-- Example: {template:"standalone-lib-without-using", name:"QualifiedAliasMember1"} -->
> ```csharp
> using S = System.Net.Sockets;
>
> class A
> {
>     public static int x;
> }
>
> class C
> {
>     public void F(int A, object S)
>     {
>         // Use global::A.x instead of A.x
>         global::A.x += A;
>         // Use S::Socket instead of S.Socket
>         S::Socket s = S as S::Socket;
>     }
> }
> ```
>
> the class `A` is referenced with `global::A` and the type `System.Net.Sockets.Socket` is referenced with `S::Socket`. Using `A.x` and `S.Socket` instead would have caused compile-time errors because `A` and `S` would have resolved to the parameters.
>
> *end example*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Note*: The identifier `global` has special meaning only when used as the left-hand identifier of a *qualified_alias_name*. It is not a keyword and it is not itself an alias; it is a contextual keyword ([§6.4.4](lexical-structure.md#644-keywords)). In the code:
>
> <!-- Example: {template:"standalone-lib-without-using", name:"QualifiedAliasMember2", expectedErrors:["CS0246"], ignoredWarnings:["CS0169"]} -->
> ```csharp
> class A { }
>
> class C
> {
>     global.A x; // Error: global is not defined
>     global::A y; // Valid: References A in the global namespace
> }
> ```
>
> using `global.A` causes a compile-time error since there is no entity named `global` in scope. If some entity named global were in scope, then `global` in `global.A` would have resolved to that entity.
>
> Using `global` as the left-hand identifier of a *qualified_alias_member* always causes a lookup in the `global` namespace, even if there is a using alias named `global`. In the code:
>
> <!-- Example: {template:"standalone-lib-without-using", name:"QualifiedAliasMember3", ignoredWarnings:["CS0169","CS0440","CS8981"], additionalFiles:["MyGlobalTypes.cs"]} -->
> ```csharp
> using global = MyGlobalTypes;
>
> class A { }
>
> class C 
> {
>     global.A x; // Valid: References MyGlobalTypes.A
>     global::A y; // Valid: References A in the global namespace
> }
> ```
>
> `global.A` resolves to `MyGlobalTypes.A` and `global::A` resolves to class `A` in the global namespace.
>
> *end note*

### 14.9.2 Uniqueness of aliases

Each compilation unit and namespace body has a separate declaration space for extern aliases and using aliases. Thus, while the name of an extern alias or using alias shall be unique within the set of extern aliases and using aliases declared in the immediately containing compilation unit or namespace body, an alias is permitted to have the same name as a type or namespace as long as it is used only with the `::` qualifier.

> *Example*: In the following:
>
> <!-- Example: {template:"standalone-lib-without-using", name:"UniquenessOfAliases", expectedErrors:["CS0576"], ignoredWarnings:["CS0169"]} -->
> ```csharp
> namespace N
> {
>     public class A {}
>     public class B {}
> }
>
> namespace N
> {
>     using A = System.IO;
>
>     class X
>     {
>         A.Stream s1; // Error, A is ambiguous
>         A::Stream s2; // Ok
>     }
> }
> ```
>
> the name `A` has two possible meanings in the second namespace body because both the class `A` and the using alias `A` are in scope. For this reason, use of `A` in the qualified name `A.Stream` is ambiguous and causes a compile-time error to occur. However, use of `A` with the `::` qualifier is not an error because `A` is looked up only as a namespace alias.
>
> *end example*
