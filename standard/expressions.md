# 12 Expressions

## 12.1 General

An expression is a sequence of operators and operands. This clause defines the syntax, order of evaluation of operands and operators, and meaning of expressions.

An expression *E* is said to ***directly contain*** a subexpression *E₁* if it is not subject to a user-defined conversion [§10.5](conversions.md#105-user-defined-conversions) whose parameter is not of a non-nullable value type, and one of the following conditions holds:

- *E* is *E₁*.
- If *E* is a parenthesized expression `(E₂)`, and *E₂* directly contains *E₁*.
- If *E* is a null-forgiving operator expression `E₂!`, and *E₂* directly contains *E₁*.
- If *E* is a cast expression `(T)E₂`, and the cast does not subject *E₂* to a non-lifted user-defined conversion whose parameter is not of a non-nullable value type, and *E₂* directly contains *E₁*.

## 12.2 Expression classifications

### 12.2.1 General

The result of an expression is classified as one of the following:

- A value. Every value has an associated type.
- A variable. Unless otherwise specified, a variable is explicitly typed and has an associated type, namely the declared type of the variable. An implicitly typed variable has no associated type.
- A null literal. An expression with this classification can be implicitly converted to a reference type or nullable value type.
- An anonymous function. An expression with this classification can be implicitly converted to a compatible delegate type or expression tree type.
- A tuple. Every tuple has a fixed number of elements, each with an expression and an optional tuple element name.
- A property access. Every property access has an associated type, namely the type of the property. Furthermore, a property access may have an associated instance expression. When an accessor of an instance property access is invoked, the result of evaluating the instance expression becomes the instance represented by `this` ([§12.8.14](expressions.md#12814-this-access)).
- An indexer access. Every indexer access has an associated type, namely the element type of the indexer. Furthermore, an indexer access has an associated instance expression and an associated argument list. When an accessor of an indexer access is invoked, the result of evaluating the instance expression becomes the instance represented by `this` ([§12.8.14](expressions.md#12814-this-access)), and the result of evaluating the argument list becomes the parameter list of the invocation.
- Nothing. This occurs when the expression is an invocation of a method with a return type of `void`. An expression classified as nothing is only valid in the context of a *statement_expression* ([§13.7](statements.md#137-expression-statements)) or as the body of a *lambda_expression* ([§12.22](expressions.md#1222-anonymous-function-expressions)).

For expressions which occur as subexpressions of larger expressions, with the noted restrictions, the result can also be classified as one of the following:

- A namespace. An expression with this classification can only appear as the left-hand side of a *member_access* ([§12.8.7](expressions.md#1287-member-access)). In any other context, an expression classified as a namespace causes a compile-time error.
- A type. An expression with this classification can only appear as the left-hand side of a *member_access* ([§12.8.7](expressions.md#1287-member-access)). In any other context, an expression classified as a type causes a compile-time error.
- A method group, which is a set of overloaded methods resulting from a member lookup ([§12.5](expressions.md#125-member-lookup)). A method group may have an associated instance expression and an associated type argument list. When an instance method is invoked, the result of evaluating the instance expression becomes the instance represented by `this` ([§12.8.14](expressions.md#12814-this-access)). A method group is permitted in an *invocation_expression* ([§12.8.10](expressions.md#12810-invocation-expressions)) or a *delegate_creation_expression* ([§12.8.18.5](expressions.md#128185-delegate-creation-expressions)), and can be implicitly converted to a compatible delegate type ([§10.8](conversions.md#108-method-group-conversions)). In any other context, an expression classified as a method group causes a compile-time error.
- An event access. Every event access has an associated type, namely the type of the event. Furthermore, an event access may have an associated instance expression. An event access may appear as the left operand of the `+=` and `-=` operators ([§12.24.6](expressions.md#12246-event-assignment)). In any other context, an expression classified as an event access causes a compile-time error. When an accessor of an instance event access is invoked, the result of evaluating the instance expression becomes the instance represented by `this` ([§12.8.14](expressions.md#12814-this-access)).
- A throw expression, which may be used in several contexts to throw an exception in an expression. A throw expression may be converted by an implicit conversion to any type.

A property access or indexer access is always reclassified as a value by performing an invocation of the get accessor or the set accessor. The particular accessor is determined by the context of the property or indexer access: If the access is the target of an assignment, the set accessor is invoked to assign a new value ([§12.24.2](expressions.md#12242-simple-assignment)). Otherwise, the get accessor is invoked to obtain the current value ([§12.2.2](expressions.md#1222-values-of-expressions)).

An ***instance accessor*** is a property access on an instance, an event access on an instance, or an indexer access.

### 12.2.2 Values of expressions

Most of the constructs that involve an expression ultimately require the expression to denote a ***value***. In such cases, if the actual expression denotes a namespace, a type, a method group, or nothing, a compile-time error occurs. However, if the expression denotes a property access, an indexer access, a tuple literal, or a variable, the value of the property, indexer, tuple literal, or variable is implicitly substituted:

- The value of a variable is simply the value currently stored in the storage location identified by the variable. A variable shall be considered definitely assigned ([§9.4](variables.md#94-definite-assignment)) before its value can be obtained, or otherwise a compile-time error occurs.
- The value of a property access expression is obtained by invoking the get accessor of the property. If the property has no get accessor, a compile-time error occurs. Otherwise, a function member invocation ([§12.6.6](expressions.md#1266-function-member-invocation)) is performed, and the result of the invocation becomes the value of the property access expression.
- The value of an indexer access expression is obtained by invoking the get accessor of the indexer. If the indexer has no get accessor, a compile-time error occurs. Otherwise, a function member invocation ([§12.6.6](expressions.md#1266-function-member-invocation)) is performed with the argument list associated with the indexer access expression, and the result of the invocation becomes the value of the indexer access expression.
- The value of a tuple literal with a type is obtained by evaluating each of its element expressions in order from left to right ([§12.8.6](expressions.md#1286-tuple-literals)). It is an error to obtain the value of a tuple literal that does not have a type.

## 12.3 Static and Dynamic Binding

### 12.3.1 General

***Binding*** is the process of determining what an operation refers to, based on the type or value of expressions (arguments, operands, receivers). For instance, the binding of a method call is determined based on the type of the receiver and arguments. The binding of an operator is determined based on the type of its operands.

In C# the binding of an operation is usually determined at compile-time, based on the compile-time type of its subexpressions. Likewise, if an expression contains an error, the error is detected and reported at compile time. This approach is known as ***static binding***.

However, if an expression is a *dynamic expression* (i.e., has the type `dynamic`) this indicates that any binding that it participates in should be based on its run-time type rather than the type it has at compile-time. The binding of such an operation is therefore deferred until the time where the operation is to be executed during the running of the program. This is referred to as ***dynamic binding***.

When an operation is dynamically bound, little or no checking is performed by at compile time. Instead if the run-time binding fails, errors are reported as exceptions at run-time.

The following operations in C# are subject to binding:

- Member access: `e.M`
- Method invocation: `e.M(e₁,...,eᵥ)`
- Delegate invocation: `e(e₁,...,eᵥ)`
- Element access: `e[e₁,...,eᵥ]`
- Object creation: new `C(e₁,...,eᵥ)`
- Overloaded unary operators: `+`, `-`, `!` (logical negation only), `~`, `++`, `--`, `true`, `false`
- Overloaded binary operators: `+`, `-`, `*`, `/`, `%`, `&`, `&&`, `|`, `||`, `??`, `^`, `<<`, `>>`, `>>>` (static binding only), `==`, `!=`, `>`, `<`, `>=`, `<=`
- Assignment operators: `=`, `= ref`, `+=`, `-=`, `*=`, `/=`, `%=`, `&=`, `|=`, `^=`, `<<=`, `>>=`, `>>>=` (static binding only), `??=`
- Implicit and explicit conversions

When no dynamic expressions are involved, C# defaults to static binding, which means that the compile-time types of subexpressions are used in the selection process. However, when one of the subexpressions in the operations listed above is a dynamic expression, the operation is instead dynamically bound.

It is a compile time error if a method invocation is dynamically bound and any of the parameters, including the receiver, are input parameters.

### 12.3.2 Binding-time

Static binding takes place at compile-time, whereas dynamic binding takes place at run-time. In the following subclauses, the term ***binding-time*** refers to either compile-time or run-time, depending on when the binding takes place.

> *Example*: The following illustrates the notions of static and dynamic binding and of binding-time:
>
> <!-- Example: {template:"code-in-main", name:"BindingTime", expectedOutput:["5","5","5"]} -->
> ```csharp
> object o = 5;
> dynamic d = 5;
> Console.WriteLine(5); // static binding to Console.WriteLine(int)
> Console.WriteLine(o); // static binding to Console.WriteLine(object)
> Console.WriteLine(d); // dynamic binding to Console.WriteLine(int)
> ```
>
> The first two calls are statically bound: the overload of `Console.WriteLine` is picked based on the compile-time type of their argument. Thus, the binding-time is *compile-time*.
>
> The third call is dynamically bound: the overload of `Console.WriteLine` is picked based on the run-time type of its argument. This happens because the argument is a dynamic expression – its compile-time type is dynamic. Thus, the binding-time for the third call is *run-time*.
>
> *end example*

### 12.3.3 Dynamic binding

**This subclause is informative.**

Dynamic binding allows C# programs to interact with dynamic objects, i.e., objects that do not follow the normal rules of the C# type system. Dynamic objects may be objects from other programming languages with different types systems, or they may be objects that are programmatically set up to implement their own binding semantics for different operations.

The mechanism by which a dynamic object implements its own semantics is implementation-defined. A given interface – again implementation-defined – is implemented by dynamic objects to signal to the C# run-time that they have special semantics. Thus, whenever operations on a dynamic object are dynamically bound, their own binding semantics, rather than those of C# as specified in this specification, take over.

While the purpose of dynamic binding is to allow interoperation with dynamic objects, C# allows dynamic binding on all objects, whether they are dynamic or not. This allows for a smoother integration of dynamic objects, as the results of operations on them are not always dynamic objects, but are still of a type unknown to the programmer at compile-time. Also, dynamic binding can help eliminate error-prone reflection-based code even when no objects involved are dynamic objects.

### 12.3.4 Types of subexpressions

When an operation is statically bound, the type of a subexpression (e.g., a receiver, and argument, an index or an operand) is always considered to be the compile-time type of that expression.

When an operation is dynamically bound, the type of a subexpression is determined in different ways depending on the compile-time type of the subexpression:

- A subexpression of compile-time type dynamic is considered to have the type of the actual value that the expression evaluates to at run-time
- A subexpression whose compile-time type is a type parameter is considered to have the type which the type parameter is bound to at run-time
- Otherwise, the subexpression is considered to have its compile-time type.

## 12.4 Operators

### 12.4.1 General

Expressions are constructed from operands and operators. The operators of an expression indicate which operations to apply to the operands.

> *Example*: Examples of operators include `+`, `-`, `*`, `/`, and `new`. Examples of operands include literals, fields, local variables, and expressions. *end example*

There are three kinds of operators:

- Unary operators. The unary operators take one operand and use either prefix notation (such as `–x`) or postfix notation (such as `x++`).
- Binary operators. The binary operators take two operands and all use infix notation (such as `x + y`).
- Ternary operator. Only one ternary operator, `?:`, exists; it takes three operands and uses infix notation (`c ? x : y`).

The order of evaluation of operators in an expression is determined by the *precedence* and *associativity* of the operators ([§12.4.2](expressions.md#1242-operator-precedence-and-associativity)).

Operands in an expression are evaluated from left to right.

> *Example*: In `F(i) + G(i++) * H(i)`, method `F` is called using the old value of `i`, then method `G` is called with the old value of `i`, and, finally, method `H` is called with the new value of i. This is separate from and unrelated to operator precedence. *end example*

Certain operators can be ***overloaded***. Operator overloading ([§12.4.3](expressions.md#1243-operator-overloading)) permits user-defined operator implementations to be specified for operations where one or both of the operands are of a user-defined class or struct type.

### 12.4.2 Operator precedence and associativity

When an expression contains multiple operators, the ***precedence*** of the operators controls the order in which the individual operators are evaluated.

> *Note*: For example, the expression `x + y * z` is evaluated as `x + (y * z)` because the `*` operator has higher precedence than the binary `+` operator. *end note*

The precedence of an operator is established by the definition of its associated grammar production.

> *Note*: For example, an *additive_expression* consists of a sequence of *multiplicative_expression*s separated by `+` or `-` operators, thus giving the `+` and `-` operators lower precedence than the `*`, `/`, and `%` operators. *end note*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Note*: The following table summarizes all operators in order of precedence from highest to lowest:
>
> |  **Subclause**      | **Category**                     | **Operators**                                          |
> |  -----------------  | -------------------------------  | -------------------------------------------------------|
> |  [§12.8](expressions.md#128-primary-expressions)              | Primary                          | `x.y` `x?.y` `f(x)` `a[x]` `a?[x]` `x++` `x--` `x!` `new` `typeof` `default` `checked` `unchecked` `delegate` `stackalloc`  |
> |  [§12.9](expressions.md#129-unary-operators)              | Unary                            | `+` `-` `!x` `~` `^` `++x` `--x` `(T)x` `await x` |
> |  [§12.11](expressions.md#1211-range-operator) | Range | `..` |
> |  [§12.12](expressions.md#1212-switch-expression)                                   | Switch                           | `switch { … }` |
> |  [§12.13](expressions.md#1213-arithmetic-operators)              | Multiplicative                   | `*` `/` `%` |
> |  [§12.13](expressions.md#1213-arithmetic-operators)              | Additive                         | `+` `-` |
> |  [§12.14](expressions.md#1214-shift-operators)             | Shift                            | `<<` `>>` `>>>` |
> |  [§12.15](expressions.md#1215-relational-and-type-testing-operators)             | Relational and type-testing      | `<` `>` `<=` `>=` `is` `as` |
> |  [§12.15](expressions.md#1215-relational-and-type-testing-operators)             | Equality                         | `==` `!=` |
> |  [§12.16](expressions.md#1216-logical-operators)             | Logical AND                      | `&`  |
> |  [§12.16](expressions.md#1216-logical-operators)             | Logical XOR                      | `^`  |
> |  [§12.16](expressions.md#1216-logical-operators)             | Logical OR                       | `\|`  |
> |  [§12.17](expressions.md#1217-conditional-logical-operators)             | Conditional AND                  | `&&`  |
> |  [§12.17](expressions.md#1217-conditional-logical-operators)             | Conditional OR                   | `\|\|`  |
> |  [§12.18](expressions.md#1218-the-null-coalescing-operator) and [§12.19](expressions.md#1219-the-throw-expression-operator)             | Null coalescing and throw expression                  | `??`  `throw x`  |
> |  [§12.21](expressions.md#1221-conditional-operator)             | Conditional                      | `?:`   |
> |  [§12.24](expressions.md#1224-assignment-operators) and [§12.22](expressions.md#1222-anonymous-function-expressions)  | Assignment and lambda expression | `=` `= ref` `*=` `/=` `%=` `+=` `-=` `<<=` `>>=` `>>>=` `&=` `^=` `\|=` `=>`  `??=` |
>
> *end note*

When an operand occurs between two operators with the same precedence, the ***associativity*** of the operators controls the order in which the operations are performed:

- Except for the assignment operators, the range operator, and the null coalescing operator, all binary operators are ***left-associative***, meaning that operations are performed from left to right.
    > *Example*: `x + y + z` is evaluated as `(x + y) + z`. *end example*
- The assignment operators, the null coalescing operator and the conditional operator (`?:`) are ***right-associative***, meaning that operations are performed from right to left.
    > *Example*: `x = y = z` is evaluated as `x = (y = z)`. *end example*
- The range operator is ***non-associative***, meaning that neither the left nor right operand of a range operator may be a *range_expression*.
    > *Example*: Both `x..y..z` and `x..(y..z)` are invalid as `..` is non-associative. *end example*

Precedence and associativity can be controlled using parentheses.

> *Example*: `x + y * z` first multiplies `y` by `z` and then adds the result to `x`, but `(x + y) * z` first adds `x` and `y` and then multiplies the result by `z`. *end example*

### 12.4.3 Operator overloading

All unary and binary operators have predefined implementations. In addition, user-defined implementations can be introduced by including operator declarations ([§15.10](classes.md#1510-operators)) in classes and structs. Non-extension user-defined operator implementations take precedence over predefined operator implementations. When neither provides an applicable operator, extension operators ([§15.14.6](classes.md#15146-extension-operators)) are considered, as described in [§12.4.4](expressions.md#1244-unary-operator-overload-resolution) and [§12.4.6](expressions.md#1246-binary-operator-overload-resolution).

The ***overloadable unary operator***s are:

> `+  -  !` (logical negation only) `~  ++  --  true  false`

A newer, alternate approach to explicit overloading of `++` and `--` is discussed in [§15.10.5](classes.md#15105-increment-operators).

Only the operators listed above can be overloaded. In particular, it is not possible to overload the null-forgiving operator (postfix `!`, [§12.8.9](expressions.md#1289-null-forgiving-expressions)) or the unary index from-end operator (prefix `^`, ([§12.9.6](expressions.md#1296-index-from-end-operator))).

> *Note*: Although `true` and `false` are not used explicitly in expressions (and therefore are not included in the precedence table in [§12.4.2](expressions.md#1242-operator-precedence-and-associativity)), they are considered operators because they are invoked in several expression contexts: Boolean expressions ([§12.27](expressions.md#1227-boolean-expressions)) and expressions involving the conditional ([§12.21](expressions.md#1221-conditional-operator)) and conditional logical operators ([§12.17](expressions.md#1217-conditional-logical-operators)). *end note*

The ***overloadable binary operator***s are:

> `+  -  *  /  %  &  |  ^  <<  >>  >>>  ==  !=  >  <  <=  >=  «op»=`

Only the operators listed above can be overloaded. In particular, it is not possible to overload member access, method invocation, or the `..`, `=`, `&&`, `||`, `??`, `?:`, `=>`, `checked`, `unchecked`, `new`, `typeof`, `default`, `as`, and `is` operators.

When a binary operator is overloaded, the corresponding compound assignment operator, if any, is also implicitly overloaded. Explicit overloading of a compound assignment operator is discussed in [§15.10.6](classes.md#15106-compound-assignment-operators).

> *Example*: An overload of operator `*` is also an overload of operator `*=`. This is described further in [§12.24](expressions.md#1224-assignment-operators). *end example*

The assignment operator itself `(=)` cannot be overloaded. An assignment always performs a simple store of a value into a variable ([§12.24.2](expressions.md#12242-simple-assignment)).

Cast operations, such as `(T)x`, are overloaded by providing user-defined conversions ([§10.5](conversions.md#105-user-defined-conversions)).

> *Note*: User-defined conversions do not affect the behavior of the `is` or `as` operators. *end note*

Element access, such as `a[x]`, is not considered an overloadable operator. Instead, user-defined indexing is supported through indexers ([§15.9](classes.md#159-indexers)).

In expressions, operators are referenced using operator notation, and in declarations, operators are referenced using functional notation. The following table shows the relationship between operator and functional notations for unary and binary operators. In the first entry, «op» denotes any overloadable unary prefix operator. In the second entry, «op» denotes the unary postfix `++` and `--` operators. In the third entry, «op» denotes any overloadable binary operator.

> *Note*: For an example of overloading the `++` and `--` operators see [§15.10.2](classes.md#15102-unary-operators). *end note*

  |**Operator notation**  | **Functional notation**  |
  |---------------------- | -------------------------|
  |`«op» x`               | `operator «op»(x)`       |
  |`x «op»`               | `operator «op»(x)`       |
  |`x «op» y`             | `operator «op»(x, y)`    |

For user-defined operator declarations outside extension blocks, at least one of the parameters shall be of the class or struct type that contains the operator declaration. For extension operators, the requirements in [§15.14.6](classes.md#15146-extension-operators) apply instead.

> *Note*: Thus, an operator declared outside an extension block cannot have the same signature as a predefined operator. *end note*

User-defined operator declarations cannot modify the syntax, precedence, or associativity of an operator.

> *Example*: The `/` operator is always a binary operator, always has the precedence level specified in [§12.4.2](expressions.md#1242-operator-precedence-and-associativity), and is always left-associative. *end example*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Note*: While it is possible for a user-defined operator to perform any computation it pleases, implementations that produce results other than those that are intuitively expected are strongly discouraged. For example, an implementation of operator `==` should compare the two operands for equality and return an appropriate `bool` result. *end note*

The descriptions of individual operators in [§12.9](expressions.md#129-unary-operators) through [§12.24](expressions.md#1224-assignment-operators) specify the predefined implementations of the operators and any additional rules that apply to each operator. The descriptions make use of the terms ***unary operator overload resolution***, ***binary operator overload resolution***, ***numeric promotion***, and lifted operator definitions of which are found in the following subclauses.

### 12.4.4 Unary operator overload resolution

#### 12.4.4.1 General

Instance increment operator overload resolution is specified in [§12.4.4.2](expressions.md#12442-instance-increment-operator-overload-resolution).

An operation of the form `«op» x` or `x «op»`, where «op» is an overloadable unary operator, and `x` is an expression of type `X`, is processed as follows:

- The set of class or struct candidate user-defined operators provided by `X` for the operation `operator «op»(x)` is determined using [§12.4.7](expressions.md#1247-candidate-user-defined-operators). If that set is empty, the interface candidates provided by `X` are used instead.
- If the set of candidate user-defined operators is not empty, then this becomes the set of candidate operators for the operation. Otherwise, the predefined unary `operator «op»` implementations, including their lifted forms, become the set of candidate operators for the operation. The predefined implementations of a given operator are specified in the description of the operator. The predefined operators provided by an enum or delegate type are only included in this set when the binding-time type—or the underlying type if it is a nullable type—of either operand is the enum or delegate type.
- If none of these candidates is applicable, extension operator lookup ([§15.14.6](classes.md#15146-extension-operators)) is performed, and its result is the result of unary operator overload resolution.
- The overload resolution rules of [§12.6.4](expressions.md#1264-overload-resolution) are applied to the set of candidate operators to select the best operator with respect to the argument list `(x)`, and this operator becomes the result of the overload resolution process. If overload resolution fails to select a single best operator, a binding-time error occurs.

#### 12.4.4.2 Instance increment operator overload resolution

An operation of the form `«op» x` or `x «op»`, where «op» is an overloadable instance increment operator, and `x` is an expression of type `X`, is processed as follows:

- The set of candidate user-defined operators provided by `X` for the operation `operator «op»(x)` is determined using the rules of candidate instance increment operators ([§12.4.4.3](expressions.md#12443-candidate-instance-increment-operators)).
- If the set of candidate user-defined operators is not empty, then this becomes the set of candidate operators for the operation. Otherwise, overload resolution yields no result and the process stops.
- The overload resolution rules ([§12.6.4](expressions.md#1264-overload-resolution)) are applied to the set of candidate operators to select the best operator, and this operator becomes the result of the overload resolution process. If overload resolution fails to select a single best operator, a binding-time error occurs.

#### 12.4.4.3 Candidate instance increment operators

Given a type `T` and an operation `«op»`, where `«op»` is an overloadable instance increment operator, the set of candidate user-defined operators provided by `T` is determined as follows:

- In an `unchecked` evaluation context, it is a group of operators that would be produced by the member lookup process ([§12.5.1](expressions.md#1251-general)) when only instance `operator «op»()` operators were considered matching the target name `N`.
- In a `checked` evaluation context, it is a group of operators that would be produced by the member lookup process when only instance `operator «op»()` and instance `operator checked «op»()` operators were considered matching the target name `N`. The `operator «op»()` operators that have pair-wise matching `operator checked «op»()` declarations are excluded from the group.

### 12.4.5 Evaluation of instance increment and compound assignment operators

The target of a selected instance increment or compound assignment operator shall be a writable variable. The operation is evaluated as follows:

- The target expression `x` is evaluated once to produce a variable `v`. That same variable is used for any subsequent assignment.
- If the type of `x` is a reference type, including a type parameter whose type argument is a reference type, the value of `v` is saved as `x₀`. The operator is invoked on `x₀`, with the right operand as its argument for a compound assignment. If the result is used, `x₀` becomes the result.
- Otherwise, if the result is used, the value of `v` is copied to a temporary variable `x₀`. The operator is invoked on `x₀`, with the right operand as its argument for a compound assignment. On normal completion, `x₀` is assigned to `v` and becomes the result.
- Otherwise, the operator is invoked on `v`, with the right operand as its argument for a compound assignment.

Invocation follows the rules of function member invocation ([§12.6.6](expressions.md#1266-function-member-invocation)), including receiver and argument evaluation. The right operand is evaluated after the target and before the operator body is executed. Invocation on a null instance throws `System.NullReferenceException`. No target expression or constituent expression is reevaluated to perform the invocation or the subsequent assignment. When used, the result is a value of the type of `x`.

### 12.4.6 Binary operator overload resolution

An operation of the form `x «op» y`, where «op» is an overloadable binary operator, `x` is an expression of type `X`, and `y` is an expression of type `Y`, is processed as follows:

- The set of class or struct candidate user-defined operators provided by `X` and `Y` for the operation `operator «op»(x, y)` is determined using [§12.4.7](expressions.md#1247-candidate-user-defined-operators). If their union is empty, the union of the interface candidates provided by `X` and `Y` is used instead. For shift operators, only `X` provides candidates in either phase. For the combined set, candidates are merged as follows:
  - If `X` and `Y` are identity convertible, or if `X` and `Y` are derived from a common base type, then shared candidate operators only occur in the combined set once.
  - If there is an identity conversion between `X` and `Y`, an operator `«op»Y` provided by `Y` has the same return type as an `«op»X` provided by `X` and the operand types of `«op»Y` have an identity conversion to the corresponding operand types of `«op»X` then only `«op»X` occurs in the set.
- If the set of candidate user-defined operators is not empty, then this becomes the set of candidate operators for the operation. Otherwise, the predefined binary `operator «op»` implementations, including their lifted forms, become the set of candidate operators for the operation. The predefined implementations of a given operator are specified in the description of the operator. For predefined enum and delegate operators, the only operators considered are those provided by an enum or delegate type that is the binding-time type of one of the operands.
- If none of these candidates is applicable, extension operator lookup ([§15.14.6](classes.md#15146-extension-operators)) is performed, and its result is the result of binary operator overload resolution.
- The overload resolution rules of [§12.6.4](expressions.md#1264-overload-resolution) are applied to the set of candidate operators to select the best operator with respect to the argument list `(x, y)`, and this operator becomes the result of the overload resolution process. If overload resolution fails to select a single best operator, a binding-time error occurs.

### 12.4.7 Candidate user-defined operators

Given a type `T` and an operation `operator «op»(A)`, where «op» is an overloadable operator and `A` is an argument list, the set of class or struct candidate user-defined operators provided by `T` for operator `«op»(A)` is determined as follows:

- Determine the type `T₀`. If `T` is a nullable value type, `T₀` is its underlying type; otherwise, `T₀` is equal to `T`.
- If `T₀` is a type parameter, replace it with its effective base class ([§15.2.5](classes.md#1525-type-parameter-constraints)). If `T₀` is an interface, the class or struct candidate set is empty.
- Otherwise:
  - Find the set of user-defined operators, `U`. This set consists of:
    - In an `unchecked` evaluation context, all non-explicitly implemented regular `operator «op»` declarations in `T₀`.
    - In a `checked` evaluation context, all non-explicitly implemented checked and regular `operator «op»` declarations in `T₀` (see [§15.10.1](classes.md#15101-general)) except regular declarations that have a pair-wise matching checked operator declaration.
  - For all operators in `U` and all lifted forms of such operators, if at least one operator is applicable ([§12.6.4.2](expressions.md#12642-applicable-function-member)) with respect to the argument list `A`, then the set of candidate operators consists of all such applicable operators.
  - Otherwise, if `T₀` is `object`, the set of candidate operators is empty.
  - Otherwise, repeat the class or struct candidate search with the direct base class of `T₀`.

The set of interface candidates provided by `T` is determined as follows:

- If `T` is a type parameter, let `D` be its effective interface set ([§15.2.5](classes.md#1525-type-parameter-constraints)) together with all base interfaces of those interfaces. If `T` is an interface, let `D` consist of `T` and all its base interfaces. Otherwise, the interface candidate set is empty.
- For each interface `I` in `D`, determine the applicable `operator «op»` declarations in `I`, including their lifted forms. Abstract and virtual declarations are considered only when `T` is a type parameter. Explicit interface member implementations are not candidates.
- The candidate set is the union of those applicable operators, excluding operators declared in a base interface of an interface in `D` that declares an applicable operator for this operation. An inapplicable declaration does not exclude base-interface candidates.

An abstract or virtual operator selected through a type parameter invokes the implementation for the type argument as specified in [§12.8.7](expressions.md#1287-member-access).

### 12.4.8 Numeric promotions

#### 12.4.8.1 General

**This subclause is informative.**

[§12.4.8](expressions.md#1248-numeric-promotions) and its subclauses are a summary of the combined effect of:

- the rules for implicit numeric conversions ([§10.2.3](conversions.md#1023-implicit-numeric-conversions));
- the rules for better conversion ([§12.6.4.7](expressions.md#12647-better-conversion-target)); and
- the available arithmetic ([§12.13](expressions.md#1213-arithmetic-operators)), relational ([§12.15](expressions.md#1215-relational-and-type-testing-operators)), and integral logical ([§12.16.2](expressions.md#12162-integer-logical-operators)) operators.

Numeric promotion consists of automatically performing certain implicit conversions of the operands of the predefined unary and binary numeric operators. Numeric promotion is not a distinct mechanism, but rather an effect of applying overload resolution to the predefined operators. Numeric promotion specifically does not affect evaluation of user-defined operators, although user-defined operators can be implemented to exhibit similar effects.

As an example of numeric promotion, consider the predefined implementations of the binary `*` operator:

```csharp
int operator *(int x, int y);
uint operator *(uint x, uint y);
nint operator *(nint x, nint y);
nuint operator *(nuint x, nuint y);
long operator *(long x, long y);
ulong operator *(ulong x, ulong y);
float operator *(float x, float y);
double operator *(double x, double y);
decimal operator *(decimal x, decimal y);
```

When overload resolution rules ([§12.6.4](expressions.md#1264-overload-resolution)) are applied to this set of operators, the effect is to select the first of the operators for which implicit conversions exist from the operand types.

> *Example*: For the operation `b * s`, where `b` is a `byte` and `s` is a `short`, overload resolution selects `operator *(int, int)` as the best operator. Thus, the effect is that `b` and `s` are converted to `int`, and the type of the result is `int`. Likewise, for the operation `i * d`, where `i` is an `int` and `d` is a `double`, `overload` resolution selects `operator *(double, double)` as the best operator. *end example*

**End of informative text.**

#### 12.4.8.2 Unary numeric promotions

**This subclause is informative.**

Unary numeric promotion occurs for the operands of the predefined `+`, `-`, and `~` unary operators. Unary numeric promotion simply consists of converting operands of type `sbyte`, `byte`, `short`, `ushort`, or `char` to type `int`. Additionally, for the unary `-` operator, unary numeric promotion converts operands of type `uint` to type `long`.

**End of informative text.**

#### 12.4.8.3 Binary numeric promotions

**This subclause is informative.**

Binary numeric promotion occurs for the operands of the predefined `+`, `-`, `*`, `/`, `%`, `&`, `|`, `^`, `==`, `!=`, `>`, `<`, `>=`, and `<=` binary operators. Binary numeric promotion implicitly converts both operands to a common type which, in case of the non-relational operators, also becomes the result type of the operation. For each conversion described below, if the operand already has the target type, no conversion is required. Otherwise, if no implicit numeric conversion exists, a binding-time error occurs. Binary numeric promotion consists of applying the following rules, in the order they appear here:

- If either operand is of type `decimal`, the other operand is converted to type `decimal`.
- Otherwise, if either operand is of type `double`, the other operand is converted to type `double`.
- Otherwise, if either operand is of type `float`, the other operand is converted to type `float`.
- Otherwise, if either operand is of type `ulong`, the other operand is converted to type `ulong`.
- Otherwise, if either operand is of type `nuint`, the other operand is converted to type `nuint`.
- Otherwise, if either operand is of type `long`, the other operand is converted to type `long`.
- Otherwise, if either operand is of type `uint` and the other operand is of type `sbyte`, `short`, `int`, or `nint`, both operands are converted to type `long`.
- Otherwise, if either operand is of type `uint`, the other operand is converted to type `uint`.
- Otherwise, if either operand is of type `nint`, the other operand is converted to type `nint`.
- Otherwise, both operands are converted to type `int`.

> *Note*: The first rule disallows any operations that mix the `decimal` type with the `double` and `float` types. The rule follows from the fact that there are no implicit conversions between the `decimal` type and the `double` and `float` types. *end note*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Note*: Also note that it is not possible for an operand to be of type `ulong` when the other operand is of a signed integral type. The reason is that no integral type exists that can represent the full range of `ulong` as well as the signed integral types. *end note*

In both of the above cases, a cast expression can be used to explicitly convert one operand to a type that is compatible with the other operand.

> *Example*: In the following code
>
> <!-- Example: {template:"standalone-console-without-using", name:"BinaryNumericPromotions1", expectedErrors:["CS0019"], ignoredWarnings:["CS8321"]} -->
> ```csharp
> decimal AddPercent(decimal x, double percent) =>
>     x * (1.0 + percent / 100.0);
> ```
>
> a binding-time error occurs because a `decimal` cannot be multiplied by a `double`. The error is resolved by explicitly converting the second operand to `decimal`, as follows:
>
> <!-- Example: {template:"standalone-console-without-using", name:"BinaryNumericPromotions2", expectedWarnings:["CS8321"]} -->
> ```csharp
> decimal AddPercent(decimal x, double percent) =>
>     x * (decimal)(1.0 + percent / 100.0);
> ```
>
> *end example*

**End of informative text.**

### 12.4.9 Lifted operators

A ***lifted operator*** permits predefined and user-defined operators that operate on a non-nullable value type to also be used with the nullable form of that type. Lifted operators are constructed from predefined and user-defined operators that meet certain requirements, as described in the following:

- For the unary operators `+`, `++`, `-`, `--`, `!` (logical negation), `^`, and `~`, a lifted form of an operator exists if the operand and result types are both non-nullable value types. The lifted form is constructed by adding a single `?` modifier to the operand and result types. The lifted operator produces a `null` value if the operand is `null`. Otherwise, the lifted operator unwraps the operand, applies the underlying operator, and wraps the result.
- For the binary operators `+`, `-`, `*`, `/`, `%`, `&`, `|`, `^`, `..`, `<<`, `>>`, and `>>>`, a lifted form of an operator exists if the operand and result types are all non-nullable value types. The lifted form is constructed by adding a single `?` modifier to each operand and result type. The lifted operator produces a `null` value if one or both operands are `null` (an exception being the `&` and `|` operators of the `bool?` type, as described in [§12.16.5](expressions.md#12165-nullable-boolean--and--operators)). Otherwise, the lifted operator unwraps the operands, applies the underlying operator, and wraps the result.
- For the equality operators `==` and `!=`, a lifted form of an operator exists if the operand types are both non-nullable value types and if the result type is `bool`. The lifted form is constructed by adding a single `?` modifier to each operand type. The lifted operator considers two `null` values equal, and a `null` value unequal to any non-`null` value. If both operands are non-`null`, the lifted operator unwraps the operands and applies the underlying operator to produce the `bool` result.
- For the relational operators `<`, `>`, `<=`, and `>=`, a lifted form of an operator exists if the operand types are both non-nullable value types and if the result type is `bool`. The lifted form is constructed by adding a single `?` modifier to each operand type. The lifted operator produces the value `false` if one or both operands are `null`. Otherwise, the lifted operator unwraps the operands and applies the underlying operator to produce the `bool` result.

## 12.5 Member lookup

### 12.5.1 General

A member lookup is the process whereby the meaning of a name in the context of a type is determined. A member lookup can occur as part of evaluating a *simple_name* ([§12.8.4](expressions.md#1284-simple-names)) or a *member_access* ([§12.8.7](expressions.md#1287-member-access)) in an expression. If the *simple_name* or *member_access* occurs as the *primary_expression* of an *invocation_expression* ([§12.8.10.2](expressions.md#128102-method-invocations)), the member is said to be *invoked*.

Lookup of namespace members follows [§7.7.1](basic-concepts.md#771-general) and [§12.8.7](expressions.md#1287-member-access), including the file-local type filtering rules.

If a member is a method or event, or if it is a constant, field or property of either a delegate type ([§21](delegates.md#21-delegates)) or the type `dynamic` ([§8.2.4](types.md#824-the-dynamic-type)), then the member is said to be *invocable.*

Member lookup considers not only the name of a member but also the number of type parameters the member has and whether the member is accessible. For the purposes of member lookup, generic methods and nested generic types have the number of type parameters indicated in their respective declarations and all other members have zero type parameters.

A member lookup of a name `N` with `K` type arguments in a type `T` is processed as follows:

- First, a set of accessible members named `N` is determined:
  - If `T` is a type parameter, then the set is the union of the sets of accessible members named `N` in its effective base class and effective interface set ([§15.2.5](classes.md#1525-type-parameter-constraints)), including their inherited members. This includes static abstract and virtual interface members.
  - Otherwise, the set consists of all accessible ([§7.4](basic-concepts.md#74-member-access)) members named `N` in `T`, including inherited members and the accessible members named `N` in `object`. If `T` is a constructed type, the set of members is obtained by substituting type arguments as described in [§15.3.3](classes.md#1533-members-of-constructed-types). Members that include an `override` modifier are excluded from the set.
- Next, if `K` is zero, all nested types whose declarations include type parameters are removed. If `K` is not zero, all members with a different number of type parameters are removed. When `K` is zero, methods having type parameters are not removed, since the type inference process ([§12.6.3](expressions.md#1263-type-inference)) might be able to infer the type arguments.
- Next, if the member is invoked, all non-invocable members are removed from the set.
- Next, members that are hidden by other members are removed from the set. For every member `S.M` in the set, where `S` is the type in which the member `M` is declared, the following rules are applied:
  - If `M` is a constant, field, property, event, or enumeration member, then all members declared in a base type of `S` are removed from the set.
  - If `M` is a type declaration, then all non-types declared in a base type of `S` are removed from the set, and all type declarations with the same number of type parameters as `M` declared in a base type of `S` are removed from the set.
  - If `M` is a method, then all non-method members declared in a base type of `S` are removed from the set.
- Next, interface members that are hidden by class members are removed from the set. This step only has an effect if `T` is a type parameter and `T` has both an effective base class other than `object` and a non-empty effective interface set ([§15.2.5](classes.md#1525-type-parameter-constraints)). For every member `S.M` in the set, where `S` is the type in which the member `M` is declared, the following rules are applied if `S` is a class declaration other than `object`:
  - If `M` is a constant, field, property, event, enumeration member, or type declaration, then all members declared in an interface declaration are removed from the set.
  - If `M` is a method, then all non-method members declared in an interface declaration are removed from the set, and all methods with the same signature as `M` declared in an interface declaration are removed from the set.
- Finally, having removed hidden members, the result of the lookup is determined:
  - If the set consists of a single member that is not a method, then this member is the result of the lookup.
  - Otherwise, if the set contains only methods, then this group of methods is the result of the lookup.
  - Otherwise, the lookup is ambiguous, and a binding-time error occurs.

For member lookups in types other than type parameters and interfaces, and member lookups in interfaces that are strictly single-inheritance (each interface in the inheritance chain has exactly zero or one direct base interface), the effect of the lookup rules is simply that derived members hide base members with the same name or signature. Such single-inheritance lookups are never ambiguous. The ambiguities that can possibly arise from member lookups in multiple-inheritance interfaces are described in [§19.4.11](interfaces.md#19411-interface-member-access).

> *Note*: This phase only accounts for one kind of ambiguity. If the member lookup results in a method group, further uses of method group may fail due to ambiguity, for example as described in [§12.6.4.1](expressions.md#12641-general) and [§12.6.6.2](expressions.md#12662-invocations-on-boxed-instances). *end note*

### 12.5.2 Base types

For purposes of member lookup, a type `T` is considered to have the following base types:

- If `T` is `object` or `dynamic`, then `T` has no base type.
- If `T` is an *enum_type*, the base types of `T` are the class types `System.Enum`, `System.ValueType`, and `object`.
- If `T` is a *struct_type*, the base types of `T` are the class types `System.ValueType` and `object`.
  > *Note*: A *nullable_value_type* is a *struct_type* ([§8.3.1](types.md#831-general)). *end note*
- If `T` is a *class_type*, the base types of `T` are the base classes of `T`, including the class type `object`.
- If `T` is an *interface_type*, the base types of `T` are the base interfaces of `T` and the class type `object`.
- If `T` is an *array_type*, the base types of `T` are the class types `System.Array` and `object`.
- If `T` is a *delegate_type*, the base types of `T` are the class types `System.Delegate` and `object`.

## 12.6 Function members

### 12.6.1 General

Function members are members that contain executable statements. Function members are always members of types and cannot be members of namespaces. C# defines the following categories of function members:

- Methods
- Properties
- Events
- Indexers
- User-defined operators
- Instance constructors
- Static constructors
- Finalizers

Except for finalizers and static constructors (which cannot be invoked explicitly), the statements contained in function members are executed through function member invocations. The actual syntax for writing a function member invocation depends on the particular function member category.

The argument list ([§12.6.2](expressions.md#1262-argument-lists)) of a function member invocation provides actual values or variable references for the parameters of the function member.

Invocations of generic methods may employ type inference to determine the set of type arguments to pass to the method. This process is described in [§12.6.3](expressions.md#1263-type-inference).

Invocations of methods, indexers, operators, and instance constructors employ overload resolution to determine which of a candidate set of function members to invoke. This process is described in [§12.6.4](expressions.md#1264-overload-resolution).

Once a particular function member has been identified at binding-time, possibly through overload resolution, the actual run-time process of invoking the function member is described in [§12.6.6](expressions.md#1266-function-member-invocation).

<!-- markdownlint-disable MD027 -->
> *Note*: The following table summarizes the processing that takes place in constructs involving the six categories of function members that can be explicitly invoked. In the table, `e`, `x`, `y`, and `value` indicate expressions classified as variables or values, `T` indicates an expression classified as a type, `F` is the simple name of a method, and `P` is the simple name of a property.
>
> <!-- Custom Word conversion: function_members -->
> <table>
>   <tr>
>     <th>Construct</th>
>     <th>Example</th>
>     <th>Description</th>
>   </tr>
>   <tr>
>     <td rowspan="3">Method invocation</td>
>     <td><code>F(x, y)</code></td>
>     <td>Overload resolution is applied to select the best method <code>F</code> in the containing class or struct. The method is invoked with the argument list <code>(x, y)</code>. If the method is not <code>static</code>, the instance expression is <code>this</code>.</td>
>   </tr>
>   <tr>
>     <td><code>T.F(x, y)</code></td>
>     <td>Overload resolution is applied to select the best method <code>F</code> in the class or struct <code>T</code>. A binding-time error occurs if the method is not <code>static</code>. The method is invoked with the argument list <code>(x, y)</code>.</td>
>   </tr>
>   <tr>
>     <td><code>e.F(x, y)</code></td>
>     <td>Overload resolution is applied to select the best method <code>F</code> in the class, struct, or interface given by the type of <code>e</code>. A binding-time error occurs if the method is <code>static</code>. The method is invoked with the instance expression <code>e</code> and the argument list <code>(x, y)</code>.</td>
>   </tr>
>   <tr>
>     <td rowspan="6">Property access</td>
>     <td><code>P</code></td>
>     <td>The get accessor of the property <code>P</code> in the containing class or struct is invoked. A compile-time error occurs if <code>P</code> is write-only or init-only. If <code>P</code> is not <code>static</code>, the instance expression is <code>this</code>.</td>
>   </tr>
>   <tr>
>     <td><code>P = value</code></td>
>     <td>Scenario 1: The set accessor of the property <code>P</code> in the containing class or struct is invoked with the argument list <code>(value)</code>. A compile-time error occurs if <code>P</code> is read-only. If <code>P</code> is not <code>static</code>, the instance expression is <code>this</code>. Scenario 2: The init accessor of the property <code>P</code> in the containing class or struct is invoked with the argument list <code>(value)</code>. A compile-time error occurs if this usage is not during the construction phase of an object ([§15.7.3.3](classes.md#15733-init-accessors)).</td>
>   </tr>  
>   <tr>
>     <td><code>T.P</code></td>
>     <td>The get accessor of the property <code>P</code> in the class or struct <code>T</code> is invoked. A compile-time error occurs if <code>P</code> is not <code>static</code> or if <code>P</code> is write-only or init-only.</td>
>   </tr>  
>   <tr>
>     <td><code>T.P = value</code></td>
>     <td>Scenario 1: The set accessor of the property <code>P</code> in the class or struct <code>T</code> is invoked with the argument list <code>(value)</code>. A compile-time error occurs if <code>P</code> is not <code>static</code> or if <code>P</code> is read-only. Scenario 2: The init accessor of the property <code>P</code> in the class or struct <code>T</code> is invoked with the argument list <code>(value)</code>. A compile-time error occurs if <code>P</code> is not <code>static</code> or if this usage is not during the construction phase of an object ([§15.7.3.3](classes.md#15733-init-accessors)).</td>
>   </tr>
>   <tr>
>     <td><code>e.P</code></td>
>     <td>The get accessor of the property <code>P</code> in the class, struct, or interface given by the type of <code>E</code> is invoked with the instance expression <code>e</code>. A binding-time error occurs if <code>P</code> is <code>static</code> or if <code>P</code> is write-only or init-only.</td>
>   </tr>
>   <tr>
>     <td><code>e.P = value</code></td>
>     <td>Scenario 1: The set accessor of the property <code>P</code> in the class, struct, or interface given by the type of <code>E</code> is invoked with the instance expression <code>e</code> and the argument list <code>(value)</code>. A binding-time error occurs if <code>P</code> is <code>static</code> or if <code>P</code> is read-only. Scenario 2: The init accessor of the property <code>P</code> in the class, struct, or interface given by the type of <code>E</code> is invoked with the instance expression <code>e</code> and the argument list <code>(value)</code>. A binding-time error occurs if <code>P</code> is <code>static</code> or if this usage is not during the construction phase of an object ([§15.7.3.3](classes.md#15733-init-accessors)).</td>
>   </tr>  
>   <tr>
>     <td rowspan="6">Event access</td>
>     <td><code>E += value</code></td>
>     <td>The add accessor of the event <code>E</code> in the containing class or struct is invoked. If <code>E</code> is not <code>static</code>, the instance expression is <code>this</code>.</td>
>   </tr>
>   <tr>
>     <td><code>E -= value</code></td>
>     <td>The remove accessor of the event <code>E</code> in the containing class or struct is invoked. If <code>E</code> is not <code>static</code>, the instance expression is <code>this</code>.</td>
>   </tr>
>   <tr>
>     <td><code>T.E += value</code></td>
>     <td>The add accessor of the event <code>E</code> in the class or struct <code>T</code> is invoked. A binding-time error occurs if <code>E</code> is not <code>static</code>.</td>
>   </tr>
>   <tr>
>     <td><code>T.E -= value</code></td>
>     <td>The remove accessor of the event <code>E</code> in the class or struct <code>T</code> is invoked. A binding-time error occurs if <code>E</code> is not <code>static</code>.</td>
>   </tr>
>   <tr>
>     <td><code>e.E += value</code></td>
>     <td>The add accessor of the event <code>E</code> in the class, struct, or interface given by the type of <code>E</code> is invoked with the instance expression <code>e</code>. A binding-time error occurs if <code>E</code> is <code>static</code>.</td>
>   </tr>
>   <tr>
>     <td><code>e.E -= value</code></td>
>     <td>The remove accessor of the event <code>E</code> in the class, struct, or interface given by the type of <code>E</code> is invoked with the instance expression <code>e</code>. A binding-time error occurs if <code>E</code> is <code>static</code>.</td>
>   </tr>
>   <tr>
>     <td rowspan="2">Indexer access</td>
>     <td><code>e[x, y]</code></td>
>     <td>Overload resolution is applied to select the best indexer in the class, struct, or interface given by the type of <code>e</code>. The get accessor of the indexer is invoked with the instance expression <code>e</code> and the argument list <code>(x, y)</code>. A binding-time error occurs if the indexer is write-only or init-only.</td>
>   </tr>
>   <tr>
>     <td><code>e[x, y] = value</code></td>
>     <td>Overload resolution is applied to select the best indexer in the class, struct, or interface given by the type of <code>e</code>. Scenario 1: The set accessor of the indexer is invoked with the instance expression <code>e</code> and the argument list <code>(x, y, value)</code>. A binding-time error occurs if the indexer is read-only. Scenario 2: The init accessor of the indexer is invoked with the instance expression <code>e</code> and the argument list <code>(x, y, value)</code>. A binding-time error occurs if this usage is not during the construction phase of an object ([§15.7.3.3](classes.md#15733-init-accessors)).</td>
>   </tr>
>   <tr>
>     <td rowspan="2">Operator invocation</td>
>     <td><code>-x</code></td>
>     <td>Overload resolution is applied to select the best unary operator in the class or struct given by the type of <code>x</code>. The selected operator is invoked with the argument list <code>(x)</code>.</td>
>   </tr>
>   <tr>
>     <td><code>x + y</code></td>
>     <td>Overload resolution is applied to select the best binary operator in the classes or structs given by the types of <code>x</code> and <code>y</code>. The selected operator is invoked with the argument list <code>(x, y)</code>.</td>
>   </tr>
>   <tr>
>     <td>Instance constructor invocation</td>
>     <td><code>new T(x, y)</code></td>
>     <td>Overload resolution is applied to select the best instance constructor in the class or struct <code>T</code>. The instance constructor is invoked with the argument list <code>(x, y)</code>.</td>
>   </tr>
> </table>
>
> *end note*
<!-- markdownlint-enable MD027 -->

### 12.6.2 Argument lists

#### 12.6.2.1 General

Every function member and delegate invocation includes an argument list, which provides actual values or variable references for the parameters of the function member. The syntax for specifying the argument list of a function member invocation depends on the function member category:

- For instance constructors, methods, indexers and delegates, the arguments are specified as an *argument_list*, as described below. For indexers, when invoking the set or init accessor, the argument list additionally includes the expression specified as the right operand of the assignment operator.
   > *Note*: This additional argument is not used for overload resolution, just during invocation of the set or init accessor. *end note*
- For properties, the argument list is empty when invoking the get accessor, and consists of the expression specified as the right operand of the assignment operator when invoking the set or init accessor.
- For events, the argument list consists of the expression specified as the right operand of the `+=` or `-=` operator.
- For user-defined operators, the argument list consists of the single operand of the unary operator or the two operands of the binary operator.

The arguments of properties ([§15.7](classes.md#157-properties)) and events ([§15.8](classes.md#158-events)) are always passed as value parameters ([§15.6.2.2](classes.md#15622-value-parameters)). The arguments of user-defined operators ([§15.10](classes.md#1510-operators)) are always passed as value parameters ([§15.6.2.2](classes.md#15622-value-parameters)) or input parameters ([§9.2.8](variables.md#928-input-parameters)). The arguments of indexers ([§15.9](classes.md#159-indexers)) are always passed as value parameters ([§15.6.2.2](classes.md#15622-value-parameters)), input parameters ([§9.2.8](variables.md#928-input-parameters)), reference parameters of kind `ref readonly` ([§15.6.2.3.3](classes.md#156233-reference-parameters)), or parameter collections ([§15.6.2.4](classes.md#15624-parameter-collections)). Output and reference parameters of kind `ref` are not supported for these categories of function members.

The arguments of an instance constructor, method, indexer, or delegate invocation are specified as an *argument_list*:

```ANTLR
argument_list
    : argument (',' argument)*
    ;

argument
    : argument_name? argument_value
    ;

argument_name
    : identifier ':'
    ;

argument_value
    : expression
    | 'in' variable_reference
    | 'ref' variable_reference
    | 'out' variable_reference
    | 'out' declaration_expression
    ;
```

An *argument_list* consists of one or more *argument*s, separated by commas. Each argument consists of an optional *argument_name* followed by an *argument_value*. An *argument* with an *argument_name* is referred to as a ***named argument***, whereas an *argument* without an *argument_name* is a ***positional argument***.

The *argument_value* can take one of the following forms:

- An *expression*, indicating that the argument is passed as a value parameter or is transformed into an input or `ref readonly` reference parameter and then passed as that, as determined by [§12.6.4.2](expressions.md#12642-applicable-function-member) and described in [§12.6.2.3](expressions.md#12623-run-time-evaluation-of-argument-lists). An *interpolated_string_handler_expression* converted to a struct handler can also be passed to a writable reference parameter through a temporary, as specified in those clauses.
- The keyword `in`, followed by a *variable_reference* ([§9.5](variables.md#95-variable-references)), indicating that the argument is passed as an input parameter ([§15.6.2.3.2](classes.md#156232-input-parameters)) or is transformed into a `ref readonly` reference parameter ([§15.6.2.3.3](classes.md#156233-reference-parameters)) and then passed as that. A variable shall be definitely assigned ([§9.4](variables.md#94-definite-assignment)) before it can be passed as an input parameter.
- The keyword `ref`, followed by a *variable_reference* ([§9.5](variables.md#95-variable-references)), indicating that the argument is passed as a reference parameter ([§15.6.2.3.3](classes.md#156233-reference-parameters)) or an input parameter ([§15.6.2.3.2](classes.md#156232-input-parameters)). The variable shall be writable and definitely assigned ([§9.4](variables.md#94-definite-assignment)) before it can be passed with the `ref` modifier.
- The keyword `out`, followed by a *variable_reference* ([§9.5](variables.md#95-variable-references)), indicating that the argument is passed as an output parameter ([§15.6.2.3.4](classes.md#156234-output-parameters)). A variable is considered definitely assigned ([§9.4](variables.md#94-definite-assignment)) following a function member invocation in which the variable is passed as an output parameter.
- The keyword `out`, followed by a *declaration_expression* ([§12.20](expressions.md#1220-declaration-expressions)), indicating that a new local variable is declared, and then passed as an output parameter ([§15.6.2.3.4](classes.md#156234-output-parameters)). The newly-declared variable is considered definitely assigned ([§9.4](variables.md#94-definite-assignment)) following the function member invocation. A `scoped` modifier, if present, is part of the declaration expression ([§9.7.3](variables.md#973-the-scoped-modifier)).

The form determines the ***parameter-passing mode*** of the argument: *value*, *input*, *reference*, or *output*, respectively (where both forms using the `out` keyword use the output passing mode). However, an argument with value passing mode might be passed to an input or `ref readonly` reference parameter or, for an interpolated string handler conversion, to a writable reference parameter as described above. An argument with reference passing mode may be passed to an input parameter.

Passing a volatile field ([§15.5.4](classes.md#1554-volatile-fields)) as an input, output, or reference parameter causes a warning, since the field cannot be treated as volatile by the invoked method.

#### 12.6.2.2 Corresponding parameters

For each argument in an argument list there has to be a corresponding parameter in the function member or delegate being invoked.

The parameter list used in the following is determined as follows:

- For virtual methods and indexers defined in classes, the parameter list is picked from the first declaration or override of the function member found when starting with the static type of the receiver, and searching through its base classes. For virtual methods and indexers defined in interfaces, the parameter list is picked from the declaration or override of the function member found in the most specific interface ([§19.4.10](interfaces.md#19410-most-specific-implementation)) from among the static type of the receiver and its direct or indirect base interfaces that contains a declaration or override of the function member. It is a compile-time error if no unique such most specific interface exists.
- For partial methods, the parameter list of the defining partial method declaration is used.
- For all other function members and delegates there is only a single parameter list, which is the one used.

The position of an argument or parameter is defined as the number of arguments or parameters preceding it in the argument list or parameter list.

The corresponding parameters for function member arguments are established as follows:

- Arguments in the *argument_list* of instance constructors, methods, indexers and delegates:
  - A positional argument where a parameter occurs at the same position in the parameter list corresponds to that parameter, unless the parameter is a parameter collection and the function member is invoked in its expanded form.
  - A positional argument of a function member with a parameter collection invoked in its expanded form, which occurs at or after the position of the parameter collection in the parameter list, corresponds to an element in the parameter collection.
  - A named argument corresponds to the parameter of the same name in the parameter list.
  - For indexers, when invoking the set or init accessor, the expression specified as the right operand of the assignment operator corresponds to the implicit `value` parameter of the set or init accessor declaration.
- For properties, when invoking the get accessor there are no arguments. When invoking the set or init accessor, the expression specified as the right operand of the assignment operator corresponds to the implicit value parameter of the set or init accessor declaration.
- For user-defined unary operators (including conversions), the single operand corresponds to the single parameter of the operator declaration.
- For user-defined binary operators, the left operand corresponds to the first parameter, and the right operand corresponds to the second parameter of the operator declaration.
- An unnamed argument corresponds to no parameter when it is after an out-of-position named argument or a named argument that corresponds to a parameter collection.
  > *Note*: This prevents `void M(bool a = true, bool b = true, bool c = true);` being invoked by `M(c: false, valueB);`. The first argument is used out-of-position (the argument is used in first position, but the parameter named `c` is in third position), so the following arguments should be named. In other words, non-trailing named arguments are only allowed when the name and the position result in finding the same corresponding parameter. *end note*

#### 12.6.2.3 Run-time evaluation of argument lists

After a function member has been successfully selected, a warning may be issued for an argument passed with the `ref` modifier to an `in` parameter. For an argument passed without a modifier to a `ref readonly` parameter, a warning may be issued that `ref` or `in` should be specified when the argument is classified as a variable, or that a variable should be supplied when the argument is classified as a value. The warning to specify a modifier is suppressed for the receiver of an extension method invocation and for arguments supplied implicitly by a collection initializer or an interpolated string handler conversion.

During the run-time processing of a function member invocation ([§12.6.6](expressions.md#1266-function-member-invocation)), the expressions or variable references of an argument list are evaluated in order, from left to right, as follows:

- For a value argument, if the parameter’s passing mode is value
  - the argument expression is evaluated and an implicit conversion ([§10.2](conversions.md#102-implicit-conversions)) to the corresponding parameter type is performed. The resulting value becomes the initial value of the value parameter in the function member invocation.
  - otherwise, if the parameter is a writable reference parameter, it is a struct handler parameter to which an implicit interpolated string handler conversion applies. A temporary of the parameter type is initialized by that conversion and passed by reference. This does not permit an explicit `ref` argument to name an *interpolated_string_handler_expression* instead of a variable reference.
  - otherwise, the parameter is an input or `ref readonly` reference parameter. If the argument is a variable reference and there exists an identity conversion ([§10.2.2](conversions.md#1022-identity-conversion)) between the argument’s type and the parameter’s type, the resulting storage location becomes the storage location represented by the parameter in the function member invocation. Otherwise, a storage location is created with the same type as that of the corresponding parameter. The argument expression is evaluated and an implicit conversion ([§10.2](conversions.md#102-implicit-conversions)) to the corresponding parameter type is performed. The resulting value is stored within that storage location. That storage location is represented by the corresponding parameter in the function member invocation.

     > *Example*: Given the following declarations and method calls:
     >
     > <!-- Example: {template:"standalone-console-without-using", name:"Run-timeEvalOfArgLists3", replaceEllipsis:true, expectedWarnings:["CS9192","CS9193"]} -->
     > ```csharp
     > static void M1(in int p1, ref readonly int p2) { ... }
     > int i = 10;
     > M1(i, i);         // i is passed as input and reference arguments
     > M1(i + 5, i + 7); // both transformed to temporary arguments
     > ```
     >
     > In the `M1(i, i)` method call, `i` itself is passed as an input and a reference argument, respectively, because it is classified as a variable and has the same type `int` as the corresponding input and reference parameters. In the `M1(i + 5, i + 7)` method call, two unnamed `int` variables are created, initialized with the corresponding argument’s value, and then passed as an input and reference argument, respectively. See [§12.6.4.2](expressions.md#12642-applicable-function-member) and [§12.6.4.4](expressions.md#12644-better-parameter-passing-mode).
     >
     > *end example*

- For an input, output, or reference argument, the variable reference is evaluated and the resulting storage location becomes the storage location represented by the parameter in the function member invocation, including when a reference argument is passed to an input parameter. For an input or reference argument, the variable shall be definitely assigned at the point of the method call. If the variable reference is given as an output argument, or is an array element of a *reference_type*, a run-time check is performed to ensure that the element type of the array is identical to the type of the parameter. If this check fails, a `System.ArrayTypeMismatchException` is thrown.

> *Note*: this run-time check is required due to array covariance ([§17.6](arrays.md#176-array-covariance)). *end note*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Example*: In the following code
>
> <!-- Example: {template:"standalone-console-without-using", name:"Run-timeEvalOfArgLists2", replaceEllipsis:true, expectedException:"ArrayTypeMismatchException"} -->
> ```csharp
> class Test
> {
>     static void F(ref object x) {...}
>
>     static void Main()
>     {
>         object[] a = new object[10];
>         object[] b = new string[10];
>         F(ref a[0]); // Ok
>         F(ref b[1]); // ArrayTypeMismatchException
>     }
> }
> ```
>
> the second invocation of `F` causes a `System.ArrayTypeMismatchException` to be thrown because the actual element type of `b` is `string` and not `object`.
>
> *end example*

Methods, indexers, and instance constructors may declare their right-most parameter to be a parameter collection ([§15.6.2.4](classes.md#15624-parameter-collections)). Such function members are invoked either in their normal form or in their expanded form depending on which is applicable ([§12.6.4.2](expressions.md#12642-applicable-function-member)):

- When a function member with a parameter collection is invoked in its normal form, the argument given for the parameter collection shall be a single expression that is implicitly convertible ([§10.2](conversions.md#102-implicit-conversions)) to the parameter collection type. In this case, the parameter collection acts precisely like a value parameter.
- When a function member with a parameter collection is invoked in its expanded form, the invocation shall specify zero or more positional arguments for the parameter collection, where each argument is an expression that is implicitly convertible ([§10.2](conversions.md#102-implicit-conversions)) to the element type of the parameter collection. The actual argument is constructed from the original unconverted expressions according to [§15.6.2.4](classes.md#15624-parameter-collections), including when there are no such arguments. No `Count` or `Length` member is required on the parameter collection type.

The expressions of an argument list are always evaluated in textual order.

> *Example*: Thus, the example
>
> <!-- Example: {template:"standalone-console", name:"Run-timeEvalOfArgLists1", inferOutput:true} -->
> ```csharp
> class Test
> {
>     static void F(int x, int y = -1, int z = -2) =>
>         Console.WriteLine($"x = {x}, y = {y}, z = {z}");
>
>     static void Main()
>     {
>         int i = 0;
>         F(i++, i++, i++);
>         F(z: i++, x: i++);
>     }
> }
> ```
>
> produces the output
>
> ```console
> x = 0, y = 1, z = 2
> x = 4, y = -1, z = 3
> ```
>
> *end example*

For a non-array parameter collection in expanded form, the corresponding collection expression is evaluated after any lexically preceding argument and before any lexically following argument. With no expanded arguments, it is evaluated after the other arguments. For an array parameter collection, the element expressions are evaluated in textual order with the other arguments, and the array is supplied before the invocation. An empty array may be newly allocated or reused. This permission does not extend to an arbitrary empty non-array collection; construction, reuse, and elision are governed by the collection-expression rules for its target type ([§15.18.2](classes.md#15182-collection-construction)).

When an expanded non-array parameter collection is used in an indexer access that is part of a compound assignment, an increment or decrement operation, or an initializer target with a nested object or collection initializer, the constructed collection value is saved and reused for all accessor invocations generated for that operation or initializer target. This includes construction from zero expanded arguments, and construction for an empty nested initializer even if no accessor is invoked. It does not imply reuse across separate indexer accesses or function member invocations. For an array parameter collection in a nested initializer target, instead the expanded element values are saved; each generated accessor invocation may receive a fresh array populated with those saved values.

> *Example*: Given the declaration
>
> ```csharp
> void F(int x, int y, params object[] args);
> ```
>
> the following invocations of the expanded form of the method
>
> ```csharp
> F(10, 20, 30, 40);
> F(10, 20, 1, "hello", 3.0);
> ```
>
> correspond exactly to
>
> ```csharp
> F(10, 20, new object[] { 30, 40 });
> F(10, 20, new object[] { 1, "hello", 3.0 });
> ```
>
> *end example*

When arguments are omitted from a function member with corresponding optional parameters, the default arguments of the function member declaration are implicitly passed. (This can involve the creation of a storage location, as described above.)

> *Note*: Because these are always constant, their evaluation will not impact the evaluation of the remaining arguments. *end note*

### 12.6.3 Type inference

#### 12.6.3.1 General

When a generic method is called without specifying type arguments, a ***type inference*** process attempts to infer type arguments for the call. The presence of type inference allows a more convenient syntax to be used for calling a generic method, and allows the programmer to avoid specifying redundant type information.

> *Example*:
>
> <!-- Example: {template:"standalone-lib", name:"TypeInference"} -->
> ```csharp
> class Chooser
> {
>     static Random rand = new Random();
>
>     public static T Choose<T>(T first, T second) =>
>         rand.Next(2) == 0 ? first : second;
> }
>
> class A
> {
>     static void M()
>     {
>         int i = Chooser.Choose(5, 213); // Calls Choose<int>
>         string s = Chooser.Choose("apple", "banana"); // Calls Choose<string>
>     }
> }
> ```
>
> Through type inference, the type arguments `int` and `string` are determined from the arguments to the method.
>
> *end example*

Type inference occurs as part of the binding-time processing of a method invocation ([§12.8.10.2](expressions.md#128102-method-invocations)) and takes place before the overload resolution step of the invocation. When a particular method group is specified in a method invocation, and no type arguments are specified as part of the method invocation, type inference is applied to each generic method in the method group. If type inference succeeds, then the inferred type arguments are used to determine the types of arguments for subsequent overload resolution. If overload resolution chooses a generic method as the one to invoke, then the inferred type arguments are used as the type arguments for the invocation. If type inference for a particular method fails, that method does not participate in overload resolution. The failure of type inference, in and of itself, does not cause a binding-time error. However, it often leads to a binding-time error when overload resolution then fails to find any applicable methods.

If each supplied argument does not correspond to exactly one parameter in the method ([§12.6.2.2](expressions.md#12622-corresponding-parameters)), or there is a non-optional parameter with no corresponding argument, then inference immediately fails. Otherwise, assume that the generic method has the following signature:

`Tₑ M<X₁...Xᵥ>(T₁ p₁ ... Tₓ pₓ)`

With a method call of the form `M(E₁ ...Eₓ)` the task of type inference is to find unique type arguments `S₁...Sᵥ` for each of the type parameters `X₁...Xᵥ` so that the call `M<S₁...Sᵥ>(E₁...Eₓ)` becomes valid.

The process of type inference is described below as an algorithm. A conformant compiler may be implemented using an alternative approach, provided it reaches the same result in all cases.

During the process of inference each type parameter `Xᵢ` is either *fixed* to a particular type `Sᵢ` or *unfixed* with an associated set of *bounds.* Each of the bounds is some type `T`. Initially each type variable `Xᵢ` is unfixed with an empty set of bounds.

Type inference takes place in phases. Each phase will try to infer type arguments for more type variables based on the findings of the previous phase. The first phase makes some initial inferences of bounds, whereas the second phase fixes type variables to specific types and infers further bounds. The second phase may have to be repeated a number of times.

> *Note*: Type inference is also used in other contexts including for conversion of method groups ([§12.6.3.16](expressions.md#126316-type-inference-for-conversion-of-method-groups)) and finding the best common type of a set of expressions ([§12.6.3.17](expressions.md#126317-finding-the-best-common-type-of-a-set-of-expressions)). *end note*

#### 12.6.3.2 The first phase

For each of the method arguments `Eᵢ`, an input type inference ([§12.6.3.7](expressions.md#12637-input-type-inferences)) is made from `Eᵢ` to the corresponding parameter type `Tᵢ`.

#### 12.6.3.3 The second phase

The second phase proceeds as follows:

- All *unfixed* type variables `Xᵢ` which do not *depend on* ([§12.6.3.6](expressions.md#12636-dependence)) any `Xₑ` are fixed ([§12.6.3.13](expressions.md#126313-fixing)).
- If no such type variables exist, all *unfixed* type variables `Xᵢ` are *fixed* for which all of the following hold:
  - There is at least one type variable `Xₑ` that *depends on* `Xᵢ`
  - `Xᵢ` has a non-empty set of bounds
- If no such type variables exist and there are still *unfixed* type variables, type inference fails.
- Otherwise, if no further *unfixed* type variables exist, type inference succeeds.
- Otherwise, for all arguments `Eᵢ` with corresponding parameter type `Tⱼ` where the *output types* ([§12.6.3.5](expressions.md#12635-output-types)) contain *unfixed* type variables `Xₑ` but the *input types* ([§12.6.3.4](expressions.md#12634-input-types)) do not, an *output type inference* ([§12.6.3.8](expressions.md#12638-output-type-inferences)) is made *from* `Eᵢ` *to* `Tⱼ`. Then the second phase is repeated.

#### 12.6.3.4 Input types

If `E` is a method group or implicitly typed anonymous function and `T` is a delegate type or expression tree type then all the parameter types of `T` are *input types of* `E` *with type* `T`.

If `E` is an address-of method group and `T` is a function pointer type ([§24.3.3](unsafe-code.md#2433-function-pointers)) then all the parameter types of `T` are input types of `E` with type `T`.

> *Note*: This is only applicable in unsafe code. *end note*

#### 12.6.3.5 Output types

If `E` is a method group or an anonymous function and `T` is a delegate type or expression tree type then the return type of `T` is an *output type of* `E` *with type* `T`.

If `E` is an address-of method group and `T` is a function pointer type ([§24.3.3](unsafe-code.md#2433-function-pointers)) then the return type of `T` is an output type of `E` with type `T`.

> *Note*: This is only applicable in unsafe code. *end note*

#### 12.6.3.6 Dependence

An *unfixed* type variable `Xᵢ` *depends directly on* an *unfixed* type variable `Xₑ` if for some argument `Eᵥ` with type `Tᵥ` `Xₑ` occurs in an *input type* of `Eᵥ` with type `Tᵥ` and `Xᵢ` occurs in an *output type* of `Eᵥ` with type `Tᵥ`.

`Xₑ` *depends on* `Xᵢ` if `Xₑ` *depends directly on* `Xᵢ` or if `Xᵢ` *depends directly on* `Xᵥ` and `Xᵥ` *depends on* `Xₑ`. Thus “*depends on*” is the transitive but not reflexive closure of “*depends directly on*”.

#### 12.6.3.7 Input type inferences

An *input type inference* is made *from* an expression `E` *to* a type `T` in the following way:

- If `E` is a *collection_expression* with elements `Eᵢ`, and `T` is a type with an element type `Tₑ` or `T` is a *nullable_value_type* `T0?` and `T0` has an element type `Tₑ`, then for each `Eᵢ`:
  - If `Eᵢ` is an *expression_element*, then an *input type inference* is made *from* `Eᵢ` *to* `Tₑ`.
  - If `Eᵢ` is a *spread_element* with an iteration type ([§13.9.5](statements.md#1395-the-foreach-statement)) `Sᵢ`, then a lower-bound inference ([§12.6.3.11](expressions.md#126311-lower-bound-inferences)) is made *from* `Sᵢ` *to* `Tₑ`.
- Otherwise, if `E` is a tuple literal ([§12.8.6](expressions.md#1286-tuple-literals)) with arity `N` and elements `Eᵢ`, and `T` is a tuple type with arity `N` with corresponding element types `Tₑ` or `T` is a nullable value type `T0?` and `T0` is a tuple type with arity `N` that has a corresponding element type `Tₑ`, then for each `Eᵢ`, an input type inference is made from `Eᵢ` to `Tₑ`.
- Otherwise, if `E` is an anonymous function and `T` is a delegate type or expression tree type, an *explicit parameter type inference* ([§12.6.3.9](expressions.md#12639-explicit-parameter-type-inferences)) and an *explicit return type inference* ([§12.6.3.15](expressions.md#126315-explicit-return-type-inference)) are made *from* `E` *to* `T`.
- Otherwise, if `E` has an anonymous function type `F` ([§12.22.8](expressions.md#12228-anonymous-function-type)) and either the corresponding parameter is a value parameter, or it is an input parameter for which `E` is not an input argument, a *lower-bound inference* ([§12.6.3.11](expressions.md#126311-lower-bound-inferences)) is made *from* `F` *to* `T`.
- Otherwise, if `E` has a type `U` and the corresponding parameter is a value parameter ([§15.6.2.2](classes.md#15622-value-parameters)) then a *lower-bound inference* ([§12.6.3.11](expressions.md#126311-lower-bound-inferences)) is made *from* `U` *to* `T`.
- Otherwise, if `E` has a type `U` and the corresponding parameter is a reference parameter ([§15.6.2.3.3](classes.md#156233-reference-parameters)), or output parameter ([§15.6.2.3.4](classes.md#156234-output-parameters)) then an *exact inference* ([§12.6.3.10](expressions.md#126310-exact-inferences)) is made *from* `U` *to* `T`.
- Otherwise, if `E` has a type `U` and the corresponding parameter is an input parameter ([§15.6.2.3.2](classes.md#156232-input-parameters)) and `E` is an input argument, then an *exact inference* ([§12.6.3.10](expressions.md#126310-exact-inferences)) is made *from* `U` *to* `T`.
- Otherwise, if `E` has a type `U` and the corresponding parameter is an input parameter ([§15.6.2.3.2](classes.md#156232-input-parameters)) then a *lower bound inference* ([§12.6.3.11](expressions.md#126311-lower-bound-inferences)) is made *from* `U` *to* `T`.
- Otherwise, no inference is made for this argument.

#### 12.6.3.8 Output type inferences

An *output type inference* is made *from* an expression `E` *to* a type `T` in the following way:

- If `E` is a *collection_expression* with elements `Eᵢ`, and `T` is a type with an element type `Tₑ` or `T` is a *nullable_value_type* `T0?` and `T0` has an element type `Tₑ`, then for each `Eᵢ`:
  - If `Eᵢ` is an *expression_element*, then an *output type inference* is made from `Eᵢ` to `Tₑ`.
  - If `Eᵢ` is a *spread_element*, no inference is made from `Eᵢ`.
- Otherwise, if `E` is a tuple literal with arity `N` and elements `Eᵢ`, and `T` is a tuple type with arity `N` with corresponding element types `Tₑ` or `T` is a nullable value type `T0?` and `T0` is a tuple type with arity `N` that has a corresponding element type `Tₑ`, then for each `Eᵢ` an output type inference is made from `Eᵢ` to `Tₑ`.
- Otherwise, if `E` is an anonymous function with inferred return type `U` ([§12.6.3.14](expressions.md#126314-inferred-return-type)) and `T` is a delegate type or expression tree type with return type `Tₓ`, then a *lower-bound inference* ([§12.6.3.11](expressions.md#126311-lower-bound-inferences)) is made *from* `U` *to* `Tₓ`.
- Otherwise, if `E` is a method group and `T` is a delegate type or expression tree type with parameter types `T₁...Tᵥ` and return type `Tₓ`, and overload resolution of `E` with the types `T₁...Tᵥ` yields a single method with return type `U`, then a *lower-bound inference* is made *from* `U` *to* `Tₓ`.
- Otherwise, if `E` is an address-of method group and `T` is a function pointer type ([§24.3.3](unsafe-code.md#2433-function-pointers)) then with parameter types `T₁..Tₖ` and return type `Tₓ`, and overload resolution of `E` with the types `T₁..Tₖ` yields a single method with return type `U`, then a *lower-bound inference* is made from `U` to `Tₓ`.
  > *Note*: This is only applicable in unsafe code. *end note*
- Otherwise, if `E` has an anonymous function type `F` ([§12.22.8](expressions.md#12228-anonymous-function-type)), then a *lower-bound inference* is made *from* `F` *to* `T`.
- Otherwise, if `E` is an expression with type `U`, then a *lower-bound inference* is made *from* `U` *to* `T`.
- Otherwise, no inferences are made.

#### 12.6.3.9 Explicit parameter type inferences

An *explicit parameter type inference* is made *from* an expression `E` *to* a type `T` in the following way:

- If `E` is an explicitly typed anonymous function with parameter types `U₁...Uᵥ` and `T` is a delegate type or expression tree type with parameter types `V₁...Vᵥ` then for each `Uᵢ` an *exact inference* ([§12.6.3.10](expressions.md#126310-exact-inferences)) is made *from* `Uᵢ` *to* the corresponding `Vᵢ`.

#### 12.6.3.10 Exact inferences

An *exact inference* *from* a type `U` *to* a type `V` is made as follows:

- If `V` is one of the *unfixed* `Xᵢ` then `U` is added to the set of exact bounds for `Xᵢ`.
- Otherwise, sets `V₁...Vₑ` and `U₁...Uₑ` are determined by checking if any of the following cases apply:
  - `V` is an array type `V₁[...]` and `U` is an array type `U₁[...]` of the same rank
  - `V` is a `Span<V₁>` and `U` is an array type `U₁[]` or a `Span<U₁>`
  - `V` is a `ReadOnlySpan<V₁>` and `U` is an array type `U₁[]` or a `Span<U₁>` or `ReadOnlySpan<U₁>`
  - `V` is the type `V₁?` and `U` is the type `U₁`
  - `V` is a constructed type `C<V₁...Vₑ>` and `U` is a constructed type `C<U₁...Uₑ>`

  If any of these cases apply then an *exact inference* is made from each `Uᵢ` to the corresponding `Vᵢ`.
- Otherwise, no inferences are made.

#### 12.6.3.11 Lower-bound inferences

A *lower-bound inference from* a type `U` *to* a type `V` is made as follows:

- If `V` is one of the *unfixed* `Xᵢ` then `U` is added to the set of lower bounds for `Xᵢ`.
- Otherwise, if `U` is an anonymous function type ([§12.22.8](expressions.md#12228-anonymous-function-type)), no inference is made.
- Otherwise, if `V` is the type `V₁?` and `U` is the type `U₁?` then a lower bound inference is made from `U₁` to `V₁`.
- Otherwise, sets `U₁...Uₑ` and `V₁...Vₑ` are determined by checking if any of the following cases apply:
  - `V` is an array type `V₁[...]`and `U` is an array type `U₁[...]`of the same rank
  - `V` is a `Span<V₁>` and `U` is an array type `U₁[]` or a `Span<U₁>`
  - `V` is a `ReadOnlySpan<V₁>` and `U` is an array type `U₁[]` or a `Span<U₁>` or `ReadOnlySpan<U₁>`
  - `V` is one of `IEnumerable<V₁>`, `ICollection<V₁>`, `IReadOnlyList<V₁>>`, `IReadOnlyCollection<V₁>` or `IList<V₁>` and `U` is a single-dimensional array type `U₁[]`
  - `V` is a constructed `class`, `struct`, `interface` or `delegate` type `C<V₁...Vₑ>` and there is a unique type `C<U₁...Uₑ>` such that `U` (or, if `U` is a type `parameter`, its effective base class or any member of its effective interface set) is identical to, `inherits` from (directly or indirectly), or implements (directly or indirectly) `C<U₁...Uₑ>`.
  - `V` is a function pointer type ([§24.3.3](unsafe-code.md#2433-function-pointers)) `delegate*<V₂..Vₖ, V₁>` and there is a function pointer type `delegate*<U₂..Uₖ, U₁>` such that `U` is identical to `delegate*<U₂..Uₖ, U₁>`, and the calling convention of `V` is identical to `U`, and the refness of `Vᵢ` is identical to `Uᵢ`.
    > *Note*: This is only applicable in unsafe code. *end note*
  - (The “uniqueness” restriction means that in the case interface `C<T>{} class U: C<X>, C<Y>{}`, then no inference is made when inferring from `U` to `C<T>` because `U₁` could be `X` or `Y`.)
  If any of these cases apply then an inference is made from each `Uᵢ` to the corresponding `Vᵢ` as follows:
  - If `Uᵢ` is not known to be a reference type then an *exact inference* is made; or alternatively, if `U` is not a function pointer type and `Uᵢ` is not known to be a reference type, or if `U` is a function pointer type and `Uᵢ` is not known to be a function pointer type or a reference type, then an exact inference is made
    > *Note*: This is only applicable in unsafe code. *end note*
  - Otherwise, if `U` is an array type and `V` is a `Span<Vᵢ>`, then an *exact inference* is made
  - Otherwise, if `U` is an array type then a *lower-bound inference* is made
  - Otherwise, if `U` is a `Span<Uᵢ>` then inference depends on the type of `V`:
    - If `V` is a `Span<Vᵢ>`, then an *exact inference* is made
    - If `V` is a `ReadOnlySpan<Vᵢ>`, then a *lower-bound inference* is made
  - Otherwise, if `U` is a `ReadOnlySpan<Uᵢ>` and `V` is a `ReadOnlySpan<Vᵢ>` a *lower-bound inference* is made
  - Otherwise, if `V` is `C<V₁...Vₑ>` then inference depends on the `i-th` type parameter of `C`:
    - If it is covariant then a *lower-bound inference* is made.
    - If it is contravariant then an *upper-bound inference* is made.
    - If it is invariant then an *exact inference* is made.
  - Otherwise, if `V` is `delegate*<V₂..Vₖ, V₁>` then inference depends on the i-th parameter of `delegate*<V₂..Vₖ, V₁>`:
    - If V1:
      - If the return is by value, then a lower-bound inference is made.
      - If the return is by reference, then an exact inference is made.
    - If V2..Vk:
      - If the parameter is by value, then an upper-bound inference is made.
      - If the parameter is by reference, then an exact inference is made.
    > *Note*: This is only applicable in unsafe code. *end note*
- Otherwise, no inferences are made.

#### 12.6.3.12 Upper-bound inferences

An *upper-bound inference from* a type `U` *to* a type `V` is made as follows:

- If `V` is one of the *unfixed* `Xᵢ` then `U` is added to the set of upper bounds for `Xᵢ`.
- Otherwise, sets `V₁...Vₑ` and `U₁...Uₑ` are determined by checking if any of the following cases apply:
  - `U` is an array type `U₁[...]`and `V` is an array type `V₁[...]`of the same rank
  - `U` is one of `IEnumerable<Uₑ>`, `ICollection<Uₑ>`, `IReadOnlyList<Uₑ>`, `IReadOnlyCollection<Uₑ>` or `IList<Uₑ>` and `V` is a single-dimensional array type `Vₑ[]`
  - `U` is the type `U1?` and `V` is the type `V1?`
  - `U` is constructed class, struct, interface or delegate type `C<U₁...Uₑ>` and `V` is a `class, struct, interface` or `delegate` type which is `identical` to, `inherits` from (directly or indirectly), or implements (directly or indirectly) a unique type `C<V₁...Vₑ>`
  - `U` is a function pointer type ([§24.3.3](unsafe-code.md#2433-function-pointers)) then `delegate*<U₂..Uₖ, U₁>` and `V` is a function pointer type which is identical to `delegate*<V₂..Vₖ, V₁>`, and the calling convention of `U` is identical to `V`, and the refness of `Uᵢ` is identical to `Vᵢ`.
    > *Note*: This is only applicable in unsafe code. *end note*
  - (The “uniqueness” restriction means that given an interface `C<T>{} class V<Z>: C<X<Z>>, C<Y<Z>>{}`, then no inference is made when inferring from `C<U₁>` to `V<Q>`. Inferences are not made from `U₁` to either `X<Q>` or `Y<Q>`.)
  If any of these cases apply then an inference is made from each `Uᵢ` to the corresponding `Vᵢ` as follows:
  - If `U` is not a function pointer type and `Uᵢ` is not known to be a reference type, or if `U` is a function pointer type and `Uᵢ` is not known to be a function pointer type or a reference type, then an *exact inference* is made
    > *Note*: Function-pointer type-related text is only applicable in unsafe code. *end note*
  - Otherwise, if `V` is an array type then an *upper-bound inference* is made
  - Otherwise, if `U` is `C<U₁...Uₑ>` then inference depends on the `i-th` type parameter of `C`:
    - If it is covariant then an *upper-bound inference* is made.
    - If it is contravariant then a *lower-bound inference* is made.
    - If it is invariant then an *exact inference* is made.
- Otherwise, if `U` is `delegate*<U₂..Uₖ, U₁>` then inference depends on the i-th parameter of `delegate*<U₂..Uₖ, U₁>`:
  - If `U1`:
    - If the return is by value, then an upper-bound inference is made.
    - If the return is by reference, then an exact inference is made.
  - If `U2`..`Uk`:
    - If the parameter is by value, then a lower-bound inference is made.
    - If the parameter is by reference, then an exact inference is made.
  > *Note*: This is only applicable in unsafe code. *end note*
- Otherwise, no inferences are made.

#### 12.6.3.13 Fixing

An *unfixed* type variable `Xᵢ` with a set of bounds is *fixed* as follows:

- If any bound is not an anonymous function type ([§12.22.8](expressions.md#12228-anonymous-function-type)), anonymous function types are removed from the lower bounds for `Xᵢ`.
- The set of *candidate types* `Uₑ` starts out as the set of all types in the remaining set of bounds for `Xᵢ`.
- Each bound for `Xᵢ` is examined in turn: For each exact bound U of `Xᵢ` all types `Uₑ` that are not identical to `U` are removed from the candidate set. For each lower bound `U` of `Xᵢ` all types `Uₑ` to which there is *not* an implicit conversion from `U` are removed from the candidate set. For each upper-bound U of `Xᵢ` all types `Uₑ` from which there is *not* an implicit conversion to `U` are removed from the candidate set.
- If among the remaining candidate types `Uₑ` there is a unique type `V` to which there is an implicit conversion from all the other candidate types, then:
  - If `V` is not an anonymous function type, `Xᵢ` is fixed to `V`.
  - Otherwise, let `D` be the corresponding delegate type ([§12.22.8](expressions.md#12228-anonymous-function-type)). If `Xᵢ` has an effective base class ([§15.2.5](classes.md#1525-type-parameter-constraints)) of `System.Linq.Expressions.Expression` or a type derived from it, `Xᵢ` is fixed to `Expression<D>`; otherwise, it is fixed to `D`. This is inference from an anonymous function type for the purposes of overload resolution ([§12.6.4](expressions.md#1264-overload-resolution)).
- Otherwise, type inference fails.

> *Note*: Fixing to `Expression<D>` does not by itself guarantee that the argument can be converted to an expression tree. The conversion and expression-tree restrictions are checked separately ([§10.2.21](conversions.md#10221-anonymous-function-type-conversion)). *end note*

#### 12.6.3.14 Inferred return type

The inferred return type of an anonymous function `F` is used during type inference and overload resolution. The inferred return type can only be determined for an anonymous function where all parameter types are known, either because they are explicitly given, provided through an anonymous function conversion or inferred during type inference on an enclosing generic method invocation.

The ***inferred effective return type*** is determined as follows:

- If the body of `F` is an *expression* that has a type, then the inferred effective return type of `F` is the type of that expression.
- If the body of `F` is a *block* and the set of expressions in the block’s `return` statements has a best common type `T` ([§12.6.3.17](expressions.md#126317-finding-the-best-common-type-of-a-set-of-expressions)), then the inferred effective return type of `F` is `T`.
- Otherwise, an effective return type cannot be inferred for `F`.

The ***inferred return type*** is determined as follows:

- If `F` is async and the body of `F` is either an expression classified as nothing ([§12.2](expressions.md#122-expression-classifications)), or a block where no `return` statements have expressions, the inferred return type is `«TaskType»` ([§15.15.1](classes.md#15151-general)).
- If `F` is async and has an inferred effective return type `T`, the inferred return type is `«TaskType»<T>»`([§15.15.1](classes.md#15151-general)).
- If `F` is non-async and has an inferred effective return type `T`, the inferred return type is `T`.
- Otherwise, a return type cannot be inferred for `F`.

> *Example*: As an example of type inference involving anonymous functions, consider the `Select` extension method declared in the `System.Linq.Enumerable` class:
>
> <!-- Example: {template:"standalone-lib", name:"InferredReturnType1"} -->
> ```csharp
> namespace System.Linq
> {
>     public static class Enumerable
>     {
>         public static IEnumerable<TResult> Select<TSource,TResult>(
>             this IEnumerable<TSource> source,
>             Func<TSource,TResult> selector)
>         {
>             foreach (TSource element in source)
>             {
>                 yield return selector(element);
>             }
>         }
>    }
> }
> ```
>
> Assuming the `System.Linq` namespace was imported with a `using namespace` directive, and given a class `Customer` with a `Name` property of type `string`, the `Select` method can be used to select the names of a list of customers:
>
> ```csharp
> List<Customer> customers = GetCustomerList();
> IEnumerable<string> names = customers.Select(c => c.Name);
> ```
>
> The extension method invocation ([§12.8.10.3](expressions.md#128103-extension-method-invocations)) of `Select` is processed by rewriting the invocation to a static method invocation:
>
> ```csharp
> IEnumerable<string> names = Enumerable.Select(customers, c => c.Name);
> ```
>
> Since type arguments were not explicitly specified, type inference is used to infer the type arguments. First, the customers argument is related to the source parameter, inferring `TSource` to be `Customer`. Then, using the anonymous function type inference process described above, `c` is given type `Customer`, and the expression `c.Name` is related to the return type of the selector parameter, inferring `TResult` to be `string`. Thus, the invocation is equivalent to
>
> ```csharp
> Sequence.Select<Customer,string>(customers, (Customer c) => c.Name)
> ```
>
> and the result is of type `IEnumerable<string>`.
>
> The following example demonstrates how anonymous function type inference allows type information to “flow” between arguments in a generic method invocation. Given the following method and invocation:
>
> <!-- Example: {template:"standalone-lib", name:"InferredReturnType2"} -->
> ```csharp
> class A
> {
>     static Z F<X,Y,Z>(X value, Func<X,Y> f1, Func<Y,Z> f2)
>     {
>         return f2(f1(value));
>     }
>
>     static void M()
>     {
>         double hours = F("1:15:30", s => TimeSpan.Parse(s), t => t.TotalHours);
>     }
> }
> ```
>
> type inference for the invocation proceeds as follows: First, the argument “1:15:30” is related to the value parameter, inferring `X` to be `string`. Then, the parameter of the first anonymous function, `s`, is given the inferred type `string`, and the expression `TimeSpan.Parse(s)` is related to the return type of `f1`, inferring `Y` to be `System.TimeSpan`. Finally, the parameter of the second anonymous function, `t`, is given the inferred type `System.TimeSpan`, and the expression `t.TotalHours` is related to the return type of `f2`, inferring `Z` to be `double`. Thus, the result of the invocation is of type `double`.
>
> *end example*

#### 12.6.3.15 Explicit return type inference

An *explicit return type inference* is made *from* an expression `E` *to* a type `T` in the following way:

- If `E` is an anonymous function with explicit return type `Uᵣ`, and `T` is a delegate type or expression tree type with return type `Vᵣ`, then an *exact inference* ([§12.6.3.10](expressions.md#126310-exact-inferences)) is made *from* `Uᵣ` *to* `Vᵣ`.

#### 12.6.3.16 Type inference for conversion of method groups

Similar to calls of generic methods, type inference shall also be applied when a method group `M` containing a generic method is converted to a given delegate type `D` ([§10.8](conversions.md#108-method-group-conversions)). Given a method

`Tₑ M<X₁...Xᵥ>(T₁ x₁ ... Tₑ xₑ)`

and the method group `M` being assigned to the delegate type `D` the task of type inference is to find type arguments `S₁...Sᵥ` so that the expression:

`M<S₁...Sᵥ>`

becomes compatible ([§21.2](delegates.md#212-delegate-declarations)) with `D`.

Unlike the type inference algorithm for generic method calls, in this case, there are only argument *types*, no argument *expressions*. In particular, there are no anonymous functions and hence no need for multiple phases of inference.

Instead, all `Xᵢ` are considered *unfixed*, and a *lower-bound inference* is made *from* each argument type `Uₑ` of `D` *to* the corresponding parameter type `Tₑ` of `M`. If for any of the `Xᵢ` no bounds were found, type inference fails. Otherwise, all `Xᵢ` are *fixed* to corresponding `Sᵢ`, which are the result of type inference.

#### 12.6.3.17 Finding the best common type of a set of expressions

In some cases, a common type needs to be inferred for a set of expressions. In particular, the element types of implicitly typed arrays and the return types of anonymous functions with *block* bodies are found in this way.

The best common type for a set of expressions `E₁...Eᵥ` is determined as follows:

- A new *unfixed* type variable `X` is introduced.
- For each expression `Eᵢ` an *output type inference* ([§12.6.3.8](expressions.md#12638-output-type-inferences)) is performed from it to `X`.
- `X` is *fixed* ([§12.6.3.13](expressions.md#126313-fixing)), if possible, and the resulting type is the best common type.
- Otherwise, inference fails.

> *Note*: Intuitively this inference is equivalent to calling a method `void M<X>(X x₁ ... X xᵥ)` with the `Eᵢ` as arguments and inferring `X`. *end note*

### 12.6.4 Overload resolution

#### 12.6.4.1 General

Overload resolution is a binding-time mechanism for selecting the best function member to invoke given an argument list and a set of candidate function members. Overload resolution selects the function member to invoke in the following distinct contexts within C#:

- Invocation of a method named in an *invocation_expression* ([§12.8.10](expressions.md#12810-invocation-expressions)).
- Invocation of an instance constructor named in an *object_creation_expression* ([§12.8.18.2](expressions.md#128182-object-creation-expressions)).
- Invocation of an indexer accessor through an *element_access* ([§12.8.12](expressions.md#12812-element-access)).
- Invocation of a predefined or user-defined operator referenced in an expression ([§12.4.4](expressions.md#1244-unary-operator-overload-resolution) and [§12.4.6](expressions.md#1246-binary-operator-overload-resolution)).

Each of these contexts defines the set of candidate function members and the list of arguments in its own unique way. For instance, the set of candidates for a method invocation does not include methods marked override ([§12.5](expressions.md#125-member-lookup)), and methods in a base class are not candidates if any method in a derived class is applicable ([§12.8.10.2](expressions.md#128102-method-invocations)).

Each method has an ***overload resolution priority*** of type `int` that is used during the process of resolving a method group. By default, that priority is zero. Its value can be set via `OverloadResolutionPriorityAttribute` ([§23.5.15](attributes.md#23515-the-overloadresolutionpriority-attribute)). The overload resolution priority of a member comes from the least-derived declaration of that member. Overload resolution priority is not inherited or inferred from any interface members a type member may implement, and given a member `Mx` that implements an interface member `Mi`, no warning is issued if `Mx` and `Mi` have different overload resolution priorities.

Once the candidate function members and the argument list have been identified, the selection of the best function member is the same in all cases:

- First, the set of candidate function members is reduced to those function members that are applicable with respect to the given argument list ([§12.6.4.2](expressions.md#12642-applicable-function-member)). If this reduced set is empty, a compile-time error occurs.
- Then, the reduced set of candidate members is grouped by declaring type. Within each group:
  - Candidate function members are ordered by overload resolution priority. If the member is an override, the overload resolution priority comes from the least-derived declaration of that member.
  - All members that have a lower overload resolution priority than the highest found within its declaring type group are removed.
- The reduced groups are then recombined into the final set of applicable candidate function members.
- Then, the best function member from the set of applicable candidate function members is located. If the set contains only one function member, then that function member is the best function member. Otherwise, the best function member is the one function member that is better than all other function members with respect to the given argument list, provided that each function member is compared to all other function members using the rules in [§12.6.4.3](expressions.md#12643-better-function-member). If there is not exactly one function member that is better than all other function members, then the function member invocation is ambiguous and a binding-time error occurs.

The following subclauses define the exact meanings of the terms *applicable function member* and *better function member*.

#### 12.6.4.2 Applicable function member

A function member is said to be an ***applicable function member*** with respect to an argument list `A` when all of the following are true:

- Each argument in `A` corresponds to a parameter in the function member declaration as described in [§12.6.2.2](expressions.md#12622-corresponding-parameters), at most one argument corresponds to each parameter, and any parameter to which no argument corresponds is an optional parameter.
- For each argument in `A`, one of the following is true:
  - The parameter-passing modes are identical, and one of the following is true:
    - The parameter is a value parameter or parameter collection, and an implicit conversion ([§10.2](conversions.md#102-implicit-conversions)) exists from the argument expression to its type.
    - The parameter is an input, reference, or output parameter, and an identity conversion exists between the argument type and parameter type.
  - The argument has value passing mode, the parameter is an input or `ref readonly` reference parameter, and an implicit conversion exists from the argument expression to the parameter type.
  - The argument has input passing mode, the parameter is a `ref readonly` reference parameter, and an identity conversion exists between the argument type and parameter type.
  - The argument has reference passing mode, the parameter is an input parameter, and an identity conversion exists between the argument type and parameter type.
  - The argument has value passing mode, the parameter is a writable reference parameter of struct type, and an implicit interpolated string handler conversion ([§10.2.5](conversions.md#1025-implicit-interpolated-string-conversions)) exists from the argument expression to the parameter type.

For a function member that includes a parameter collection, if the function member is applicable by the above rules, it is said to be applicable in its ***normal form***. If a function member that includes a parameter collection is not applicable in its normal form, the function member might instead be applicable in its ***expanded form***:

- The expanded form is constructed by replacing the parameter collection in the function member declaration with zero or more value parameters of the collection's element type such that the number of arguments in the argument list `A` matches the total number of parameters. If `A` has fewer arguments than the number of fixed parameters in the function member declaration, the expanded form of the function member cannot be constructed and is thus not applicable.
- Otherwise, the expanded form is applicable if for each argument in `A`, one of the following is true:
  - the parameter-passing mode of the argument is identical to the parameter-passing mode of the corresponding parameter, and:
    - for a fixed value parameter or a value parameter created by the expansion, an implicit conversion ([§10.2](conversions.md#102-implicit-conversions)) exists from the argument expression to the type of the corresponding parameter; or
    - for a by-reference parameter, the type of the argument expression is identical to the type of the corresponding parameter.
  - the parameter-passing mode of the argument is value, the corresponding parameter is an input or `ref readonly` reference parameter, and an implicit conversion ([§10.2](conversions.md#102-implicit-conversions)) exists from the argument expression to the type of the corresponding parameter.
  - the parameter-passing mode of the argument is input, the corresponding parameter is a `ref readonly` reference parameter, and the type of the argument expression is identical to the parameter type.
  - the parameter-passing mode of the argument is reference, the corresponding parameter is an input parameter, and an identity conversion exists between the argument type and parameter type.
  - the parameter-passing mode of the argument is value, the corresponding parameter is a writable reference parameter of struct type, and an implicit interpolated string handler conversion exists from the argument expression to the parameter type.

When the implicit conversion from the argument type to the parameter type of an input parameter is a dynamic implicit conversion ([§10.2.10](conversions.md#10210-implicit-dynamic-conversions)), the results are undefined.

> *Example*: Given the following declarations and method calls:
>
> <!-- Example: {template:"code-in-class-lib-without-using", name:"ApplicableFunctionMember", replaceEllipsis:true, expectedErrors:["CS1615","CS1503"]} -->
> ```csharp
> public static void M1(int p1) { ... }
> public static void M1(in int p1) { ... }
> public static void M2(in int p1) { ... }
> public static void Test()
> {
>     int i = 10; uint ui = 34U;
>
>     M1(in i);   // M1(in int) is applicable
>     M1(in ui);  // no exact type match, so M1(in int) is not applicable
>     M1(i);      // M1(int) and M1(in int) are applicable
>     M1(i + 5);  // M1(int) and M1(in int) are applicable
>     M1(100u);   // no implicit conversion exists, so M1(int) is not applicable
>
>     M2(in i);   // M2(in int) is applicable
>     M2(i);      // M2(in int) is applicable
>     M2(i + 5);  // M2(in int) is applicable
> }
> ```
>
> *end example*
>
> *Example*: Identity conversions permit both `ref` and `in` arguments for a `ref readonly` parameter. An unmodified argument may instead undergo an implicit conversion. These rules also apply to fixed parameters in expanded form:
>
> <!-- Example: {template:"standalone-console", name:"RefReadonlyArgumentMatrix", expectedOutput:["42","42","7","42:2","42:2","8:2"], ignoredWarnings:["CS9192","CS9193"]} -->
> ```csharp
> using System;
> class C
> {
>     static void Normal(ref readonly long value) => Console.WriteLine(value);
>     static void Expanded(ref readonly long value, params int[] extras) =>
>         Console.WriteLine($"{value}:{extras.Length}");
>     static void Main()
>     {
>         long sameType = 42;
>         Normal(ref sameType);
>         Normal(in sameType);
>         Normal(7);
>         Expanded(ref sameType, 1, 2);
>         Expanded(in sameType, 1, 2);
>         Expanded(8, 1, 2);
>     }
> }
> ```
>
> *end example*
>
> *Example*: An implicit conversion from `int` to `long` does not suffice for an explicit `ref` or `in` argument. An `out` argument does not match a `ref readonly` parameter:
>
> <!-- Example: {template:"standalone-lib", name:"RefReadonlyArgumentMatrixErrors", expectedErrors:["CS1503","CS1503","CS1615","CS1503","CS1503","CS1615"]} -->
> ```csharp
> class C
> {
>     static void Normal(ref readonly long value) { }
>     static void Expanded(ref readonly long value, params int[] extras) { }
>     static void Test()
>     {
>         int differentType = 7;
>         long sameType = 42;
>         Normal(ref differentType);
>         Normal(in differentType);
>         Normal(out sameType);
>         Expanded(ref differentType, 1, 2);
>         Expanded(in differentType, 1, 2);
>         Expanded(out sameType, 1, 2);
>     }
> }
> ```
>
> *end example*

- A static method is only applicable if the method group results from a *simple_name* or a *member_access* through a type.
- An instance method is only applicable if the method group results from a *simple_name*, a *member_access* through a variable or value, or a *base_access*.
  - If the method group results from a *simple_name*, an instance method is only applicable if `this` access is permitted [§12.8.14](expressions.md#12814-this-access).
- When the method group results from a *member_access* which could be via either an instance or a type as described in [§12.8.7.2](expressions.md#12872-identical-simple-names-and-type-names), both instance and static methods are applicable.
- A generic method whose type arguments (explicitly specified or inferred) do not all satisfy their constraints is not applicable.
- In the context of a method group conversion, there shall exist an identity conversion ([§10.2.2](conversions.md#1022-identity-conversion)) or an implicit reference conversion ([§10.2.8](conversions.md#1028-implicit-reference-conversions)) from the method return type to the delegate’s return type. Otherwise, the candidate method is not applicable.

#### 12.6.4.3 Better function member

For the purposes of determining the better function member, a stripped-down argument list `A` is constructed containing just the argument expressions themselves in the order they appear in the original argument list, and leaving out any `out` or `ref` arguments.

Parameter lists for each of the candidate function members are constructed in the following way:

- The expanded form is used if the function member was applicable only in the expanded form.
- Optional parameters with no corresponding arguments are removed from the parameter list
- Reference and output parameters are removed from the parameter list, except reference parameters corresponding to value arguments through an implicit interpolated string handler conversion.
- The parameters are reordered so that they occur at the same position as the corresponding argument in the argument list.

Given an argument list `A` with a set of argument expressions `{E₁, E₂, …, Eᵥ}` and two applicable function members `Mᵥ` and `Mₓ` with parameter types `{P₁, P₂, …, Pᵥ}` and `{Q₁, Q₂, …, Qᵥ}`, `Mᵥ` is defined to be a ***better function member*** than `Mₓ` if

- for each argument, the implicit conversion from `Eᵥ` to `Pᵥ` is not an anonymous function type conversion, and

  - `Mᵥ` is a non-generic method or `Mᵥ` is a generic method with type parameters `{X₁, X₂, …, Xᵥ}` and for each type parameter the type argument is inferred from an expression or from a type other than an anonymous function type, and
  - for at least one argument, the implicit conversion from `Eᵥ` to `Qᵥ` is an anonymous function type conversion, or `Mₓ` is a generic method with type parameters `{Y₁, Y₂, …, Yᵥ}` and for at least one type parameter the type argument is inferred from an anonymous function type, or

- for each argument, the implicit conversion from `Eᵥ` to `Qᵥ` is not better than the implicit conversion from `Eᵥ` to `Pᵥ`, and
- for at least one argument, the conversion from `Eᵥ` to `Pᵥ` is better than the conversion from `Eᵥ` to `Qᵥ`.

In case the parameter type sequences `{P₁, P₂, …, Pᵥ}` and `{Q₁, Q₂, …, Qᵥ}` are equivalent (i.e., each `Pᵢ` has an identity conversion to the corresponding `Qᵢ`), the following tie-breaking rules are applied, in order, to determine the better function member.

- If `Mᵢ` is a non-generic method and `Mₑ` is a generic method, then `Mᵢ` is better than `Mₑ`.
- Otherwise, if `Mᵢ` is applicable in its normal form and `Mₑ` has a parameter collection and is applicable only in its expanded form, then `Mᵢ` is better than `Mₑ`.
- Otherwise, if both methods have parameter collections and are applicable only in their expanded forms, and if the parameter collection of `Mᵢ` has fewer elements than the parameter collection of `Mₑ`, then `Mᵢ` is better than `Mₑ`.
- Otherwise, if `Mᵥ` has more specific parameter types than `Mₓ`, then `Mᵥ` is better than `Mₓ`. Let `{R1, R2, …, Rn}` and `{S1, S2, …, Sn}` represent the uninstantiated and unexpanded parameter types of `Mᵥ` and `Mₓ`. `Mᵥ`’s parameter types are more specific than `Mₓ`s if, for each parameter, `Rx` is not less specific than `Sx`, and, for at least one parameter, `Rx` is more specific than `Sx`:
  - A type parameter is less specific than a non-type parameter.
  - Recursively, a constructed type is more specific than another constructed type (with the same number of type arguments) if at least one type argument is more specific and no type argument is less specific than the corresponding type argument in the other.
  - An array type is more specific than another array type (with the same number of dimensions) if the element type of the first is more specific than the element type of the second.
- Otherwise if one member is a non-lifted operator and the other is a lifted operator, the non-lifted one is better.
- If neither function member was found to be better, and all parameters of `Mᵥ` have a corresponding argument whereas default arguments need to be substituted for at least one optional parameter in `Mₓ`, then `Mᵥ` is better than `Mₓ`.
- If for at least one parameter `Mᵥ` uses the ***better parameter-passing choice*** ([§12.6.4.4](expressions.md#12644-better-parameter-passing-mode)) than the corresponding parameter in `Mₓ` and none of the parameters in `Mₓ` use the better parameter-passing choice than `Mᵥ`, `Mᵥ` is better than `Mₓ`.
- Otherwise, if both methods have parameter collections and are applicable only in their expanded forms then `Mᵢ` is better than `Mₑ` if the same set of arguments corresponds to the collection elements for both methods, and one of the following holds:
  - both parameter collections are not *span_type*s, and an implicit conversion exists from the parameter collection of `Mᵢ` to the parameter collection of `Mₑ`
  - the parameter collection of `Mᵢ` is `System.ReadOnlySpan<Eᵢ>`, and the parameter collection of `Mₑ` is `System.Span<Eₑ>`, and an identity conversion exists from `Eᵢ` to `Eₑ`
  - the parameter collection of `Mᵢ` is `System.ReadOnlySpan<Eᵢ>` or `System.Span<Eᵢ>`, and the parameter collection of `Mₑ` is an array or array interface type with element type `Eₑ`, and an identity conversion exists from `Eᵢ` to `Eₑ`
- Otherwise, no function member is better.

A `delegate*` is more specific than `void*`.

> *Note*: This is only applicable in unsafe code, and permits overloading on `void*` and a `delegate*` allowing the `&` operator to distinguish between the two. *end note*

#### 12.6.4.4 Better parameter-passing mode

It is permitted to have corresponding parameters in two overloaded methods differ only by parameter-passing mode provided one of the two parameters has value-passing mode, as follows:

<!-- Example: {template:"code-in-class-lib-without-using", name:"BetterParmPassingMode", replaceEllipsis:true} -->
```csharp
public static void M1(int p1) { ... }
public static void M1(in int p1) { ... }
```

Given `int i = 10;`, according to [§12.6.4.2](expressions.md#12642-applicable-function-member), the calls `M1(i)` and `M1(i + 5)` result in both overloads being applicable. In such cases, the method with the parameter-passing mode of value is the ***better parameter-passing mode choice***.

> *Note*: This preference for value passing mode does not select between parameters for an argument passed with `in`, `out`, or `ref`. *end note*

#### 12.6.4.5 Better conversion from expression

Given an implicit conversion `C₁` that converts from an expression `E` to a type `T₁`, and an implicit conversion `C₂` that converts from an expression `E` to a type `T₂`, `C₁` is a ***better conversion*** than `C₂` if one of the following holds:

- `E` is a *collection_expression* and `C₁` is a better collection conversion from expression than `C₂` (see definition below):
- `E` is not a *collection_expression* and one of the following holds:
  - `E` is a non-constant *interpolated_string_handler_expression* ([§12.8.3](expressions.md#1283-interpolated-string-expressions)), `C₁` is an implicit interpolated string handler conversion, `T₁` is an applicable interpolated string handler type, and `C₂` is not an implicit interpolated string handler conversion.
  - `C₁` is not an *anonymous function type conversion* ([§10.2.21](conversions.md#10221-anonymous-function-type-conversion)) and `C₂` is an *anonymous function type conversion*, or
  - `E` does not exactly match `T₂` and at least one of the following holds:
    - `E` exactly matches `T₁` and `E` does not exactly match `T₂` ([§12.6.4.6](expressions.md#12646-exactly-matching-expression)).
    - `E` exactly matches neither of `T₁` and `T₂`, and `C₁` is an implicit span conversion and `C₂` is not an implicit span conversion
    - `C₁` is not a conditional expression conversion and `C₂` is a conditional expression conversion.
    - `E` exactly matches both or neither of `T₁` and `T₂`, both or neither of `C₁` and `C₂` are an implicit span conversion, and `T₁` is a better conversion target than `T₂` ([§12.6.4.7](expressions.md#12647-better-conversion-target)) and either `C₁` and `C₂` are both conditional expression conversions or neither is a conditional expression conversion.
      - `V` is a function pointer type `delegate*<V₂..Vₖ, V₁>` and `U` is a function pointer type `delegate*<U₂..Uₖ, U₁>`, and the calling convention of `V` is identical to `U`, and the refness of `Vᵢ` is identical to `Uᵢ`.
        > *Note*: This is only applicable in unsafe code. *end note*
    - `E` is a method group ([§12.2](expressions.md#122-expression-classifications)), `T₁` is compatible ([§21.4](delegates.md#214-delegate-compatibility)) with the single best method from the method group for conversion `C₁`, and `T₂` is not compatible with the single best method from the method group for conversion `C₂`.

For overload resolution, an ***array or array interface type*** with element type `T` is a single-dimensional array type `T[]` or one of `System.Collections.Generic.IEnumerable<T>`, `System.Collections.Generic.IReadOnlyCollection<T>`, `System.Collections.Generic.IReadOnlyList<T>`, `System.Collections.Generic.ICollection<T>`, or `System.Collections.Generic.IList<T>`. The ***span types*** with element type `T` are `System.Span<T>` and `System.ReadOnlySpan<T>`.

Given the following:

- `E` is a collection expression with element expressions `[EL₁, EL₂, ..., ELₙ]`
- `T₁` and `T₂` are collection types
- `E₁` is the element type of `T₁`
- `E₂` is the element type of `T₂`
- `CE₁ᵢ` are the series of conversions from `ELᵢ` to `E₁`
- `CE₂ᵢ` are the series of conversions from `ELᵢ` to `E₂`

If there is an identity conversion from `E₁` to `E₂`, then the element conversions are as good as each other. Otherwise, the element conversions to `E₁` are ***better than the element conversions*** to `E₂` if:

- For every `ELᵢ`, `CE₁ᵢ` is at least as good as `CE₂ᵢ`, and
- There is at least one i where `CE₁ᵢ` is better than `CE₂ᵢ`

Otherwise, neither set of element conversions is better than the other, and they are also not as good as each other.

Conversion comparisons are made using better conversion from expression if `ELᵢ` is not a spread element. If `ELᵢ` is a spread element, use better conversion from the element type of the spread collection to `E₁` or `E₂`, respectively.

`C₁` is a ***better collection conversion from expression*** than `C₂` if:

- Both `T₁` and `T₂` are not *span types*, and `T₁` is implicitly convertible to `T₂`, and `T₂` is not implicitly convertible to `T₁`, or
- `E₁` does not have an identity conversion to `E₂`, and the element conversions to `E₁` are ***better than the element conversions*** to `E₂`, or
- `E₁` has an identity conversion to `E₂`, and one of the following holds:
  - `T₁` is `System.ReadOnlySpan<E₁>`, and `T₂` is `System.Span<E₂>`, or
  - `T₁` is `System.ReadOnlySpan<E₁>` or `System.Span<E₁>`, and `T₂` is an *array or array interface type* with *element type* `E₂`

Otherwise, neither collection type is better, and the result is ambiguous.

> *Example*: The following example shows the differences with overload resolution between array initializers and collection expressions:
>
> <!-- Example: {template:"standalone-lib", name:"CollectionExpressionsOverRes", ignoredWarnings:["CS8321"]} -->
> ```csharp
> class C
> {
>     static void Generic<T>(Span<T> value) { }
>     static void Generic<T>(T[] value) { }
>     static void SpanDerived(Span<string> value) { }
>     static void SpanDerived(object[] value) { }
>     static void ArrayDerived(Span<object> value) { }
>     static void ArrayDerived(string[] value) { }
>     static void M()
>     {
>         // Array initializers
>         Generic(new[] { "" });      // string[]
>         SpanDerived(new[] { "" });  // ambiguous
>         ArrayDerived(new[] { "" }); // string[]
>
>         // Collection expressions
>         Generic([""]);              // Span<string>
>         SpanDerived([""]);          // Span<string>
>         ArrayDerived([""]);         // ambiguous
>     }
> }
> ```
>
> *end example*

#### 12.6.4.6 Exactly matching expression

Given an expression `E` and a type `T`, `E` ***exactly matches*** `T` if one of the following holds:

- `E` has a type `S`, and an identity conversion exists from `S` to `T`
- `E` is an anonymous function, `T` is either a delegate type `D` or an expression tree type `Expression<D>` and one of the following holds:
  - An inferred return type `X` exists for `E` in the context of the parameter list of `D` ([§12.6.3.14](expressions.md#126314-inferred-return-type)), and an identity conversion exists from `X` to the return type of `D`
  - `E` is an `async` lambda with no return value, and `D` has a return type which is a non-generic `«TaskType»`
  - Either `E` is non-async and `D` has a return type `Y` or `E` is async and `D` has a return type `«TaskType»<Y>`([§15.15.1](classes.md#15151-general)), and one of the following holds:
    - The body of `E` is an expression that exactly matches `Y`
    - The body of `E` is a block where every return statement returns an expression that exactly matches `Y`

#### 12.6.4.7 Better conversion target

Given two types `T₁` and `T₂`, `T₁` is a ***better conversion target*** than `T₂` if one of the following holds:

- `T₁` is `System.ReadOnlySpan<E₁>`, `T₂` is `System.Span<E₂>`, and an identity conversion from `E₁` to `E₂` exists
- `T₁` is `System.ReadOnlySpan<E₁>`, `T₂` is `System.ReadOnlySpan<E₂>`, and an implicit conversion from `T₁` to `T₂` exists and no implicit conversion from `T₂` to `T₁` exists
- At least one of `T₁` or `T₂` is not `System.ReadOnlySpan<Eᵢ>` and is not `System.Span<Eᵢ>`, and an implicit conversion from `T₁` to `T₂` exists and no implicit conversion from `T₂` to `T₁` exists
- `T₁` is `«TaskType»<S₁>`([§15.15.1](classes.md#15151-general)), `T₂` is `«TaskType»<S₂>`, and `S₁` is a better conversion target than `S₂`
- `T₁` is `«TaskType»<S₁>`([§15.15.1](classes.md#15151-general)), `T₂` is `«TaskType»<S₂>`, and `T₁` is more specialized than `T₂`
- `T₁` is `S₁` or `S₁?` where `S₁` is a signed integral type, and `T₂` is `S₂` or `S₂?` where `S₂` is an unsigned integral type. Specifically:
  - `S₁` is `sbyte` and `S₂` is `byte`, `ushort`, `uint`, `nuint`, or `ulong`
  - `S₁` is `short` and `S₂` is `ushort`, `uint`, `nuint`, or `ulong`
  - `S₁` is `int` and `S₂` is `uint`, `nuint`, or `ulong`
  - `S₁` is `nint` and `S₂` is `nuint` or `ulong`
  - `S₁` is `long` and `S₂` is `nuint` or `ulong`

#### 12.6.4.8 Overloading in generic classes

> *Note*: While signatures as declared shall be unique ([§8.6](types.md#86-expression-tree-types)), it is possible that substitution of type arguments results in identical signatures. In such a situation, overload resolution will pick the most specific ([§12.6.4.3](expressions.md#12643-better-function-member)) of the original signatures (before substitution of type arguments), if it exists, and otherwise report an error. *end note*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Example*: The following examples show overloads that are valid and invalid according to this rule:
>
> <!-- Example: {template:"standalone-lib-without-using", name:"OverloadingInGenericClasses", replaceEllipsis:true} -->
> ```csharp
> public interface I1<T> { ... }
> public interface I2<T> { ... }
>
> public abstract class G1<U>
> {
>     public abstract int F1(U u);           // Overload resolution for G<int>.F1
>     public abstract int F1(int i);         // will pick non-generic
>
>     public abstract void F2(I1<U> a);      // Valid overload
>     public abstract void F2(I2<U> a);
> }
>
> abstract class G2<U,V>
> {
>     public abstract void F3(U u, V v);     // Valid, but overload resolution for
>     public abstract void F3(V v, U u);     // G2<int,int>.F3 will fail
>
>     public abstract void F4(U u, I1<V> v); // Valid, but overload resolution for
>     public abstract void F4(I1<V> v, U u); // G2<I1<int>,int>.F4 will fail
>
>     public abstract void F5(U u1, I1<V> v2);   // Valid overload
>     public abstract void F5(V v1, U u2);
>
>     public abstract void F6(ref U u);      // Valid overload
>     public abstract void F6(out V v);
> }
> ```
>
> *end example*

### 12.6.5 Compile-time checking of dynamic member invocation

Even though overload resolution of a dynamically bound operation takes place at run-time, it is sometimes possible at compile-time to know the list of function members from which an overload will be chosen:

- For a delegate invocation ([§12.8.10.4](expressions.md#128104-delegate-invocations)), the list is a single function member with the same parameter list as the *delegate_type* of the invocation
- For a method invocation ([§12.8.10.2](expressions.md#128102-method-invocations)) on a type, or on a value whose static type is not dynamic, the set of accessible methods in the method group is known at compile-time.
- For an object creation expression ([§12.8.18.2](expressions.md#128182-object-creation-expressions)) the set of accessible constructors in the type is known at compile-time.
- For an indexer access ([§12.8.12.5](expressions.md#128125-indexer-access)) the set of accessible indexers in the receiver is known at compile-time.

In these cases a limited compile-time check is performed on each member in the known set of function members, to see if it can be known for certain never to be invoked at run-time. For each function member `F` a modified parameter and argument list are constructed:

- First, if `F` is a generic method and type arguments were provided, then those are substituted for the type parameters in the parameter list. However, if type arguments were not provided, no such substitution happens.
- Then, any parameter whose type is open (i.e., contains a type parameter; see [§8.4.3](types.md#843-open-and-closed-types)) is elided, along with its corresponding arguments.

For `F` to pass the check, all of the following shall hold:

- The modified parameter list for `F` is applicable to the modified argument list in terms of [§12.6.4.2](expressions.md#12642-applicable-function-member).
- All constructed types in the modified parameter list satisfy their constraints ([§8.4.5](types.md#845-satisfying-constraints)).
- If the type parameters of `F` were substituted in the step above, their constraints are satisfied.
- If `F` is a static method, the method group shall not have resulted from a *member_access* whose receiver is known at compile-time to be a variable or value.
- If `F` is an instance method, the method group shall not have resulted from a *member_access* whose receiver is known at compile-time to be a type.

If no candidate passes this test, a compile-time error occurs.

### 12.6.6 Function member invocation

#### 12.6.6.1 General

This subclause describes the process that takes place at run-time to invoke a particular function member. It is assumed that a binding-time process has already determined the particular member to invoke, possibly by applying overload resolution to a set of candidate function members.

For purposes of describing the invocation process, function members are divided into two categories:

- Static function members. These are static methods, static property accessors, and user-defined operators. Static function members are always non-virtual.
- Instance function members. These are instance methods, instance constructors, instance property accessors, and indexer accessors. Instance function members are either non-virtual or virtual, and are always invoked on a particular instance. The instance is computed by an instance expression, and it becomes accessible within the function member as `this` ([§12.8.14](expressions.md#12814-this-access)). For an instance constructor, the instance expression is taken to be the newly allocated object.

The run-time processing of a function member invocation consists of the following steps, where `M` is the function member and, if `M` is an instance member, `E` is the instance expression:

- If `M` is a static function member:
  - The argument list is evaluated as described in [§12.6.2](expressions.md#1262-argument-lists).
  - `M` is invoked.
- Otherwise, if the type of `E` is a value-type `V`, and `M` is declared or overridden in `V`:
  - `E` is evaluated. If this evaluation causes an exception, then no further steps are executed. For an instance constructor, this evaluation consists of allocating storage (typically from an execution stack) for the new object. In this case `E` is classified as a variable.
  - If `E` is not classified as a variable, or if `V` is not a readonly struct type ([§16.2.2](structs.md#1622-struct-modifiers)) and `M` is not a readonly function member ([§16.8.12](structs.md#16812-methods)), and `E` is one of:
    - an input parameter ([§15.6.2.3.2](classes.md#156232-input-parameters)), or
    - a `readonly` field ([§15.5.3](classes.md#1553-readonly-fields)), or
    - a `readonly` reference variable or return ([§9.7](variables.md#97-reference-variables-and-returns)),
  then a temporary local variable of `E`’s type is created and the value of `E` is assigned to that variable. `E` is then reclassified as a reference to that temporary local variable. The temporary variable is accessible as `this` within `M`, but not in any other way. Thus, only when `E` can be written is it possible for the caller to observe the changes that `M` makes to `this`.
  - The argument list is evaluated as described in [§12.6.2](expressions.md#1262-argument-lists).
  - `M` is invoked. The variable referenced by `E` becomes the variable referenced by `this`.
- Otherwise:
  - `E` is evaluated. If this evaluation causes an exception, then no further steps are executed.
  - The argument list is evaluated as described in [§12.6.2](expressions.md#1262-argument-lists).
  - If the type of `E` is a *value_type*, a boxing conversion ([§10.2.9](conversions.md#1029-boxing-conversions)) is performed to convert `E` to a *class_type*, and `E` is considered to be of that *class_type* in the following steps. If the *value_type* is an *enum_type*, the *class_type* is `System.Enum;` otherwise, it is `System.ValueType`.
  - The value of `E` is checked to be valid. If the value of `E` is null, a `System.NullReferenceException` is thrown and no further steps are executed.
  - The function member implementation to invoke is determined:
    - If the binding-time type of `E` is an interface, the function member to invoke is the implementation of `M` provided by the run-time type of the instance referenced by `E`. This function member is determined by applying the interface mapping rules ([§19.6.5](interfaces.md#1965-interface-mapping)) to determine the implementation of `M` provided by the run-time type of the instance referenced by `E`.
    - Otherwise, if `M` is a virtual function member, the function member to invoke is the implementation of `M` provided by the run-time type of the instance referenced by `E`. This function member is determined by applying the rules for determining the most derived implementation ([§15.6.4](classes.md#1564-virtual-methods)) of `M` with respect to the run-time type of the instance referenced by `E`.
    - Otherwise, `M` is a non-virtual function member, and the function member to invoke is `M` itself.
  - The function member implementation determined in the step above is invoked. The object referenced by `E` becomes the object referenced by this.

> *Note:* [§12.2](expressions.md#122-expression-classifications) classifies property access as invoking the corresponding function member, either the `get` accessor or the `set` accessor. The process above is followed for invoking that accessor. *end note*

The result of the invocation of an instance constructor ([§12.8.18.2](expressions.md#128182-object-creation-expressions)) is the value created. The result of the invocation of any other function member is the value, if any, returned ([§13.10.5](statements.md#13105-the-return-statement)) from its body.

#### 12.6.6.2 Invocations on boxed instances

A function member implemented in a *value_type* can be invoked through a boxed instance of that *value_type* in the following situations:

- When the function member is an override of a method inherited from type *class_type* and is invoked through an instance expression of that *class_type*.
  > *Note*: The *class_type* will always be one of `System.Object`, `System.ValueType` or `System.Enum`. *end note*
- When the function member is an implementation of an interface function member and is invoked through an instance expression of an *interface_type*.
- When the function member is invoked through a delegate.

In these situations, the boxed instance is considered to contain a variable of the *value_type*, and this variable becomes the variable referenced by this within the function member invocation.

> *Note*: In particular, this means that when a function member is invoked on a boxed instance, it is possible for the function member to modify the value contained in the boxed instance. *end note*

## 12.7 Deconstruction

Deconstruction is a compile-time transformation whereby an expression is replaced by a *tuple-literal* of individual expressions. Deconstruction is used in deconstructing assignment ([§12.24.3](expressions.md#12243-deconstructing-assignment)).

An expression `E`, with a type `S` other than `dynamic`, can be ***deconstructed*** to a *tuple-literal* if one of the following hold:

- If `E` is a *tuple-literal* the result of deconstruction is the expression `E` itself.

- Otherwise, if `E` has a tuple type `(T₁, …, Tₙ)`, then the result of deconstruction is semantically equivalent to the expression `(E.Item1, …, E.Itemn)` except `E` is evaluated only once.

- Otherwise if there is a unique instance or extension method `S.Deconstruct`; with `n ≥ 2` output parameters, with types `T₁` to `Tₙ`, and no other parameters; then `E` can be deconstructed. The result of the deconstruction is semantically equivalent to replacing `E` with the following pseudo-code:

  >```csharp
  > E.Deconstruct(out T1 v1, …, out TN vn) andThen (v1, …, vn);
  >```

  Where `andThen` is a pseudo C# operation which performs its left-hand operand and then returns its right-operand as the result.

  > *Note*: `andThen` is equivalent to C & C++’s comma operator. *end note*

If none of the above hold `E` cannot be deconstructed, which is a compile-time error.

> *Note*: When deconstruction is used in a context where only individual elements of the *tuple-literal* are used (such as part of a deconstructing assignment) then an implementation is explicitly allowed to elide creating a tuple value from the *tuple-literal* provided the observable semantics remain the same, as specified in *Eliding tuples* ([§8.3.11.2](types.md#83112-eliding-intermediate-tuple-creation)). *end note*

## 12.8 Primary expressions

### 12.8.1 General

Primary expressions include the simplest forms of expressions.

```ANTLR
primary_expression
    : literal
    | interpolated_string_expression
    | simple_name
    | parenthesized_expression
    | tuple_literal
    | member_access
    | null_conditional_member_access
    | invocation_expression
    | element_access
    | null_conditional_element_access
    | this_access
    | field_expression
    | base_access
    | post_increment_expression
    | post_decrement_expression
    | null_forgiving_expression
    | array_creation_expression
    | object_creation_expression
    | delegate_creation_expression
    | anonymous_object_creation_expression
    | typeof_expression
    | sizeof_expression
    | checked_expression
    | unchecked_expression
    | default_value_expression
    | nameof_expression
    | anonymous_method_expression
    | pointer_member_access     // unsafe code support
    | pointer_element_access    // unsafe code support
    | stackalloc_expression
    | collection_expression
    ;
```

> *Note*: This grammar rule is not ANTLR-ready as it is part of a set of mutually left-recursive rules (`primary_expression`, `member_access`, `invocation_expression`, `element_access`, `post_increment_expression`, `post_decrement_expression`, `null_forgiving_expression`, `pointer_member_access` and `pointer_element_access`) which ANTLR does not handle. Standard techniques can be used to transform the grammar to remove the mutual left-recursion. This Standard does not do this as not all parsing strategies require it (e.g. an LALR parser would not) and doing so would obfuscate the structure and description. *end note*

*pointer_member_access* ([§24.6.3](unsafe-code.md#2463-pointer-member-access)) and *pointer_element_access* ([§24.6.4](unsafe-code.md#2464-pointer-element-access)) are only available in unsafe code ([§24](unsafe-code.md#24-unsafe-code)).

### 12.8.2 Literals

A *primary_expression* that consists of a *literal* ([§6.4.5](lexical-structure.md#645-literals)) is classified as a value.

### 12.8.3 Interpolated string expressions

An *interpolated_string_expression* begins with one or more `$` characters, optionally combined with `@` (for an interpolated verbatim string), and is immediately followed by text within `"` or `"""`-style delimiters. Within the quoted text there are zero or more ***interpolations*** delimited by one or more `{` and `}` characters, each of which encloses an *expression* and optional formatting specifications. Any quoted text that is not part of an interpolation (as defined by the grammar rules *Interpolated_Regular_String_Mid*, *Interpolated_Verbatim_String_Mid*, and *Interpolated_Raw_String_Mid* shown below) is part of an *interpolated string expression segment*. As such, the quoted text contains zero or more interpolated string expression segments. Consider the following *interpolated_string_expression*:

```csharp
$"val = {{{val,4:X}}}; 2 * val = {2 * val}."
```

This contains the interpolated string expression segments `"val = {"`, `"}; 2 * val = "`, and `"."`, the first of which factors in the presence of the open/close brace escape sequences described in the grammar below. The quoted text also contains the interpolations `"{val,4:X}"` and `"{2 * val}"`.

An *interpolated_string_expression* has one of the following forms; regular (*interpolated_regular_string_expression*),
verbatim (*interpolated_verbatim_string_expression*), and raw (*interpolated_raw_string_expression*); which are lexically similar to, but differ semantically from, the corresponding forms of string literals ([§6.4.5.6](lexical-structure.md#6456-string-literals)).

An *interpolated_string_handler_expression* identifies the expressions eligible for an implicit interpolated string handler conversion ([§10.2.5](conversions.md#1025-implicit-interpolated-string-conversions)). The productions below include additions, parentheses, and null-forgiving operators without changing the ordinary expression grammar or operator precedence ([§12.4.2](expressions.md#1242-operator-precedence-and-associativity)).

```ANTLR
interpolated_string_expression
    : interpolated_regular_string_expression
    | interpolated_verbatim_string_expression
    | interpolated_raw_string_expression
    ;

interpolated_string_handler_expression
    : interpolated_string_handler_operand
    | interpolated_string_handler_expression '+'
      interpolated_string_handler_operand
    ;

interpolated_string_handler_operand
    : interpolated_string_expression
    | '(' interpolated_string_handler_expression ')'
    | interpolated_string_handler_operand '!'
    ;

// interpolated regular string expressions

interpolated_regular_string_expression
    : Interpolated_Regular_String_Start Interpolated_Regular_String_Mid?
      ('{' regular_interpolation '}' Interpolated_Regular_String_Mid?)*
      Interpolated_Regular_String_End
    ;

regular_interpolation
    : expression (',' interpolation_minimum_width)?
      Regular_Interpolation_Format?
    ;

interpolation_minimum_width
    : constant_expression
    ;

Interpolated_Regular_String_Start
    : '$"'
    ;

// the following three lexical rules are context sensitive, see details below

Interpolated_Regular_String_Mid
    : Interpolated_Regular_String_Element+
    ;

Regular_Interpolation_Format
    : ':' Interpolated_Regular_String_Element+
    ;

Interpolated_Regular_String_End
    : '"'
    ;

fragment Interpolated_Regular_String_Element
    : Interpolated_Regular_String_Character
    | Simple_Escape_Sequence
    | Hexadecimal_Escape_Sequence
    | Unicode_Escape_Sequence
    | Open_Brace_Escape_Sequence
    | Close_Brace_Escape_Sequence
    ;

fragment Interpolated_Regular_String_Character
    // Any character except " (U+0022), \\ (U+005C),
    // { (U+007B), } (U+007D), and New_Line_Character.
    : ~["\\{}\u000D\u000A\u0085\u2028\u2029]
    ;

// interpolated verbatim string expressions

interpolated_verbatim_string_expression
    : Interpolated_Verbatim_String_Start Interpolated_Verbatim_String_Mid?
      ('{' verbatim_interpolation '}' Interpolated_Verbatim_String_Mid?)*
      Interpolated_Verbatim_String_End
    ;

verbatim_interpolation
    : expression (',' interpolation_minimum_width)?
      Verbatim_Interpolation_Format?
    ;

Interpolated_Verbatim_String_Start
    : '$@"'
    | '@$"'
    ;

// the following three lexical rules are context sensitive, see details below

Interpolated_Verbatim_String_Mid
    : Interpolated_Verbatim_String_Element+
    ;

Verbatim_Interpolation_Format
    : ':' Interpolated_Verbatim_String_Element+
    ;

Interpolated_Verbatim_String_End
    : '"'
    ;

fragment Interpolated_Verbatim_String_Element
    : Interpolated_Verbatim_String_Character
    | Quote_Escape_Sequence
    | Open_Brace_Escape_Sequence
    | Close_Brace_Escape_Sequence
    ;

fragment Interpolated_Verbatim_String_Character
    : ~["{}]    // Any character except " (U+0022), { (U+007B) and } (U+007D)
    ;

// lexical fragments used by both regular and verbatim interpolated strings

fragment Open_Brace_Escape_Sequence
    : '{{'
    ;

fragment Close_Brace_Escape_Sequence
    : '}}'
    ;

// interpolated raw string expressions

interpolated_raw_string_expression
    : single_line_interpolated_raw_string_expression
    | multi_line_interpolated_raw_string_expression
    ;

single_line_interpolated_raw_string_expression
    : Interpolated_Raw_String_Start
        (Interpolated_Raw_String_Mid | raw_interpolation)+
        Interpolated_Raw_String_End
    ;

Interpolated_Raw_String_Prefix
    : '$'+
    ;

Interpolated_Raw_String_Start
    : Interpolated_Raw_String_Prefix  Raw_String_Literal_Delimiter
    ;

// the following two lexical rules are context sensitive, see details below

Interpolated_Raw_String_Mid
    : Raw_String_Literal_Character+
    ;

Interpolated_Raw_String_End
    : Raw_String_Literal_Delimiter
    ;

raw_interpolation
    : raw_interpolation_start expression
        (',' interpolation_minimum_width)? Raw_Interpolation_Format?
        raw_interpolation_end
    ;

raw_interpolation_start
    : '{'+
    ;

raw_interpolation_end
    : '}'+
    ;

// the following lexical rule is context sensitive, see details below

Raw_Interpolation_Format
    : ':' Interpolated_Raw_String_Character+
    ;

fragment Interpolated_Raw_String_Character
    // Any character except " (U+0022),
    // { (U+007B), } (U+007D), and New_Line_Character.
    : ~["{}\u000D\u000A\u0085\u2028\u2029]
    ;

multi_line_interpolated_raw_string_expression
    : Interpolated_Raw_String_Start Whitespace* New_Line
      (Interpolated_Raw_String_Mid | raw_interpolation | New_Line)* New_Line
      Whitespace* Interpolated_Raw_String_End
    ;
```

A number of the lexical rules defined above are *context sensitive* as follows:

| **Rule** | **Contextual Requirements** |
| :------- | :-------------------------- |
| *Interpolated_Regular_String_Mid* | Only recognised after an *Interpolated_Regular_String_Start*, between any following interpolations, and before the corresponding *Interpolated_Regular_String_End*. |
| *Regular_Interpolation_Format* | Only recognised within a *regular_interpolation* and when the starting colon (:) is not nested within any kind of bracket (parentheses/braces/square). |
| *Interpolated_Regular_String_End* | Only recognised after an *Interpolated_Regular_String_Start* and only if any intervening tokens are either *Interpolated_Regular_String_Mid*s or tokens that can be part of *regular_interpolation*s, including tokens for any *interpolated_regular_string_expression*s contained within such interpolations. |
| *Interpolated_Verbatim_String_Mid* *Verbatim_Interpolation_Format* *Interpolated_Verbatim_String_End* | Recognition of these three rules follows that of the corresponding first three rules above with each mentioned *regular* grammar rule replaced by the corresponding *verbatim* one. |
| *Interpolated_Raw_String_Mid* | Only recognised in the literal text after an *Interpolated_Raw_String_Start*, between any following *raw_interpolation*s, and before the corresponding *Interpolated_Raw_String_End*, subject to the delimiter and brace rules below. |
| *Raw_Interpolation_Format* | Only recognised within a *raw_interpolation* when the starting colon (:) is not nested within any kind of bracket (parentheses/braces/square). The first `}` following the format text begins the *raw_interpolation_end*. |
| *Interpolated_Raw_String_End* | Only recognised outside a *raw_interpolation*, with the quote count and position required below. |

Expressions within a *regular_interpolation* follow the ordinary lexical rules ([§6.3](lexical-structure.md#63-lexical-analysis)), so line terminators, white space, and comments are permitted as in other expressions.

> *Note*: The above rules are context sensitive as their definitions overlap with those of
other tokens in the language. *end note*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Note*: The above grammar is not ANTLR-ready due to the context sensitive lexical rules. As with
other lexer generators ANTLR supports context sensitive lexical rules, for example using its *lexical modes*,
but this is an implementation detail and therefore not part of this specification. *end note*

For an *interpolated_raw_string_expression*, let *N* be the number of `$` characters in its *Interpolated_Raw_String_Prefix*:

- Each *raw_interpolation_start* consists of exactly *N* `{` characters, and its corresponding *raw_interpolation_end* consists of exactly *N* `}` characters.
- Each sequence of contiguous `{` characters or contiguous `}` characters in a literal segment has fewer than *N* characters. A sequence adjoining an interpolation delimiter therefore has at most 2 × *N* − 1 characters: the last *N* opening braces start the interpolation, and the first *N* closing braces end it. The remaining braces belong to the adjoining literal segment.
- The quote-delimiter rules for raw string literals ([§6.4.5.6](lexical-structure.md#6456-string-literals)) apply to the outer quote delimiters and to quote sequences in the literal segments. In particular, the start delimiter is the longest contiguous quote sequence after the prefix, the end delimiter has the same length, and quote sequences in literal segments are shorter. A single-line form has nonempty content, counting an interpolation as content, and its literal text contains no *New_Line*s.

The literal segments of a raw interpolated string expression are decoded using the raw string literal value rules ([§6.4.5.6](lexical-structure.md#6456-string-literals)), with each *raw_interpolation* treated as an indivisible non-whitespace content item. An interpolation starting a content line shall be preceded by the entire indentation whitespace. Line breaks within an interpolation are not content-line separators; literal text following its closing braces continues the same content line. Indentation removal affects only literal segments, not the contents or results of interpolations.

The format-specifier text of a *Raw_Interpolation_Format* is the exact sequence of characters following its colon, excluding the closing interpolation delimiter. Backslashes are retained, and no C# escape sequences are processed in either raw literal segments or raw format-specifier text. The character restrictions in the grammar for *Raw_Interpolation_Format* apply independently of the quote and dollar counts; in particular, a quote or opening brace is not raw format text, and a closing brace begins the closing interpolation delimiter.

These delimiter and decoding rules apply before string formatting, `FormattableString` construction, or handler processing. Any interpretation of a raw format specifier by the selected formatting operation is separate from C# decoding.

An *interpolated_string_expression* is classified as a value. If it is immediately converted to `System.IFormattable` or `System.FormattableString` with an implicit interpolated string conversion ([§10.2.5](conversions.md#1025-implicit-interpolated-string-conversions)), it has that type. If it is converted to a custom interpolated string handler type, the handler conversion produces a value of that type ([§23.5.11.1](attributes.md#235111-custom-interpolated-string-expression-handlers)). Otherwise, the expression has type `string`, including when used in an implicitly typed local, a return expression, or another expression without a handler target.

A handler conversion applies whenever a handler target is selected, even if the *interpolated_string_handler_expression* is constant or has no interpolations. A constant interpolated string of type `string` is evaluated at compile time. For other string-valued interpolations, when `System.Runtime.CompilerServices.DefaultInterpolatedStringHandler` is available and the context supports its use, the compiler may use the handler pattern and obtain the string by calling `ToStringAndClear` on the handler. Otherwise, the formatting semantics below apply.

> *Note*: Constants require no run-time handler. Contexts such as expression trees or interpolation expressions containing `await` can require fallback rather than a ref struct handler temporary. This does not change the general type rule or require a default handler to be present in the target library. *end note*

These rules are illustrated by the following:

```csharp
static void M(string s) { }
static void M(SomeInterpolatedStringHandler s) { }

int val = 255;
M($"no interpolations");// invokes M(string)
M($"{val}");            // invokes M(SomeInterpolatedStringHandler)
string s1 = $"{val}";   // string result; default handler can be used
M(s1);                  // invokes M(string)
SomeInterpolatedStringHandler str2 = $"{val}";   // custom handler used
M(str2);                // invokes M(SomeInterpolatedStringHandler)
```

The remainder of this subclause specifies string formatting, `FormattableString` construction, and constant interpolation. Custom handler append methods define their own processing of literal segments and interpolations ([§23.5.11.1](attributes.md#235111-custom-interpolated-string-expression-handlers)).

The meaning of an interpolation (*regular_interpolation*, *verbatim_interpolation*, and *raw_interpolation*) is to format the value of the *expression* as a `string` either according to the format specified by the *Regular_Interpolation_Format*, *Verbatim_Interpolation_Format*, or *Raw_Interpolation_Format*, or according to a default format for the type of *expression*. The formatted string is then modified by the *interpolation_minimum_width*, if any, to produce the final `string` to be interpolated into the *interpolated_string_expression*.

In an *interpolation_minimum_width* the *constant_expression* shall have an implicit conversion to `int`. Let the *field width* be the absolute value of this *constant_expression* and the *alignment* be the sign (positive or negative) of the value of this *constant_expression*:

- If the value of field width is less than or equal to the length of the formatted string the formatted string is not modified.
- Otherwise the formatted string is padded with white space characters so that its length is equal to field width:
  - If the alignment is positive the formatted string is right-aligned by prepending the padding,
  - Otherwise it is left-aligned by appending the padding.

For a conversion to `System.IFormattable` or `System.FormattableString`, the expression is evaluated as an invocation of `System.Runtime.CompilerServices.FormattableStringFactory.Create`. For a nonconstant string result that does not use the default handler pattern, its formatting is defined by `string.Format`. An implementation may use an equivalent formatting strategy.

In each case, the first argument is a *format string literal* constructed by traversing the literal segments and interpolations in textual order:

- Each literal segment contributes its decoded string characters, with each literal `{` or `}` doubled for composite formatting. String delimiters are not included.
- Each interpolation contributes a placeholder consisting of `{`, its zero-based decimal index, an optional comma followed by its *interpolation_minimum_width* value, an optional colon followed by its format-specifier text, and `}`.

The second argument is an `object[]` containing the values of the interpolation expressions in textual order, each converted to `object`. Thus the invocations have the form `FormattableStringFactory.Create(format, new object[] { ... })` or `string.Format(format, new object[] { ... })`. For `IFormattable`, the factory result is converted to that interface type. Factory construction captures the values without formatting them.

When an *interpolated_string_expression* contains multiple interpolations, the expressions in those interpolations are evaluated in textual order from the left to right.

*Example*:

This example uses the following format specification features:

- the `X` format specification which formats integers as uppercase hexadecimal,
- the default format for a `string` value is the value itself,
- positive alignment values that right-justify within the specified minimum field width,
- negative alignment values that left-justify within the specified minimum field width,
- defined constants for the *interpolation_minimum_width*, and
- that `{{` and `}}` are formatted as `{` and `}` respectively.

Given:

<!-- Example: {template:"standalone-console-without-using", name:"InterpolatedStringExpressions", ignoredWarnings:["CS0219"]} -->
```csharp
string text = "red";
int number = 14;
const int width = -4;
```

Then:

| **Interpolated String Expression**   | **Equivalent Meaning As `string`**                            | **Value**    |
| :----------------------------------- | :------------------------------------------------------------ | :----------- |
| `$"{text}"`                          | `string.Format("{0}", text)`                                  | `"red"`      |
| `$"{{text}}"`                        | `string.Format("{{text}})`                                    | `"{text}"`   |
| `$"{ text , 4 }"`                    | `string.Format("{0,4}", text)`                                | `" red"`     |
| `$"{ text , width }"`                | `string.Format("{0,-4}", text)`                               | `"red "`     |
| `$"{number:X}"`                      | `string.Format("{0:X}", number)`                              | `"E"`        |
| `$"{text + '?'} {number % 3}"`       | `string.Format("{0} {1}", text + '?', number % 3)`            | `"red? 2"`   |
| `$"{text + $"[{number}]"}"`          | `string.Format("{0}", text + string.Format("[{0}]", number))` | `"red[14]"`  |
| `$"{(number==0?"Zero":"Non-zero")}"` | `string.Format("{0}", (number==0?"Zero":"Non-zero"))`         | `"Non-zero"` |
| `$$""""{number}""""`                 | `string.Format("{{number}}")`                                 | `"{number}"` |
| `$$"""{{number}}"""`                 | `string.Format("{0}", number)`                                | `"14"`       |
| `$$"""""{{{number}}}"""""`           | `string.Format("{{{0}}}", number)`                            | `"{14}"`     |

*end example*

A *constant interpolated string* is an *interpolated_string_expression* that contains

- no interpolations, or
- interpolations whose *expression*s are non-null constant expressions of type `string`, and these interpolations have no *interpolation_minimum_width*, *Regular_Interpolation_Format*, *Verbatim_Interpolation_Format*, or *Raw_Interpolation_Format* specifiers.

For example, $“Hello”, $“{cs1}, world!” (given `const string cs1 = $"Hello";`), $“{“Hello,” + $“world!"}”, and $“xxx{(true ? $“{“X”}” : $“{$“{“Y”}”}”)}yyy” are all constant interpolated strings. However, $“{123}” and $“{“abc”}{123.45}” are not.

> *Example*: A null-valued string constant does not make an interpolation constant:
>
> <!-- Example: {template:"standalone-console", name:"ConstantInterpolationNull", expectedErrors:["CS0133"]} -->
> ```csharp
> const string word = "hello";
> const string valid = $"{word}";
> const string missing = null;
> const string invalid = $"{missing}"; // Error
> Console.WriteLine(valid + invalid);
> ```
>
> *end example*

When an *interpolated_string_handler_expression* is converted to a handler, its interpolated string components are processed from left to right using one handler instance and the aggregate literal length and interpolation count. Parentheses and null-forgiving operators do not introduce additional handler instances or prevent short-circuiting across components. The grammar excludes casts, `as` expressions, and ordinary string-valued operands.

> *Example*: String-valued interpolation retains its type and fallback behavior in different contexts:
>
> <!-- Example: {template:"standalone-console", name:"InterpolationContexts", expectedOutput:["F", "7", "15", "1", "{  F}", "{{{0,3:X}}}", "1", "{  F}"]} -->
> ```csharp
> class Program
> {
>     static string Text() => $"{7}";
>     static async Task Main()
>     {
>         int value = 15;
>         var text = $"{value:X}";
>         Console.WriteLine(text);
>         Console.WriteLine(Text());
>         string conditional = value > 0 ? $"{value}" : "unused";
>         Console.WriteLine(conditional);
>         Console.WriteLine($"{await Task.FromResult(1)}");
>         Expression<Func<int, string>> tree = n => $"{{{n,3:X}}}";
>         Console.WriteLine(tree.Compile()(value));
>         FormattableString formattable = $"{{{value,3:X}}}";
>         Console.WriteLine(formattable.Format);
>         Console.WriteLine(formattable.ArgumentCount);
>         Console.WriteLine(formattable.ToString(System.Globalization.CultureInfo.InvariantCulture));
>     }
> }
> ```
>
> *end example*

### 12.8.4 Simple names

A *simple_name* consists of an identifier, optionally followed by a *type_argument_list* or a *generic_dimension_specifier*:

```ANTLR
simple_name
    : identifier (type_argument_list | generic_dimension_specifier)?
    ;
```

A *simple_name* consists of an identifier `I`, optionally followed by a *type_argument_list* or a *generic_dimension_specifier*. Let `e` be the number of type arguments in the *type_argument_list*, or one more than the number of commas in the *generic_dimension_specifier*, or zero if neither is present. For a *simple_name* within a *nameof_expression*, the additional lookup rules in [§12.8.24](expressions.md#12824-the-nameof-operator) apply.

For the namespace lookup steps in this subclause and [§7.7.1](basic-concepts.md#771-general), let *D* be the set of directives considered at namespace `N`. If `N` is the global namespace, *D* consists of the *extern_alias_directive*s and *using_directive*s in the containing compilation unit, together with the *global_using_directive*s in all compilation units in the program. Otherwise, *D* consists of the *extern_alias_directive*s and *using_directive*s in the enclosing namespace declaration for `N`, if any. Only directives whose scope includes the location of the name being resolved are considered. The exclusions when resolving directive targets are specified in [§14.5](namespaces.md#145-global-using-directives) and [§14.6](namespaces.md#146-using-directives).

Namespace members and imported members are subject to the file-local type filtering rules in [§7.7.1](basic-concepts.md#771-general).

> *Note*: Global using directives participate at the global-namespace step, not at each inner-namespace step. Their scope includes nested namespaces, but lookup in an inner namespace can find a declaration or import before reaching the global namespace. *end note*

The *simple_name* is evaluated and classified as follows:

- If `e` is zero and the *simple_name* appears within a local variable declaration space ([§7.2](basic-concepts.md#72-declarations)) that directly contains a local variable, parameter (with the exception of discard parameters ([§12.22.2](expressions.md#12222-anonymous-function-signatures))), or constant with name `I`, then the *simple_name* refers to that local variable, parameter or constant and is classified as a variable or value.
- If `e` is zero and the *simple_name* appears within a generic method declaration but outside the *attributes* of its *method_declaration*, and if that declaration includes a type parameter with name `I`, then the *simple_name* refers to that type parameter.
- If `e` is zero and the *simple_name* appears within a `nameof` expression in an attribute on the method declaration or its parameters, and if that declaration includes a parameter or type parameter with name `I`, then the *simple_name* refers to that parameter or type parameter.
- If `e` is zero and the *simple_name* appears within a `nameof` expression in an attribute on a delegate declaration, its type parameters, or its parameters ([§21.2](delegates.md#212-delegate-declarations)), and if that declaration includes a parameter with name `I`, then the *simple_name* refers to that parameter and is classified as a variable or value.
- Otherwise, for each instance type `T` ([§15.3.2](classes.md#1532-the-instance-type)), starting with the instance type of the immediately enclosing type declaration and continuing with the instance type of each enclosing class or struct declaration (if any):
  - If the declaration of `T` includes a primary constructor parameter `I` and the reference occurs within the `argument_list` of `T`’s `class_base` or within an initializer of a field, property or event of `T`, the result is the primary constructor parameter `I`.
  - Otherwise, if `e` is zero and the declaration of `T` includes a type parameter with name `I`, then the *simple_name* refers to that type parameter.
  - Otherwise, if a member lookup ([§12.5](expressions.md#125-member-lookup)) of `I` in `T` with `e` type arguments produces a match:
    - If `T` is the instance type of the immediately enclosing class or struct type and the lookup identifies one or more methods, the result is a method group with an associated instance expression of `this`. If a type argument list was specified, it is used in calling a generic method ([§12.8.10.2](expressions.md#128102-method-invocations)).
    - Otherwise, if `T` is the instance type of the immediately enclosing class or struct type, if the lookup identifies an instance member, and if the reference occurs within the *block* of an instance constructor, an instance method, an instance accessor ([§12.2.1](expressions.md#1221-general)), or a finalizer ([§15.13](classes.md#1513-finalizers)), the result is the same as a member access ([§12.8.7](expressions.md#1287-member-access)) of the form `this.I`. This can only happen when `e` is zero.
    - Otherwise, the result is the same as a member access ([§12.8.7](expressions.md#1287-member-access)) of the form `T.I`, followed by the same *type_argument_list* or *generic_dimension_specifier*, if any, as the *simple_name*.
  - Otherwise, if the declaration of `T` includes a primary constructor parameter `I`, the result is the primary constructor parameter `I`.
- Otherwise, for each namespace `N`, starting with the namespace in which the *simple_name* occurs, continuing with each enclosing namespace (if any), and ending with the global namespace, the following steps are evaluated until an entity is located:
  - If `N` is the global namespace, the current *compilation_unit* contains top-level statements ([§7.1.3](basic-concepts.md#713-using-top-level-statements)) and a declaration for *simple_name* occurs directly within the *method_body* ([§15.6.1](classes.md#1561-general)) of the generated entry-point method ([§7.1.3](basic-concepts.md#713-using-top-level-statements)), then:
    - The access is invalid and a compiler-time error shall be generated.
      > *Note*: This rule means that a declaration of some *simple_name* in a top-level statement can hide a global declaration if referenced using the same *simple_name*. *end note*
  - Otherwise, if `e` is zero and `I` is the name of a namespace in `N`, then:
    - If *D* contains an *extern_alias_directive*, *using_alias_directive*, or *global_using_alias_directive* that associates the name `I` with a namespace or type, then the *simple_name* is ambiguous and a compile-time error occurs.
    - Otherwise, the *simple_name* refers to the namespace named `I` in `N`.
  - Otherwise, if `N` contains an accessible type having name `I` and `e` type parameters, then:
    - If `e` is zero and *D* contains an *extern_alias_directive*, *using_alias_directive*, or *global_using_alias_directive* that associates the name `I` with a namespace or type, then the *simple_name* is ambiguous and a compile-time error occurs.
    - Otherwise, the *simple_name* refers to the type constructed with the given type arguments.
  - Otherwise, if `e` is zero and *D* contains an *extern_alias_directive*, *using_alias_directive*, or *global_using_alias_directive* that associates the name `I` with a namespace or type, then the *simple_name* refers to that namespace or type.
  - Otherwise, form a set of distinct candidates imported by the *using_namespace_directive*s, *using_static_directive*s, *global_using_namespace_directive*s, and *global_using_static_directive*s in *D*. Include accessible types having name `I` and `e` type parameters, accessible non-extension static methods having name `I` (and, if a type argument list is specified, `e` type parameters), and, if `e` is zero, accessible non-method static members having name `I`. For a static import, only members declared directly in the imported type are included.
    - If the set contains exactly one type and no other members, the *simple_name* refers to that type constructed with the given type arguments.
    - If the set contains only methods and is nonempty, the result is a method group with no associated instance expression. Any specified type argument list is used in calling a generic method ([§12.8.10.2](expressions.md#128102-method-invocations)); overload resolution considers the methods in the group.
    - If the set contains exactly one member, which is neither a type nor a method, the result is the same as a member access ([§12.8.7](expressions.md#1287-member-access)) of the form `T.I`, where `T` is the member’s declaring type.
    - Otherwise, if the set is nonempty, the *simple_name* is ambiguous and a compile-time error occurs.
  > *Note*: The namespace, type, and alias lookup steps parallel those for a *namespace_or_type_name* ([§7.7](basic-concepts.md#77-namespace-and-type-names)). Simple-name lookup additionally considers imported static members. Extension methods are considered separately for extension method invocation ([§12.8.10.3](expressions.md#128103-extension-method-invocations)). *end note*
- Otherwise, if `e` is zero and `I` is the identifier `_`, the *simple_name* is a *simple discard*, which is a form of declaration expression ([§12.20](expressions.md#1220-declaration-expressions)).
- Otherwise, the *simple_name* is undefined and a compile-time error occurs.

### 12.8.5 Parenthesized expressions

A *parenthesized_expression* consists of an *expression* enclosed in parentheses.

```ANTLR
parenthesized_expression
    : '(' expression ')'
    ;
```

A *parenthesized_expression* is evaluated by evaluating the *expression* within the parentheses. If the *expression* within the parentheses denotes a namespace or type, a compile-time error occurs. Otherwise, the result of the *parenthesized_expression* is the result of the evaluation of the contained *expression*.

### 12.8.6 Tuple literals

A *tuple_literal* represents a tuple, and consists of two or more comma-separated and optionally-named *expression*s enclosed in parentheses.

```ANTLR
tuple_literal
    : '(' tuple_element (',' tuple_element)+ ')'
    ;

tuple_element
    : (identifier ':')? expression
    ;
```

A *tuple_literal* is classified as a tuple ([§12.2.1](expressions.md#1221-general)).

A tuple literal has a type if and only if each of its element expressions `Eᵢ` has a type `Tᵢ`. The type is a tuple type of the same arity as the tuple literal, where each element is given by the following:

- If the tuple element in the corresponding position has an element name `Iᵢ`, then the tuple type element shall be `Tᵢ Iᵢ`.
- Otherwise, if `Eᵢ` is of the form `Iᵢ` or `E.Iᵢ` or `E?.Iᵢ`, where `Iᵢ` is an *identifier*,  then the tuple type element shall be `Tᵢ Iᵢ`, *unless* any of the following holds:
  - Another element of the tuple literal has the element name `Iᵢ`, or
  - Another tuple element without an element name has a tuple element expression of the form `Iᵢ` or `E.Iᵢ` or `E?.Iᵢ`, or
  - `Iᵢ` is of the form `ItemX`, where `X` is a sequence of decimal digits, without any leading zeros, that could represent the position of a tuple element, and `X` does not represent the position of the element.
- Otherwise, the tuple type element shall be `Tᵢ`.

A tuple value can be obtained from a tuple literal when:

- it is the subject of a conversion ([§10.2.13](conversions.md#10213-implicit-tuple-conversions)), the conversion replaces any type it may inherently have;
- it is the target of a deconstructing assignment ([§12.24.3](expressions.md#12243-deconstructing-assignment)); or
- it is reclassified as a value ([§12.2.2](expressions.md#1222-values-of-expressions))).

> *Example*:
>
>```csharp
> (short, long) x = (1, 2L); // literal has a type replaced by implicit conversion
> var y = (1, 2L);           // y has type (int, long)
>```
>
> These two examples demonstrate the purpose of the qualification on the first case above – it allows implicit constant conversions ([§10.2.11](conversions.md#10211-implicit-constant-expression-conversions)). The type of the tuple literal is `(int, long)`. There is no implicit conversion from `int` to `short`, but there is one from the constant `1` to short. The first example involves an implicit conversion replacing the tuple literal’s inherent type. In the second example, which does not involve an implicit conversion, the tuple literal is reclassified as a value based on its inherent type.
>
> <!-- Example: {template:"standalone-console-without-using", name:"TupleExpressions1", expectedErrors:["CS0815"], ignoredWarnings:["CS0219"]} -->
> ```csharp
> (long l, string) t1 = (l: 1, null); // literal has no type, use implicit conversion
> var t2 = (i: 2, "Two");             // (int i, string)
> var t3 = (i: 3, null);              // Error: no type
> ```
>
> In this example of three declaration statements, the initialising tuple literals themselves are all valid. In the case of `t1`, the implicit tuple conversion relies on the implicit conversions from `1` to `long` and from `null` to `string`. The second tuple literal has a type `(int i, string)`, and can therefore be reclassified as a value of that type. The declaration of `t3`, on the other hand, is an error: the tuple literal has no type because its second element has no type and reclassifying at as a value therefore fails.
>
> ```csharp
> if ((x, y).Equals((1, 2))) { ... };
> ```
>
> This example shows that tuples can sometimes lead to multiple layers of parentheses, especially when the tuple literal is the sole argument to a method invocation.
>
> *end example*

### 12.8.7 Member access

#### 12.8.7.1 General

A *member_access* consists of a *primary_expression*, a *predefined_type*, or a *qualified_alias_member*, followed by a “`.`” token, followed by an *identifier*, optionally followed by a *type_argument_list*.

```ANTLR
member_access
    : primary_expression '.' identifier type_argument_list?
    | predefined_type '.' identifier type_argument_list?
    | qualified_alias_member '.' identifier type_argument_list?
    ;

predefined_type
    : 'bool' | 'byte' | 'char' | 'decimal' | 'double' | 'float' | 'int'
    | 'long' | 'object' | 'sbyte' | 'short' | 'string' | 'uint' | 'ulong'
    | 'ushort'
    ;
```

The *qualified_alias_member* production is defined in [§14.9](namespaces.md#149-qualified-alias-member).

A *member_access* is either of the form `E.I` or of the form `E.I<A₁, ..., Aₑ>`, where `E` is a *primary_expression*, *predefined_type* or *qualified_alias_member,* `I` is a single identifier, and `<A₁, ..., Aₑ>` is an optional *type_argument_list*. When no *type_argument_list* is specified, consider `e` to be zero.

A *member_access* with a *primary_expression* of type `dynamic` is dynamically bound ([§12.3.3](expressions.md#1233-dynamic-binding)). In this case, the member access is classified as a property access of type `dynamic`. The rules below to determine the meaning of the *member_access* are then applied at run-time, using the run-time type instead of the compile-time type of the *primary_expression*. If this run-time classification leads to a method group, then the member access shall be the *primary_expression* of an *invocation_expression*.

The *member_access* is evaluated and classified as follows, subject to the file-local type filtering rules in [§7.7.1](basic-concepts.md#771-general) when `E` is a namespace:

- If `e` is zero and `E` is a namespace and `E` contains a nested namespace with name `I`, then the result is that namespace.
- Otherwise, if `E` is a namespace and `E` contains an accessible type having name `I` and `K` type parameters, then the result is that type constructed with the given type arguments.
- If `E` is classified as a type parameter and member lookup of `I` in `E` with `K` type arguments produces a match, then a static abstract or virtual interface property or event is classified as a property or event access with no associated instance expression. One or more methods are classified as a method group with no associated instance expression; only static abstract or virtual interface methods may be accessed through this form. Other matches are invalid in this form of access.
- If `E` is classified as a type, if `E` is not a type parameter, and if a member lookup ([§12.5](expressions.md#125-member-lookup)) of `I` in `E` with `K` type parameters produces a match, then `E.I` is evaluated and classified as follows:
  > *Note*: When the result of such a member lookup is a method group and `K` is zero, the method group can contain methods having type parameters. This allows such methods to be considered for type argument inferencing. *end note*
  - If `I` identifies a type, then the result is that type constructed with any given type arguments.
  - If `I` identifies one or more methods, then the result is a method group with no associated instance expression.
  - If `I` identifies a static property, then the result is a property access with no associated instance expression.
  - If `I` identifies a static field:
    - If the field is readonly and the reference occurs outside the static constructor of the class or struct in which the field is declared, then the result is a value, namely the value of the static field `I` in `E`.
    - Otherwise, the result is a variable, namely the static field `I` in `E`.
  - If `I` identifies a static event:
    - If the reference occurs within the class or struct in which the event is declared, and the event was declared without *event_accessor_declarations* ([§15.8.1](classes.md#1581-general)), then `E.I` is processed exactly as if `I` were a static field.
    - Otherwise, the result is an event access with no associated instance expression.
  - If `I` identifies a constant, then the result is a value, namely the value of that constant.
  - If `I` identifies an enumeration member, then the result is a value, namely the value of that enumeration member.
  - Otherwise, `E.I` is an invalid member reference, and a compile-time error occurs.
- If `E` is a property access, indexer access, variable, or value, the type of which is `T`, and a member lookup ([§12.5](expressions.md#125-member-lookup)) of `I` in `T` with `K` type arguments produces a match, then `E.I` is evaluated and classified as follows:
  - First, if `E` is a property or indexer access, then the value of the property or indexer access is obtained ([§12.2.2](expressions.md#1222-values-of-expressions)) and E is reclassified as a value.
  - If `I` identifies one or more methods, then the result is a method group with an associated instance expression of `E`.
  - If `I` identifies an instance property, then the result is a property access with an associated instance expression of `E` and an associated type that is the type of the property. If `T` is a class type, the associated type is picked from the first declaration or override of the property found when starting with `T`, and searching through its base classes. If `T` is an interface type, the associated type is picked from the declaration or override of the property found in the most specific ([§19.4.10](interfaces.md#19410-most-specific-implementation)) interface from among `T` and its direct or indirect base interfaces. It is a compile-time error if no unique such type exists.
  - If `T` is a *class_type* and `I` identifies an instance field of that *class_type*:
    - If the value of `E` is `null`, then a `System.NullReferenceException` is thrown.
    - Otherwise, if the field is readonly and the reference occurs outside an instance constructor of the class in which the field is declared, then the result is a value, namely the value of the field `I` in the object referenced by `E`.
    - Otherwise, the result is a variable, namely the field `I` in the object referenced by `E`.
  - If `T` is a *struct_type* and `I` identifies an instance field of that *struct_type*:
    - If `E` is a value, or if the field is readonly and the reference occurs outside an instance constructor of the struct in which the field is declared, then the result is a value, namely the value of the field `I` in the struct instance given by `E`.
    - Otherwise, the result is a variable, namely the field `I` in the struct instance given by `E`.
  - If `I` identifies an instance event:
    - If the reference occurs within the class or struct in which the event is declared, and the event was declared without *event_accessor_declarations* ([§15.8.1](classes.md#1581-general)), and the reference does not occur as the left-hand side of `a +=` or `-=` operator, then `E.I` is processed exactly as if `I` was an instance field.
    - Otherwise, the result is an event access with an associated instance expression of `E`.
- Otherwise, if `E` is a type other than a type parameter, or is a property access, indexer access, variable, or value, extension member lookup ([§15.14.3](classes.md#15143-extension-member-lookup)) is performed for `E.I`, including any type arguments. The result is a method group or a property access, as specified there. If lookup fails, `E.I` is an invalid member reference, and a binding-time error occurs.
- Otherwise, `E.I` is an invalid member reference, and a binding-time error occurs.

A static abstract or virtual interface member shall be accessed only through a type parameter constrained by an interface that declares or inherits that member. It cannot be accessed directly through an interface name or an instance expression. For such an access through a type parameter, the implementation invoked is the most specific implementation for the actual type argument ([§19.4.10](interfaces.md#19410-most-specific-implementation)), including an explicit implementation or a default implementation supplied by an interface. The same dispatch rule applies to abstract or virtual operators and conversions selected through a type parameter.

#### 12.8.7.2 Identical simple names and type names

In a member access of the form `E.I`, if `E` is a single identifier, and if the meaning of `E` as a *simple_name* ([§12.8.4](expressions.md#1284-simple-names)) is a constant, field, property, local variable, or parameter with the same type as the meaning of `E` as a *type_name* ([§7.7.1](basic-concepts.md#771-general)), then both possible meanings of `E` are permitted. The member lookup of `E.I` is never ambiguous, since `I` shall necessarily be a member of the type `E` in both cases. In other words, the rule simply permits access to the static members and nested types of `E` where a compile-time error would otherwise have occurred.

> *Example*:
>
> <!-- Example: {template:"standalone-lib-without-using", name:"IdenticalSimpleAndTypeNames", replaceEllipsis:true} -->
> ```csharp
> struct Color
> {
>     public static readonly Color White = new Color(...);
>     public static readonly Color Black = new Color(...);
>     public Color Complement() => new Color(...);
> }
>
> class A
> {
>     public «Color» Color;              // Field Color of type Color
>
>     void F()
>     {
>         Color = «Color».Black;         // Refers to Color.Black static member
>         Color = Color.Complement();  // Invokes Complement() on Color field
>     }
>
>     static void G()
>     {
>         «Color» c = «Color».White;       // Refers to Color.White static member
>     }
> }
> ```
>
> For expository purposes only, within the `A` class, those occurrences of the `Color` identifier that reference the `Color` type are delimited by `«...»`, and those that reference the `Color` field are not.
>
> *end example*

With respect to primary constructors ([§15.11.6](classes.md#15116-primary-constructors)), the rule above affects whether an identifier within an instance member should be treated as a type reference, or as a primary constructor parameter reference, which, in turn, captures the parameter into the  state of the enclosing type. Even though "the member lookup of `E.I` is never ambiguous," when lookup yields a member group, in some cases it is impossible to determine whether a member access refers to a static member or an instance member without fully resolving (binding) the member access. At the same time, capturing a primary constructor parameter changes properties of enclosing type in a way that affects semantic analysis. For example, the type might become unmanaged and fail certain constraints because of that. There are even scenarios for which binding can succeed either way, depending on whether the parameter is considered captured or not.

An ambiguity error shall result for a member access `E.I` when all the following conditions are met:

- Member lookup of `E.I` yields a member group containing instance and static members at the same time. Extension methods applicable to the receiver type are treated as instance methods for the purpose of this check.
- If `E` is treated as a simple name, rather than a type name, it would refer to a primary constructor parameter and would capture the parameter into the state of the enclosing type.

### 12.8.8 Null Conditional Member Access

A *null_conditional_member_access* is a conditional version of *member_access* ([§12.8.7](expressions.md#1287-member-access)) and it is a binding time error if the result type is `void`. For a null conditional expression where the result type may be `void` see ([§12.8.11](expressions.md#12811-null-conditional-invocation-expression)).

A *null_conditional_member_access* consists of a *primary_expression* followed by the two tokens “`?`” and “`.`”, followed by an *identifier* with an optional *type_argument_list*, followed by zero or more *dependent_access*es any of which can be preceded by a *null_forgiving_operator*.

```ANTLR
null_conditional_member_access
    : primary_expression '?' '.' identifier type_argument_list?
      (null_forgiving_operator? dependent_access)*
    ;

dependent_access
    : '.' identifier type_argument_list?    // member access
    | '[' argument_list ']'                 // element access
    | '(' argument_list? ')'                // invocation
    ;

null_conditional_projection_initializer
    : primary_expression '?' '.' identifier type_argument_list?
    ;
```

A  *null_conditional_member_access* expression `E` is of the form `P?.A`. The meaning of `E` is determined as follows:

- If the type of `P` is a nullable value type:

  Let `T` be the type of `P.Value.A`.

  - If `T` is a type parameter that is not known to be either a reference type or a non-nullable value type, a compile-time error occurs.
  - If `T` is a non-nullable value type, then the type of `E` is `T?`, and the meaning of `E` is the same as the meaning of:

    ```csharp
    ((object)P == null) ? (T?)null : P.Value.A
    ```

    Except that `P` is evaluated only once.
  - Otherwise the type of `E` is `T`, and the meaning of `E` is the same as the meaning of:

    ```csharp
    ((object)P == null) ? (T)null : P.Value.A
    ```

    Except that `P` is evaluated only once.

- Otherwise:

  Let `T` be the type of the expression `P.A`.

  - If `T` is a type parameter that is not known to be either a reference type or a non-nullable value type, a compile-time error occurs.
  - If `T` is a non-nullable value type, then the type of `E` is `T?`, and the meaning of `E` is the same as the meaning of:

    ```csharp
    ((object)P == null) ? (T?)null : P.A
    ```

    Except that `P` is evaluated only once.
  - Otherwise the type of `E` is `T`, and the meaning of `E` is the same as the meaning of:

    ```csharp
    ((object)P == null) ? (T)null : P.A
    ```

    Except that `P` is evaluated only once.

For pointer result types, see [§24.6.1](unsafe-code.md#2461-general).

> *Note*: In an expression of the form:
>
> ```csharp
> P?.A₀?.A₁
> ```
>
> then if `P` evaluates to `null` neither `A₀` or `A₁` are evaluated. The same is true if an expression is a sequence of *null_conditional_member_access* or *null_conditional_element_access* [§12.8.13](expressions.md#12813-null-conditional-element-access) operations.
>
> *end note*

A *null_conditional_projection_initializer* is a restriction of *null_conditional_member_access* and has the same semantics. It only occurs as a projection initializer in an anonymous object creation expression ([§12.8.18.3](expressions.md#128183-anonymous-object-creation-expressions)).

### 12.8.9 Null-forgiving expressions

#### 12.8.9.1 General

A null-forgiving expression’s value, type, classification ([§12.2](expressions.md#122-expression-classifications))
and safe-context ([§16.8.15](structs.md#16815-safe-context-constraint)) is the value, type, classification and safe-context of its *primary_expression*.

```ANTLR
null_forgiving_expression
    : primary_expression null_forgiving_operator
    ;

null_forgiving_operator
    : '!'
    ;
```

*Note*: The postfix null-forgiving and prefix logical negation operators ([§12.9.4](expressions.md#1294-logical-negation-operator)), while represented by the same lexical token (`!`), are distinct. Only the latter may be overloaded ([§15.10](classes.md#1510-operators)), the definition of the null-forgiving operator is fixed. *end note*

It is a compile-time error to apply the null-forgiving operator more than once to the same expression, intervening parentheses notwithstanding.

> *Example*: the following are all invalid:
>
> ```csharp
> var p = q!!;            // error: applying null_forgiving_operator more than once
> var s = ( ( m(t) ! ) )! // error: null_forgiving_operator applied twice to m(t)
> ```
>
> *end example*

**The remainder of this subclause and the following sibling subclauses are conditionally normative.**

A compiler which performs static null state analysis ([§8.9.5](types.md#895-nullabilities-and-null-states)) must conform to the following specification.

The null-forgiving operator is a compile time pseudo-operation that is used to inform a compiler’s static null state analysis. It has two uses: to override a compiler’s determination that an expression *maybe null*; and to override a compiler issuing a warning related to nullability.

Applying the null-forgiving operator to an expression for which a compiler’s static null state analysis
does not produce any warnings is not an error.

#### 12.8.9.2 Overriding a “maybe null” determination

Under some circumstances a compiler’s static null state analysis may determine that an expression
has the null state *maybe null* and issue a diagnostic warning when other information indicates that the
expression cannot be null. Applying the null-forgiving operator to such an expression informs the
compiler’s static null state analysis that the null state is in *not null*; which both prevents the diagnostic
warning and may inform any ongoing analysis.

> *Example*: Consider the following:
>
> <!-- Example: {template:"code-in-partial-class", name:"NullForgivingExpressions", additionalFiles:["PersonWithName.cs", "SupportNullForgivingExpressions.cs"]} -->
> <!-- FIX: create and add 2 files. -->
> ```csharp
> #nullable enable
> public static void M()
> {
>     Person? p = Find("John");                  // returns Person?
>     if (IsValid(p))
>     {
>        Console.WriteLine($"Found {p!.Name}");  // p cannot be null
>     }
> }
>
> public static bool IsValid(Person? person) =>
>     person != null && person.Name != null;
> ```
>
> If `IsValid` returns `true`, `p` can safely be dereferenced to access its `Name` property, and the “dereferencing of a possibly null value” warning can be suppressed using `!`.
>
> *end example*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Example:* The null-forgiving operator should be used with caution, consider:
>
> ```csharp
> #nullable enable
> int B(int? x)
> {
>     int y = (int)x!; // quash warning, throw at runtime if x is null
>     return y;
> }
> ```
>
> Here the null-forgiving operator is applied to a value type and quashes any warning on
> `x`. However if `x` is `null` at runtime an exception will be thrown as `null` cannot
> be cast to `int`.
>
> *end example*

#### 12.8.9.3 Overriding other null analysis warnings

In addition to overriding *maybe null* determinations as above there may be other circumstances
where it is desired to override a compiler’s static null state analysis determination that an
expression requires one or more warnings. Applying the
null-forgiving operator to such an expression requests that a compiler
does not issue any warnings for the expression. In response a compiler may choose not
to issue warnings and may also modify its further analysis.

> *Example*: Consider the following:
>
> ```csharp
> #nullable enable
> public static void Assign(out string? lv, string? rv) { lv = rv; }
>
> public string M(string? t)
> {
>     string s;
>     Assign(out s!, t ?? "«argument was null»");
>     return s;
> }
> ```
>
> The types of method `Assign`’s parameters, `lv` & `rv`, are `string?`, with `lv` being
> an output parameter, and it performs a simple assignment.
>
> Method `M` passes the variable `s`, of type `string`, as `Assign`’s output parameter, the
> compiler used issues a warning as `s` is not a nullable variable. Given that `Assign`’s
> second argument cannot be null the null-forgiving operator is used to quash the warning.
>
> *end example*

**End of conditionally normative text.**

### 12.8.10 Invocation expressions

#### 12.8.10.1 General

An *invocation_expression* is used to invoke a method.

```ANTLR
invocation_expression
    : primary_expression '(' argument_list? ')'
    ;
```

<!--
[ToDo] C#9’s function pointers are also excluded, as the following restriction is stated
in terms of what is included the text will probably be fine but this will need to be confirmed
-->
The *primary_expression* may be a *null_forgiving_expression* if and only if it has a *delegate_type*.

An *invocation_expression* is dynamically bound ([§12.3.3](expressions.md#1233-dynamic-binding)) if at least one of the following holds:

- The *primary_expression* has compile-time type `dynamic`.
- At least one argument of the optional *argument_list* has compile-time type `dynamic`.

In this case, the *invocation_expression* is classified as a value of type `dynamic`. The rules below to determine the meaning of the *invocation_expression* are then applied at run-time, using the run-time type instead of the compile-time type of those of the *primary_expression* and arguments that have the compile-time type `dynamic`. If the *primary_expression* does not have compile-time type `dynamic`, then the method invocation undergoes a limited compile-time check as described in [§12.6.5](expressions.md#1265-compile-time-checking-of-dynamic-member-invocation).

The *primary_expression* of an *invocation_expression* shall be a method group or a value of a *delegate_type*. If the *primary_expression* is a method group, the *invocation_expression* is a method invocation ([§12.8.10.2](expressions.md#128102-method-invocations)). If the *primary_expression* is a value of a *delegate_type*, the *invocation_expression* is a delegate invocation ([§12.8.10.4](expressions.md#128104-delegate-invocations)). If the *primary_expression* is neither a method group nor a value of a *delegate_type*, a binding-time error occurs.

The optional *argument_list* ([§12.6.2](expressions.md#1262-argument-lists)) provides values or variable references for the parameters of the method.

The result of evaluating an *invocation_expression* is classified as follows:

- If the *invocation_expression* invokes a return-no-value method ([§15.6.1](classes.md#1561-general)) or a return-no-value delegate, the result is nothing. An expression that is classified as nothing is permitted only in the context of a *statement_expression* ([§13.7](statements.md#137-expression-statements)) or as the body of a *lambda_expression* ([§12.22](expressions.md#1222-anonymous-function-expressions)). Otherwise, a binding-time error occurs.
- Otherwise, if the *invocation_expression* invokes a return-by-ref method ([§15.6.1](classes.md#1561-general)) or a return-by-ref delegate, the result is a variable with an associated type of the return type of the method or delegate. If the invocation is of an instance method, and the receiver is of a class type `T`, the associated type is picked from the first declaration or override of the method found when starting with `T` and searching through its base classes. If the invocation is of an instance method, and the receiver is of an interface type `T`, the associated type is picked from the declaration or override of the method found in the most specific ([§19.4.10](interfaces.md#19410-most-specific-implementation)) interface from among `T` and its direct or indirect base interfaces. It is a compile-time error if no unique such type exists.
- Otherwise, the *invocation_expression* invokes a return-by-value method ([§15.6.1](classes.md#1561-general)) or return-by-value delegate, and the result is a value, with an associated type of the return type of the method or delegate. If the invocation is of an instance method, and the receiver is of a class type `T`, the associated type is picked from the first declaration or override of the method found when starting with `T` and searching through its base classes. If the invocation is of an instance method, and the receiver is of an interface type `T`, the associated type is picked from the declaration or override of the method found in the most specific ([§19.4.10](interfaces.md#19410-most-specific-implementation)) interface from among `T` and its direct or indirect base interfaces. It is a compile-time error if no unique such type exists.

> *Note*: The following is only applicable in unsafe code. *end note*

The *method_declaration* [§15.6.1](classes.md#1561-general) for an unmanaged method shall have the attribute `System.Runtime.InteropServices.UnmanagedCallersOnlyAttribute`. The use of this attribute on a method results in the following constraints:

- It is an error to directly call that method from C#. Instead, one can obtain a function pointer ([§24.3.3](unsafe-code.md#2433-function-pointers)) to that method and then invoke the method via that pointer.
- It is an error for that method to have a parameter or return type that is not an `unmanaged_type` ([§8.8](types.md#88-unmanaged-types)).
- It is an error for that method to have type parameters, even if those type parameters are constrained to `unmanaged`.
- It is an error for that method to be in a generic type.
- It is an error to convert that method to a delegate type.

For a function pointer invocation, the *primary_expression* of the *invocation_expression* shall be a value of a *funcptr_type*. Furthermore, considering the method being pointed to to be a function member with the same parameter list as the *funcptr_type*, the *funcptr_type* shall be applicable ([§12.6.4.2](expressions.md#12642-applicable-function-member)) with respect to the *argument_list* of the *invocation_expression*.

The run-time processing of a function pointer invocation of the form `F(A)`, where `F` is a *primary_expression* of a *funcptr_type* and `A` is an optional *argument_list*, consists of the following steps:

- `F` is evaluated. If this evaluation causes an exception, no further steps are executed.
- The argument list `A` is evaluated. If this evaluation causes an exception, no further steps are executed.
- The value of `F` is checked to be valid. If that value is `null`, an implementation-defined exception is thrown, and no further steps are executed.
- Otherwise, `F` points to a method. Function member invocation ([§12.6.6](expressions.md#1266-function-member-invocation)) is performed on the method to which `F` points.

#### 12.8.10.2 Method invocations

For a method invocation, the *primary_expression* of the *invocation_expression* shall be a method group. The method group identifies the one method to invoke or the set of overloaded methods from which to choose a specific method to invoke. In the latter case, determination of the specific method to invoke is based on the context provided by the types of the arguments in the *argument_list*.

The binding-time processing of a method invocation of the form `M(A)`, where `M` is a method group (possibly including a *type_argument_list*), and `A` is an optional *argument_list*, consists of the following steps:

- The set of candidate methods for the method invocation is constructed. For each method `F` associated with the method group `M`:
  - If `F` is non-generic, `F` is a candidate when:
    - `M` has no type argument list, and
    - `F` is applicable with respect to `A` ([§12.6.4.2](expressions.md#12642-applicable-function-member)).
  - If `F` is generic and `M` has no type argument list, `F` is a candidate when:
    - Type inference ([§12.6.3](expressions.md#1263-type-inference)) succeeds, inferring a list of type arguments for the call, and
    - Once the inferred type arguments are substituted for the corresponding method type parameters, all constructed types in the parameter list of `F` satisfy their constraints ([§8.4.5](types.md#845-satisfying-constraints)), and the parameter list of `F` is applicable with respect to `A` ([§12.6.4.2](expressions.md#12642-applicable-function-member))
  - If `F` is generic and `M` includes a type argument list, `F` is a candidate when:
    - `F` has the same number of method type parameters as were supplied in the type argument list, and
    - Once the type arguments are substituted for the corresponding method type parameters, all constructed types in the parameter list of `F` satisfy their constraints ([§8.4.5](types.md#845-satisfying-constraints)), and the parameter list of `F` is applicable with respect to `A` ([§12.6.4.2](expressions.md#12642-applicable-function-member)).
- The set of candidate methods is reduced to contain only methods from the most derived types: For each method `C.F` in the set, where `C` is the type in which the method `F` is declared, all methods declared in a base type of `C` are removed from the set. Furthermore, if `C` is a class type other than `object`, all methods declared in an interface type are removed from the set.  
  > *Note*: This latter rule only has an effect when the method group was the result of a member lookup on a type parameter having an effective base class other than `object` and a non-empty effective interface set. *end note*
- If the resulting set of candidate methods is empty, then further processing along the following steps are abandoned, and instead an attempt is made to process the invocation as an extension method invocation ([§12.8.10.3](expressions.md#128103-extension-method-invocations)). If this fails, then no applicable methods exist, and a binding-time error occurs.
- The best method of the set of candidate methods is identified using the overload resolution rules of [§12.6.4](expressions.md#1264-overload-resolution). If a single best method cannot be identified, the method invocation is ambiguous, and a binding-time error occurs. When performing overload resolution, the parameters of a generic method are considered after substituting the type arguments (supplied or inferred) for the corresponding method type parameters.

Once a method has been selected and validated at binding-time by the above steps, the actual run-time invocation is processed according to the rules of function member invocation described in [§12.6.6](expressions.md#1266-function-member-invocation).

> *Note*: The intuitive effect of the resolution rules described above is as follows: To locate the particular method invoked by a method invocation, start with the type indicated by the method invocation and proceed up the inheritance chain until at least one applicable, accessible, non-override method declaration is found. Then perform type inference and overload resolution on the set of applicable, accessible, non-override methods declared in that type and invoke the method thus selected. If no method was found, try instead to process the invocation as an extension-method invocation. *end note*

#### 12.8.10.3 Extension method invocations

In a method invocation ([§12.8.10.2](expressions.md#128102-method-invocations)) of one of the forms

```csharp
«expr» . «identifier» ( )  
«expr» . «identifier» ( «args» )  
«expr» . «identifier» < «typeargs» > ( )  
«expr» . «identifier» < «typeargs» > ( «args» )
```

if the normal processing of the invocation finds no applicable methods, extension member lookup ([§15.14.3](classes.md#15143-extension-member-lookup)) is performed using «expr» as the receiver and «args» as the arguments. The receiver may be an expression for instance extension access or a type for static extension access. If the receiver or any argument has compile-time type `dynamic`, extension methods will not apply.

Original-style extension methods and methods declared in extension blocks participate in the same lookup and type inference. The selected method is invoked through its static implementation method ([§12.6.6](expressions.md#1266-function-member-invocation)). If an invocable extension property is selected, its value is obtained and invoked according to [§12.8.10.1](expressions.md#128101-general).

> *Note*: Unlike an instance method invocation, no exception is thrown when *expr* evaluates to a null reference. Instead, this `null` value is passed to the extension method as it would be via a regular static method invocation. It is up to the extension method implementation to decide how to respond to such a call. *end note*

The preceding rules mean that instance methods take precedence over extension methods, that extension methods available in inner namespace declarations take precedence over extension methods available in outer namespace declarations, and that extension methods declared directly in a namespace take precedence over extension methods imported into that same namespace with a using namespace directive.

> *Example*:
>
> <!-- Example: {template:"standalone-lib-without-using", name:"ExtensionMethodInvocations1"} -->
> ```csharp
> public static class E
> {
>     public static void F(this object obj, int i) { }
>     public static void F(this object obj, string s) { }
> }
>
> class A { }
>
> class B
> {
>     public void F(int i) { }
> }
>
> class C
> {
>     public void F(object obj) { }
> }
>
> class X
> {
>     static void Test(A a, B b, C c)
>     {
>         a.F(1);            // E.F(object, int)
>         a.F("hello");      // E.F(object, string)
>         b.F(1);            // B.F(int)
>         b.F("hello");      // E.F(object, string)
>         c.F(1);            // C.F(object)
>         c.F("hello");      // C.F(object)
>     }
> }
> ```
>
> In the example, `B`’s method takes precedence over the first extension method, and `C`’s method takes precedence over both extension methods.
>
> <!-- Example: {template:"standalone-console", name:"ExtensionMethodInvocations2", inferOutput:true} -->
> ```csharp
> public static class C
> {
>     public static void F(this int i) => Console.WriteLine($"C.F({i})");
>     public static void G(this int i) => Console.WriteLine($"C.G({i})");
>     public static void H(this int i) => Console.WriteLine($"C.H({i})");
> }
>
> namespace N1
> {
>     public static class D
>     {
>         public static void F(this int i) => Console.WriteLine($"D.F({i})");
>         public static void G(this int i) => Console.WriteLine($"D.G({i})");
>     }
> }
>
> namespace N2
> {
>     using N1;
>
>     public static class E
>     {
>         public static void F(this int i) => Console.WriteLine($"E.F({i})");
>     }
>
>     class Test
>     {
>         static void Main(string[] args)
>         {
>             1.F();
>             2.G();
>             3.H();
>         }
>     }
> }
> ```
>
> The output of this example is:
>
> ```console
> E.F(1)
> D.G(2)
> C.H(3)
> ```
>
> `D.G` takes precedence over `C.G`, and `E.F` takes precedence over both `D.F` and `C.F`.
>
> *end example*

#### 12.8.10.4 Delegate invocations

For a delegate invocation, the *primary_expression* of the *invocation_expression* shall be a value of a *delegate_type*. Furthermore, considering the *delegate_type* to be a function member with the same parameter list as the *delegate_type*, the *delegate_type* shall be applicable ([§12.6.4.2](expressions.md#12642-applicable-function-member)) with respect to the *argument_list* of the *invocation_expression*.

The run-time processing of a delegate invocation of the form `D(A)`, where `D` is a *primary_expression* of a *delegate_type* and `A` is an optional *argument_list*, consists of the following steps:

- `D` is evaluated. If this evaluation causes an exception, no further steps are executed.
- The argument list `A` is evaluated. If this evaluation causes an exception, no further steps are executed.
- The value of `D` is checked to be valid. If the value of `D` is `null`, a `System.NullReferenceException` is thrown and no further steps are executed.
- Otherwise, `D` is a reference to a delegate instance. Function member invocations ([§12.6.6](expressions.md#1266-function-member-invocation)) are performed on each of the callable entities in the invocation list of the delegate. For callable entities consisting of an instance and instance method, the instance for the invocation is the instance contained in the callable entity.

See [§21.6](delegates.md#216-delegate-invocation) for details of multiple invocation lists without parameters.

### 12.8.11 Null Conditional Invocation Expression

A *null_conditional_invocation_expression* is syntactically either a *null_conditional_member_access* ([§12.8.8](expressions.md#1288-null-conditional-member-access)) or *null_conditional_element_access* ([§12.8.13](expressions.md#12813-null-conditional-element-access)) where the final *dependent_access* is an invocation expression ([§12.8.10](expressions.md#12810-invocation-expressions)).

A *null_conditional_invocation_expression* occurs within the context of a *statement_expression* ([§13.7](statements.md#137-expression-statements)), *anonymous_function_body* ([§12.22.1](expressions.md#12221-general)), or *method_body* ([§15.6.1](classes.md#1561-general)).

Unlike the syntactically equivalent *null_conditional_member_access* or *null_conditional_element_access*, a *null_conditional_invocation_expression* may be classified as nothing.

```ANTLR
null_conditional_invocation_expression
    : null_conditional_member_access null_forgiving_operator? '(' argument_list? ')'
    | null_conditional_element_access null_forgiving_operator? '(' argument_list? ')'
    ;
```

<!--
[ToDo] C#9’s function pointers are also excluded, as the following restriction is stated
in terms of what is included the text will probably be fine but this will need to be confirmed
-->
The optional *null_forgiving_operator* may be included if and only if the *null_conditional_member_access* or
*null_conditional_element_access* has a *delegate_type*.

A  *null_conditional_invocation_expression* expression `E` is of the form `P?A`; where `A` is the remainder of the syntactically equivalent *null_conditional_member_access* or *null_conditional_element_access*, `A` will therefore start with `.` or `[`. Let `PA` signify the concatenation of `P` and `A`.

When `E` occurs as a *statement_expression* the meaning of `E` is the same as the meaning of the *statement*:

```csharp
if ((object)P != null) PA
```

except that `P` is evaluated only once.

When `E` occurs as a *anonymous_function_body* or *method_body* the meaning of `E` depends on its classification:

- If `E` is classified as nothing then its meaning is the same as the meaning of the *block*:

  ```csharp
  { if ((object)P != null) PA; }
  ```

  except that `P` is evaluated only once.
- Otherwise the meaning of `E` is the same as the meaning of the *block*:

  ```csharp
  { return E; }
  ```

  and in turn the meaning of this *block* depends on whether `E` is syntactically equivalent to a *null_conditional_member_access* ([§12.8.8](expressions.md#1288-null-conditional-member-access)) or *null_conditional_element_access* ([§12.8.13](expressions.md#12813-null-conditional-element-access)).

### 12.8.12 Element access

#### 12.8.12.1 General

An *element_access* consists of a *primary_expression*, followed by a “`[`” token, followed by an *argument_list*, followed by a “`]`” token. The *argument_list* consists of one or more *argument*s, separated by commas.

```ANTLR
element_access
    : primary_expression '[' argument_list ']'
    ;
```

When recognising a *primary_expression* if both the *element_access* and *pointer_element_access* ([§24.6.4](unsafe-code.md#2464-pointer-element-access)) alternatives are applicable then the latter shall be chosen if the embedded *primary_expression* is of pointer type ([§24.3](unsafe-code.md#243-pointer-types)).

The *primary_expression* of an *element_access* shall not be an *array_creation_expression* unless it includes an *array_initializer*, or a *stackalloc_expression* unless it includes a *stackalloc_initializer*.

> *Note*: This restriction exists to disallow potentially confusing code such as:
>
> <!-- Example: {template:"standalone-console-without-using", name:"PrimaryExpressions1", expectedErrors:["CS0178"]} -->
> ```csharp
>     var a = new int[3][1];
> ```
>
> which would otherwise be interpreted as:
>
> <!-- Example: {template:"standalone-console-without-using", name:"PrimaryExpressions2"} -->
> ```csharp
>     var a = (new int[3])[1];
> ```
>
> A similar restriction applies to *null_conditional_element_access* ([§12.8.13](expressions.md#12813-null-conditional-element-access)). *end note*

An *element_access* is dynamically bound ([§12.3.3](expressions.md#1233-dynamic-binding)) if at least one of the following holds:

- The *primary_expression* has compile-time type `dynamic`.
- At least one expression of the *argument_list* has compile-time type `dynamic`, and either the *primary_expression* does not have an inline array type ([§16.6](structs.md#166-inline-arrays)) or there is more than one *argument* in the *argument_list*.

In this case the compile-time type of the *element_access* depends on the compile-time type of its *primary_expression*: if it has an array type then the compile-time type is the element type of that array type; otherwise the compile-time type is `dynamic` and the *element_access* is classified as a value of type `dynamic`. The rules below to determine the meaning of the *element_access* are then applied at run-time, using the run-time type instead of the compile-time type of those of the *primary_expression* and *argument_list* expressions which have the compile-time type `dynamic`, except that a receiver of compile-time type `dynamic` does not select inline array element access. If the *primary_expression* does not have compile-time type `dynamic`, then the element access undergoes a limited compile-time check as described in [§12.6.5](expressions.md#1265-compile-time-checking-of-dynamic-member-invocation).

> *Example*:
>
> ```csharp
> var index = (dynamic)1; // index has compile-time type dynamic
> int[] a = {0, 1, 2};
> var a_elem = a[index];  // dynamically bound, a_elem has compile-time type int
> string s = "012";
> var s_elem = s[index];  // dynamcially bound, s_elem has compile-time type dynamic
> ```
>
> *end example*

The meaning of an *element_access* is determined by the following ordered rules:

- If the *primary_expression* is a value of an array type, the *element_access* is an array access ([§12.8.12.2](expressions.md#128122-array-access)).
- Otherwise, if the *primary_expression* is a value of `string` type, the *element_access* is a string access ([§12.8.12.4](expressions.md#128124-string-access)).
- Otherwise, if the *primary_expression* has compile-time inline array type ([§16.6](structs.md#166-inline-arrays)) and designates a variable or value, and the *argument_list* consists of a single argument, the *element_access* is an inline array element access ([§12.8.12.3](expressions.md#128123-inline-array-element-access)).
- Otherwise, the *primary_expression* shall be a variable or value of a class, struct, or interface type that has one or more indexer members, in which case the *element_access* is an indexer access ([§12.8.12.5](expressions.md#128125-indexer-access)).

An *initializer_target* of the form `'[' argument_list ']'` in an object initializer ([§12.8.18.2.2](expressions.md#1281822-object-initializers)) uses indexer binding, not inline array element access. A suitable declared indexer of an inline array type can therefore be used in an object initializer.

#### 12.8.12.2 Array access

For access to elements in an inline array ([§16.6](structs.md#166-inline-arrays)) see [§12.8.12.3](expressions.md#128123-inline-array-element-access).

For an array access the *argument_list* shall not contain named arguments or by-reference arguments ([§15.6.2.3](classes.md#15623-by-reference-parameters)).

The number of expressions in the *argument_list* shall be the same as the rank of the *array_type*, and each expression shall be:

- of type `int`, `uint`, `nint`, `nuint`, `long`, or `ulong`; or
- for single rank array access only, of type `Index` or `Range`; or
- implicitly convertible to one or more of the above types.

The run-time processing of an array access of the form `P[A]`, where `P` is a *primary_expression* of an *array_type* and `A` is an *argument_list* of index expressions, consists of the following steps:

- `P` is evaluated. If this evaluation causes an exception, no further steps are executed.
- For each index expression in the *argument_list* in order, from left to right:
  - The index expression is evaluated, let the type of the resultant value be *T*;
  - This value is then converted to the first of the types: `int`, `uint`, `long`, `ulong`, or for single rank array access only, `Index` or `Range`; for which an implicit conversion ([§10.2](conversions.md#102-implicit-conversions)) from *T* exists.
  - If evaluation of an index expression or the subsequent implicit conversion causes an exception, then no further index expressions are evaluated and no further steps are executed.
- The value of `P` is checked to be valid. If the value of `P` is `null`, a `System.NullReferenceException` is thrown and no further steps are executed.
- If the preceding steps have produced a single index value of type `Range` then:
  - Let *L* be the length of the array referenced by `P`.
  - `A` is checked to be valid with respect to *L* ([§18.3](ranges.md#183-the-range-type)). If it is not then a `System.ArgumentOutOfRangeException` is thrown and no further steps are executed.
  - The starting offset, *S*, and number of items, *N*, for `A` with respect to *L* are determined as described for `GetOffsetAndLength` ([§18.3](ranges.md#183-the-range-type)).
  - The result of the array access is an array containing a shallow copy of the *N* elements of `P` starting at index *S*. If *N* is zero the array has zero elements.

> > > *Note:* Both *S* and *N* may be zero ($24.3). Indexing an empty array is usually invalid, however indexing with an empty range starting at zero is valid and returns an empty array. The definition also allows *S* to be *L*, the past-end index ([§18.1](ranges.md#181-general)), in which case *N* will be zero and an empty array returned. *end note*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> > > *Note:* A range of elements of an array cannot be assigned to using an array access. This differs from indexer accesses ([§12.8.12.5](expressions.md#128125-indexer-access)) which may, but need not, support assignment to a range of indices specified by a `Range` value. *end note*

- Otherwise:
  - The result of evaluating the array access is a variable reference ([§9.5](variables.md#95-variable-references)) of the element type of the array.
  - The value of each expression in the *argument_list* is checked against the actual bounds of each dimension of the array instance referenced by `P`. If one or more values are out of range, a `System.IndexOutOfRangeException` is thrown and no further steps are executed.
  - The variable reference of the array element given by the index expressions is computed, and this becomes the result of the array access.

#### 12.8.12.3 Inline array element access

For access to an element in an inline array ([§16.6](structs.md#166-inline-arrays)), the *primary_expression* of the *element_access* shall designate an inline array. Furthermore, the *argument_list* shall contain a single unnamed value argument ([§12.6.2.1](expressions.md#12621-general)). That *argument* shall be of type `int`, or be implicitly convertible to type `int`, `System.Index`, or `System.Range`. The first applicable case in the order given below is used. Let `T` be the element type and `L` the declared length of the inline array.

The receiver is evaluated once, followed by the argument and its applicable conversion, each evaluated once. If any evaluation or conversion throws an exception, no further steps are executed. For a variable receiver, the access uses the designated storage; for a value receiver, it uses the resulting value.

It is a compile-time error if *argument* is a constant expression whose value results in an index outside the bounds of the inline array. An integer-based index outside the interval from zero through `L - 1` throws a `System.IndexOutOfRangeException` at run-time. Range validation and its exception are specified below.

**When *argument*’s type is `int`**

If *primary_expression* is a writable variable, the result of evaluating an inline array element access is a writable variable equivalent to invoking the indexer

```csharp
public ref T this[int index] { get; }
```

with *argument* as the index, on an instance of `System.Span<T>` that was created from the inline array designated by *primary_expression*. For the purpose of ref-safety analysis, the ref-safe-context ([§9.7.2.6](variables.md#9726-function-invocation)) and safe-context ([§16.8.15.6](structs.md#168156-method-and-property-invocation)) of the access are those of an invocation passing the receiver by reference to a method with the signature

```csharp
static ref T GetItem(ref «InlineArrayType» array)
```

The resulting variable is considered movable if and only if *primary_expression* is movable.

If *primary_expression* is a readonly variable, the result of evaluating an inline array element access is a readonly variable equivalent to invoking the indexer

```csharp
public ref readonly T this[int index] { get; }
```

with *argument* as the index, on an instance of `System.ReadOnlySpan<T>` that was created from the inline array designated by *primary_expression*. For the purpose of ref-safety analysis, the ref-safe-context and safe-context of the access are those of an invocation passing the receiver as an input argument to a method with the signature

```csharp
static ref readonly T GetItem(in «InlineArrayType» array)
```

The resulting variable is considered movable if and only if *primary_expression* is movable.

If *primary_expression* is a value, the result of evaluating an inline array element access is a value equivalent to invoking the indexer

```csharp
public ref readonly T this[int index] { get; }
```

with *argument* as the index, on an instance of `System.ReadOnlySpan<T>` that was created from the inline array designated by *primary_expression*. For the purpose of ref-safety analysis, the safe-context of the access is that of an invocation passing the receiver by value to a method with the signature

```csharp
static T GetItem(«InlineArrayType» array)
```

> *Example*:
> <!-- Example: {template:"standalone-lib-without-using", name:"InlineArays1", expectedErrors:["CS8329","CS8156","CS1510"]} -->
>
> ```csharp
> [System.Runtime.CompilerServices.InlineArray(10)]
> public struct Buffer10<T>
> {
>     private T _element0;
> }
> public class Program
> {
>     void M1(Buffer10<int> x)
>     {
>         ref int a = ref x[0];               // OK
>     }
>     void M2(in Buffer10<int> x)
>     {
>         ref readonly int a = ref x[0];      // OK
>         ref int b = ref x[0];               // Error; x is readonly
>     }
>     Buffer10<int> GetBuffer() => default;
>     void M3()
>     {
>         int a = GetBuffer()[0];                 // OK
>         ref readonly int b = ref GetBuffer()[0];// Error, rhs is a value
>         ref int c = ref GetBuffer()[0];         // Error; rhs is a value
>     }
> }
> ```
>
> *end example*

**When *argument*’s type is implicitly convertible to `int`**

The value of *argument* is converted to `int` and the element access is interpreted as described when *argument*’s type is `int`

**When *argument*’s type is implicitly convertible to `System.Index`**

*argument* is converted to `System.Index`. Its offset relative to the start of the inline array is obtained using `GetOffset(L)` ([§18.2](ranges.md#182-the-index-type)). Then, the element access is interpreted as described when *argument*’s type is `int`, using that offset.

Using an index of `System.Index` to access an element in a non-inline array is described in [§12.8.12.2](expressions.md#128122-array-access). However, note carefully that that process is *not* used when an inline array is indexed using a `System.Index`. Specifically, an inline array element access ignores any declared indexers in the inline array type. See [§16.6](structs.md#166-inline-arrays) for more information.

**When *argument*’s type is implicitly convertible to `System.Range`**

*argument* is converted to `System.Range`. The start offset `S` and end offset `E` are computed from its `Start` and `End` indices using `GetOffset(L)`. If `S` or `E` is outside the interval from zero through `L`, or `E` is less than `S`, a `System.ArgumentOutOfRangeException` is thrown and no further steps are executed. The slice starts at `S` and has length `E - S` ([§18.3](ranges.md#183-the-range-type)).

If *primary_expression* is a writable variable, the result of evaluating an inline array element access is a value of type `System.Span<T>` equivalent to invoking the method

```csharp
public System.Span<T> Slice(int start, int length)
```

passing `S` and `E - S`, respectively, on an instance of `System.Span<T>` that was created from the inline array designated by *primary_expression*. For the purpose of ref-safety analysis, the safe-context of the access is that of an invocation passing the receiver by reference to a method with the signature

```csharp
static System.Span<T> GetSlice(ref «InlineArrayType» array)
```

If *primary_expression* is a readonly variable, the result of evaluating an inline array element access is a value of type `System.ReadOnlySpan<T>` equivalent to invoking the method

```csharp
public System.ReadOnlySpan<T> Slice(int start, int length)
```

passing `S` and `E - S`, respectively, on an instance of `System.ReadOnlySpan<T>` that was created from the inline array designated by *primary_expression*. For the purpose of ref-safety analysis, the safe-context of the access is that of an invocation passing the receiver as an input argument to a method with the signature

```csharp
static System.ReadOnlySpan<T> GetSlice(in «InlineArrayType» array)
```

Using an index of `System.Range` to access an element in a non-inline array is described in [§12.8.12.2](expressions.md#128122-array-access). However, note carefully that that process is *not* used when an inline array is indexed using a `System.Range`. Specifically, an inline array element access ignores any declared Slice methods in the inline array type. See [§16.6](structs.md#166-inline-arrays) for more information.

If *primary_expression* is a value, an error is reported.

In the modeled invocations for element references and slice values, a by-reference receiver argument contributes the contexts of the actual inline array storage, as for the corresponding implicit inline array conversion ([§10.2.23](conversions.md#10223-implicit-inline-array-conversions)). The signatures specify ref-safety semantics; they do not require methods with these names to be declared or invoked.

> *Example*:
>
> <!-- Example: {template:"standalone-lib-without-using", name:"InlineArays2", expectedErrors:["CS0029","CS8156"]} -->
>
> ```csharp
> [System.Runtime.CompilerServices.InlineArray(10)]
> public struct Buffer10<T>
> {
>     private T _element0;
> }
> public class Program
> {
>     void M1(Buffer10<int> x)
>     {
>         System.Span<int> a = x[..]; // OK
>     }
>     void M2(in Buffer10<int> x)
>     {
>         System.ReadOnlySpan<int> a = x[..]; // OK
>         System.Span<int> b = x[..]; // Error; no implicit conversion
>     }
>     Buffer10<int> GetBuffer() => default;
>     void M3()
>     {
>         _ = GetBuffer()[..]; // Error; rhs is a value
>     }
> }
> ```
>
> *end example*

#### 12.8.12.4 String access

For a string access the *argument_list* of the *element_access* shall contain a single unnamed value argument ([§15.6.2.2](classes.md#15622-value-parameters)) which shall be:

- of type `int`, `Index` or `Range`; or
- implicitly convertible to one or more of the above types.

The run-time processing of a string access of the form `P[A]`, where `P` is a *primary_expression* of `string` type and `A` is a single expression, consists of the following steps:

- `P` is evaluated. If this evaluation causes an exception, no further steps are executed.
- The index expression is evaluated, let the type of the resultant value be *T*;
- This value is then converted to the first of the types: `int`, `Index` or `Range`; for which an implicit conversion ([§10.2](conversions.md#102-implicit-conversions)) from *T* exists.
- If evaluation of an index expression or the subsequent implicit conversion causes an exception, then no further index expressions are evaluated and no further steps are executed.
- The value of `P` is checked to be valid. If the value of `P` is `null`, a `System.NullReferenceException` is thrown and no further steps are executed.
- If the preceding steps have produced an index value of type `Range` then:
  - The result of evaluating the string access is a value of `string` type.
  - Let *L* be the length of the string referenced by `P`.
  - `A` is checked to be valid with respect to *L* ([§18.3](ranges.md#183-the-range-type)), if it is not then a `System.ArgumentOutOfRangeException` is thrown and no further steps are executed.
  - The starting offset, *S*, and number of items, *N*, for `A` with respect to *L* are determined as described for `GetOffsetAndLength` ([§18.3](ranges.md#183-the-range-type)).
  - The result of the string access is a string formed by copying the *N* characters of `P` starting from *S*, if *N* is zero the string is empty.

> > > *Note:* Both *S* and *N* may be zero ([§18.3](ranges.md#183-the-range-type)). Indexing an empty string is usually invalid, however indexing with an empty range starting at zero is valid and returns an empty string. The defintion also allows *S* to be *L*, the past-end index ([§18.1](ranges.md#181-general)), in which case *N* will be zero and an empty string returned. *end note*

- Otherwise:
  - The result of evaluating the string access is a value of `char` type.
  - The value of the converted index expression is checked against the actual bounds of the string instance referenced by `P`. If the value is out of range, a `System.IndexOutOfRangeException` is thrown and no further steps are executed.
  - The value of character at the offset of the converted index expression with the string `P` becomes the result of the string access.

#### 12.8.12.5 Indexer access

For an indexer access, the *primary_expression* of the *element_access* shall be a variable or value of a class, struct, or interface type, and this type shall implement one or more indexers that are applicable with respect to the *argument_list* of the *element_access*. The *argument_list* shall not contain `out` or `ref` arguments.

The binding-time processing of an indexer access of the form `P[A]`, where `P` is a *primary_expression* of a class, struct, or interface type `T`, and `A` is an *argument_list*, consists of the following steps:

- The set of indexers provided by `T` is constructed. The set consists of all indexers declared in `T` or a base type of `T` that are not override declarations and are accessible in the current context ([§7.4](basic-concepts.md#74-member-access)).
- The set is reduced to those indexers that are applicable and not hidden by other indexers. The following rules are applied to each indexer `S.I` in the set, where `S` is the type in which the indexer `I` is declared:
  - If `I` is not applicable with respect to `A` ([§12.6.4.2](expressions.md#12642-applicable-function-member)), then `I` is removed from the set.
  - If `I` is applicable with respect to `A` ([§12.6.4.2](expressions.md#12642-applicable-function-member)), then all indexers declared in a base type of `S` are removed from the set.
  - If `I` is applicable with respect to `A` ([§12.6.4.2](expressions.md#12642-applicable-function-member)) and `S` is a class type other than `object`, all indexers declared in an interface are removed from the set.
- If the resulting set of candidate indexers is empty, then no applicable indexers exist, and a binding-time error occurs.
- The best indexer of the set of candidate indexers is identified using the overload resolution rules of [§12.6.4](expressions.md#1264-overload-resolution). If a single best indexer cannot be identified, the indexer access is ambiguous, and a binding-time error occurs.
- The accessors of the best indexer are checked:
  - If the indexer access is the target of an assignment then the indexer shall have a set or ref get accessor, otherwise, a binding-time error occurs;
  - Otherwise the indexer shall have a get or ref get accessor, otherwise a binding-time error occurs.

The result of the indexer access is classified as follows:

- If the indexer has a ref get accessor, the result is a variable with an associated type of the indexer type.
- Otherwise, the result is a value with an associated type of the indexer type.

If `T` is a class type, the associated type is picked from the first declaration or override of the indexer found when starting with `T`, and searching through its base classes. If `T` is an interface type, the associated type is picked from the declaration or override of the indexer found in the most specific ([§19.4.10](interfaces.md#19410-most-specific-implementation)) interface from among `T` and its direct or indirect base interfaces. It is a compile-time error if no unique such type exists.

The runtime processing of the indexer access consists of the following steps:

- The target *primary_expression* `P` is evaluated.
- The index expressions of the *argument_list* `A` are evaluated in order, from left to right.
- Using the best indexer determined at binding-time:
  - If the indexer access is the target of an assignment, the set accessor or ref get accessor is invoked to assign a new value ([§12.24.2](expressions.md#12242-simple-assignment)).
  - In all other cases, the get accessor or ref get accessor is invoked to obtain the current value ([§12.2.2](expressions.md#1222-values-of-expressions)).

### 12.8.13 Null Conditional Element Access

A *null_conditional_element_access* consists of a *primary_expression* followed by the two tokens “`?`” and “`[`”, followed by an *argument_list*, followed by a “`]`” token, followed by zero or more *dependent_access*es any of which can be preceded by a *null_forgiving_operator*.

```ANTLR
null_conditional_element_access
    : primary_expression '?' '[' argument_list ']'
      (null_forgiving_operator? dependent_access)*
    ;
```

The *argument_list* of an *null_conditional_element_access* shall not contain `out` or `ref` arguments.

The *primary_expression* of an *null_conditional_element_access* shall not be an *array_creation_expression* unless it includes an *array_initializer*, or a *stackalloc_expression* unless it includes a *stackalloc_initializer*.

> *Note*: This restriction exists to disallow potentially confusing code. A similar restriction applies to *element_access* ([§12.8.12](expressions.md#12812-element-access)) where an example of what is excluded may be found. *end note*

A *null_conditional_element_access* is a conditional version of *element_access* ([§12.8.12](expressions.md#12812-element-access)) and it is a binding time error if the result type is `void`. For a null conditional expression where the result type may be `void` see ([§12.8.11](expressions.md#12811-null-conditional-invocation-expression)).

A *null_conditional_element_access* expression `E` is of the form `P?[A]B`; where `B` are the *dependent_access*es, if any. The meaning of `E` is determined as follows:

- If the type of `P` is a nullable value type:

  Let `T` be the type of the expression `P.Value[A]B`.

  - If `T` is a type parameter that is not known to be either a reference type or a non-nullable value type, a compile-time error occurs.
  - If `T` is a non-nullable value type, then the type of `E` is `T?`, and the meaning of `E` is the same as the meaning of:

    ```csharp
    ((object)P == null) ? (T?)null : P.Value[A]B
    ```

    Except that `P` is evaluated only once.
  - Otherwise the type of `E` is `T`, and the meaning of `E` is the same as the meaning of:

    ```csharp
    ((object)P == null) ? null : P.Value[A]B
    ```

    Except that `P` is evaluated only once.

- Otherwise:

  Let `T` be the type of the expression `P[A]B`.

  - If `T` is a type parameter that is not known to be either a reference type or a non-nullable value type, a compile-time error occurs.
  - If `T` is a non-nullable value type, then the type of `E` is `T?`, and the meaning of `E` is the same as the meaning of:

    ```csharp
    ((object)P == null) ? (T?)null : P[A]B
    ```

    Except that `P` is evaluated only once.
  - Otherwise the type of `E` is `T`, and the meaning of `E` is the same as the meaning of:

    ```csharp
    ((object)P == null) ? null : P[A]B
    ```

    Except that `P` is evaluated only once.

For pointer result types, see [§24.6.1](unsafe-code.md#2461-general).

> *Note*: In an expression of the form:
>
> ```csharp
> P?[A₀]?[A₁]
> ```
>
> if `P` evaluates to `null` neither `A₀` or `A₁` are evaluated. The same is true if an expression is a sequence of *null_conditional_element_access* or *null_conditional_member_access* [§12.8.8](expressions.md#1288-null-conditional-member-access) operations.
>
> *end note*

### 12.8.14 This access

A *this_access* consists of the keyword `this`.

```ANTLR
this_access
    : 'this'
    ;
```

A *this_access* is permitted only in the *block* of an instance constructor, an instance method, an instance accessor ([§12.2.1](expressions.md#1221-general)), or a finalizer. It has one of the following meanings:

- When `this` is used in a *primary_expression* within an instance constructor of a class, it is classified as a value. The type of the value is the instance type ([§15.3.2](classes.md#1532-the-instance-type)) of the class within which the usage occurs, and the value is a reference to the object being constructed.
- When `this` is used in a *primary_expression* within an instance method or instance accessor of a class, it is classified as a value. The type of the value is the instance type ([§15.3.2](classes.md#1532-the-instance-type)) of the class within which the usage occurs, and the value is a reference to the object for which the method or accessor was invoked.
- When `this` is used in a *primary_expression* within an instance constructor of a struct, it is classified as a variable. The type of the variable is the instance type ([§15.3.2](classes.md#1532-the-instance-type)) of the struct within which the usage occurs, and the variable represents the struct being constructed.
  - If the constructor declaration has no constructor initializer, the `this` variable behaves similarly to an output parameter of the struct type, except that it is not an error when the definite assignment requirements ([§9.4.1](variables.md#941-general)) are not met. Instead, the following occurs:
    - When the `this` variable itself does not meet the requirements, then all unassigned instance variables within `this` at all points where requirements are violated are implicitly initialized to the default value ([§9.3](variables.md#93-default-values)) in an *initialization* phase before any other code in the constructor runs.
    - When an instance variable *v* within `this` does not meet the requirements, or any instance variable at any level of nesting within *v* does not meet the requirements, then *v* is implicitly initialized to the default value in an *initialization* phase before any other code in the constructor runs.
  - Otherwise, the `this` variable behaves exactly the same as a `ref` parameter of the struct type. In particular, this means that the variable is considered initially assigned.
- When `this` is used in a *primary_expression* within an instance method or instance accessor of a struct, it is classified as a variable. The type of the variable is the instance type ([§15.3.2](classes.md#1532-the-instance-type)) of the struct within which the usage occurs.
  - If the method or accessor is not an iterator ([§15.16](classes.md#1516-synchronous-and-asynchronous-iterators)) or async function ([§15.15](classes.md#1515-async-functions)), the `this` variable represents the struct for which the method or accessor was invoked.
    - If the struct is a `readonly struct`, the `this` variable behaves exactly the same as an input parameter of the struct type
    - Otherwise the `this` variable behaves exactly the same as a `ref` parameter of the struct type
  - If the method or accessor is an iterator or async function, the `this` variable represents a *copy* of the struct for which the method or accessor was invoked, and behaves exactly the same as a *value* parameter of the struct type.

Use of `this` in a *primary_expression* in a context other than the ones listed above is a compile-time error. In particular, it is not possible to refer to `this` in a static method, a static property accessor, or in a *variable_initializer* of a field declaration.

### 12.8.15 Backing field access

A *field_expression* accesses the backing field of a property ([§15.7.5](classes.md#1575-field-backed-property)).

```ANTLR
field_expression
    : 'field'
    ;
```

The contextual keyword `field` is recognized as a *field_expression* when used as a *primary_expression* in a property accessor body, an attribute applied to such an accessor, or the expression body of a property. This includes occurrences within nested anonymous functions, local functions, and query expressions. The property shall be non-ref-valued.

A *field_expression* has the type of the property and is classified in the same way as a field access ([§12.8.7](expressions.md#1287-member-access)) to its backing field. For a static property, it accesses the static backing field. For an instance property, it accesses the backing field of `this`; the usual restrictions on accessing and capturing `this` apply.

Within these contexts, an identifier named `field` declared as a local variable, local constant, local function, parameter, type parameter, or query range variable shall use the `@` prefix or a Unicode character escape. Identifiers spelled `@field` or using a Unicode character escape, and identifiers in member accesses such as `this.field`, are resolved by the ordinary name lookup rules, not as *field_expression*s.

### 12.8.16 Base access

A *base_access* consists of the keyword `base` followed by either a “`.`” token and an identifier and optional *type_argument_list* or an *argument_list* enclosed in square brackets:

```ANTLR
base_access
    : 'base' '.' identifier type_argument_list?
    | 'base' '[' argument_list ']'
    ;
```

A *base_access* is used to access base class members that are hidden by similarly named members in the current class or struct. A *base_access* is permitted only in the body of an instance constructor, an instance method, an instance accessor ([§12.2.1](expressions.md#1221-general)), or a finalizer. When `base.I` occurs in a class or struct, `I` shall denote a member of the base class of that class or struct. Likewise, when `base[E]` occurs in a class, an applicable indexer shall exist in the base class.

At binding-time, *base_access* expressions of the form `base.I` and `base[E]` are evaluated exactly as if they were written `((B)this).I` and `((B)this)[E]`, where `B` is the base class of the class or struct in which the construct occurs. Thus, `base.I` and `base[E]` correspond to `this.I` and `this[E]`, except `this` is viewed as an instance of the base class.

When a *base_access* references a virtual function member (a method, property, or indexer), the determination of which function member to invoke at run-time ([§12.6.6](expressions.md#1266-function-member-invocation)) is changed. The function member that is invoked is determined by finding the most derived implementation ([§15.6.4](classes.md#1564-virtual-methods)) of the function member with respect to `B` (instead of with respect to the run-time type of `this`, as would be usual in a non-base access). Thus, within an override of a virtual function member, a *base_access* can be used to invoke the inherited implementation of the function member. If the function member referenced by a *base_access* is abstract, a binding-time error occurs.

> *Note*: Unlike `this`, `base` is not an expression in itself. It is a keyword only used in the context of a *base_access* or a *constructor_initializer* ([§15.11.2](classes.md#15112-constructor-initializers)). *end note*

### 12.8.17 Postfix increment and decrement operators

```ANTLR
post_increment_expression
    : primary_expression '++'
    ;

post_decrement_expression
    : primary_expression '--'
    ;
```

Instance extension operators are selected by extension operator lookup ([§15.14.6](classes.md#15146-extension-operators)) and use the binding and evaluation rules for the corresponding ordinary instance operator, invoking the implementation method instead.

The operand of a postfix increment or decrement operation shall be an expression classified as a variable, a property access, or an indexer access.

If the *primary_expression* has the compile-time type `dynamic` then the operator is dynamically bound ([§12.3.3](expressions.md#1233-dynamic-binding)), the *post_increment_expression* or *post_decrement_expression* has the compile-time type `dynamic` and the following rules are applied at run-time using the run-time type of the *primary_expression*.

For a statically bound operation `x «op»`, instance increment operator overload resolution ([§12.4.4.2](expressions.md#12442-instance-increment-operator-overload-resolution)) is attempted when `x` is classified as a variable and the result is discarded. If an instance operator is selected, the operation is evaluated as specified in [§12.4.5](expressions.md#1245-evaluation-of-instance-increment-and-compound-assignment-operators).

The remaining rules of this subclause apply when instance resolution was not attempted or yielded no result without a binding-time error. In this case the result is a value of the same type as the operand.

If the operand of a postfix increment or decrement operation is a property or indexer access, the property or indexer shall have both a get and a set or init accessor. If this is not the case, a binding-time error occurs.

Unary operator overload resolution ([§12.4.4](expressions.md#1244-unary-operator-overload-resolution)) is applied to select a specific operator implementation. Predefined `++` and `--` operators exist for the following types: `sbyte`, `byte`, `short`, `ushort`, `int`, `uint`, `nint`, `nuint`, `long`, `ulong`, `char`, `float`, `double`, `decimal`, and any enum type. The predefined `++` operators return the value produced by adding `1` to the operand, and the predefined `--` operators return the value produced by subtracting `1` from the operand. In a checked context, if the result of this addition or subtraction is outside the range of the result type and the result type is an integral type or enum type, a `System.OverflowException` is thrown.

There shall be an implicit conversion from the return type of the selected unary operator to the type of the *primary_expression*, otherwise a compile-time error occurs.

The run-time processing of a postfix increment or decrement operation of the form `x++` or `x--` consists of the following steps:

- If `x` is classified as a variable:
  - `x` is evaluated to produce the variable.
  - The value of `x` is saved.
  - The saved value of `x` is converted to the operand type of the selected operator and the operator is invoked with this value as its argument.
  - The value returned by the operator is converted to the type of `x` and stored in the location given by the earlier evaluation of `x`.
  - The saved value of `x` becomes the result of the operation.
- If `x` is classified as a property or indexer access:
  - The instance expression (if `x` is not `static`) and the argument list (if `x` is an indexer access) associated with `x` are evaluated, and the results are used in the subsequent get and set or init accessor invocations. This includes saving and reusing a constructed non-array parameter collection as specified in [§12.6.2.3](expressions.md#12623-run-time-evaluation-of-argument-lists).
  - The get accessor of `x` is invoked and the returned value is saved.
  - The saved value of `x` is converted to the operand type of the selected operator and the operator is invoked with this value as its argument.
  - The value returned by the operator is converted to the type of `x` and the set or init accessor of `x` is invoked with this value as its value argument.
  - The saved value of `x` becomes the result of the operation.

The `++` and `--` operators also support prefix notation ([§12.9.7](expressions.md#1297-prefix-increment-and-decrement-operators)). When both operations use static or predefined operators, the result of `x++` or `x--` is the value of `x` *before* the operation, whereas the result of `++x` or `--x` is the value of `x` *after* the operation. In either case, `x` itself has the same value after the operation.

An operator `++` or operator `--` implementation can be invoked using either postfix or prefix notation. It is not possible to have separate operator implementations for the two notations.

> *Note*: If a type `U` provides only an instance `operator++`, a statement `x++;` can use that operator, but `var y = x++;` requires a static or predefined operator and is an error. *end note*

### 12.8.18 The new operator

#### 12.8.18.1 General

The `new` operator is used to create new instances of types.

There are three forms of new expressions:

- Object creation expressions are used to create new instances of class types and value types.
- Array creation expressions are used to create new instances of array types.
- Delegate creation expressions are used to obtain instances of delegate types.

The `new` operator implies creation of an instance of a type, but does not necessarily imply allocation of memory. In particular, instances of value types require no additional memory beyond the variables in which they reside, and no allocations occur when `new` is used to create instances of value types.

> *Note*: Delegate creation expressions do not always create new instances. When the expression is processed in the same way as a method group conversion ([§10.8](conversions.md#108-method-group-conversions)) or an anonymous function conversion ([§10.7](conversions.md#107-anonymous-function-conversions)) this may result in an existing delegate instance being reused. *end note*

#### 12.8.18.2 Object creation expressions

##### 12.8.18.2.1 General

An *object_creation_expression* is used to create a new instance of a *class_type* or a *value_type*.

```ANTLR
object_creation_expression
    : 'new' type '(' argument_list? ')' object_or_collection_initializer?
    | 'new' type object_or_collection_initializer
    | target_typed_new
    ;

target_typed_new
    : 'new' '(' argument_list? ')' object_or_collection_initializer?
    ;

object_or_collection_initializer
    : object_initializer
    | collection_initializer
    ;
```

The *type* of an *object_creation_expression* shall be a *class_type*, a *value_type*, or a *type_parameter*. The *type* cannot be a *tuple_type* or an abstract or static *class_type*.

If `type` can be inferred from usage, it can be omitted, as allowed by *target_typed_new*. It is a compile-time error to omit `type` if the type cannot be inferred. A *target_typed_new* expression has no type. However, there is an implicit object-creation conversion ([§10.2.19](conversions.md#10219-implicit-object-creation-conversions)) from a *target_typed_new* expression to every type. It is a compile-time error if a *target_typed_new* is used as an operand of a unary or binary operator, or if it is used where it is not subject to an object-creation conversion.

If `type` is present, let `T` be that type; otherwise, let `T` be the implied type.

The optional *argument_list* ([§12.6.2](expressions.md#1262-argument-lists)) is permitted only if the *type* is a *class_type* or a *struct_type*.

An object creation expression can omit the constructor argument list and enclosing parentheses provided it includes an object initializer or collection initializer. Omitting the constructor argument list and enclosing parentheses is equivalent to specifying an empty argument list.

Processing of an object creation expression that includes an object initializer or collection initializer consists of first processing the instance constructor and then processing the member or element initializations specified by the object initializer ([§12.8.18.2.2](expressions.md#1281822-object-initializers)) or collection initializer ([§12.8.18.2.3](expressions.md#1281823-collection-initializers)).

If any of the arguments in the optional *argument_list* has the compile-time type `dynamic` then the *object_creation_expression* is dynamically bound ([§12.3.3](expressions.md#1233-dynamic-binding)) and the following rules are applied at run-time using the run-time type of those arguments of the *argument_list* that have the compile-time type `dynamic`. However, the object creation undergoes a limited compile-time check as described in [§12.6.5](expressions.md#1265-compile-time-checking-of-dynamic-member-invocation).

The binding-time processing of an *object_creation_expression* of the form `new T(A)`, where the specified or implied type `T` is a *class_type*, or a *value_type*, and `A` is an optional *argument_list*, consists of the following steps:

- If `T` is a *value_type* and `A` is not present:
  - If `T` is a *struct_type* that has an explicitly declared parameterless instance constructor, that constructor is a candidate and is selected via overload resolution as described below.
  - Otherwise, the *object_creation_expression* is a default constructor invocation. The result of the *object_creation_expression* is a value of type `T`, namely the default value for `T` as defined in [§8.3.3](types.md#833-default-constructors).
- Otherwise, if `T` is a *type_parameter* and `A` is not present:
  - If no value type constraint or constructor constraint ([§15.2.5](classes.md#1525-type-parameter-constraints)) has been specified for `T`, a binding-time error occurs.
  - The result of the *object_creation_expression* is a value of the run-time type that the type parameter has been bound to, produced by invoking that type’s public parameterless instance constructor. For a value type with an explicitly declared parameterless instance constructor, that constructor is invoked; otherwise, the value type’s default value is produced. The run-time type may be a reference type or a value type.
- Otherwise, if `T` is a *class_type* or a *struct_type*:
  - If `T` is an abstract or static *class_type*, a compile-time error occurs.
  - The instance constructor to invoke is determined using the overload resolution rules of [§12.6.4](expressions.md#1264-overload-resolution). The set of candidate instance constructors consists of all accessible instance constructors declared in `T`, which are applicable with respect to `A` ([§12.6.4.2](expressions.md#12642-applicable-function-member)). If the set of candidate instance constructors is empty, or if a single best instance constructor cannot be identified, a binding-time error occurs.
  - The result of the *object_creation_expression* is a value of type `T`, namely the value produced by invoking the instance constructor determined in the step above.
  - Otherwise, the *object_creation_expression* is invalid, and a binding-time error occurs.

Even if the *object_creation_expression* is dynamically bound, the compile-time type is still `T`.

The run-time processing of an *object_creation_expression* of the form `new T(A)`, where the specified or implied type `T` is *class_type* or a *struct_type* and `A` is an optional *argument_list*, consists of the following steps:

- If `T` is a *class_type*:
  - A new instance of class `T` is allocated. If there is not enough memory available to allocate the new instance, a `System.OutOfMemoryException` is thrown and no further steps are executed.
  - All fields of the new instance are initialized to their default values ([§9.3](variables.md#93-default-values)).
  - The instance constructor is invoked according to the rules of function member invocation ([§12.6.6](expressions.md#1266-function-member-invocation)). A reference to the newly allocated instance is automatically passed to the instance constructor and the instance can be accessed from within that constructor as this.
- If `T` is a *struct_type*:
  - An instance of type `T` is created by allocating a temporary local variable. Since an instance constructor of a *struct_type* is required to definitely assign a value to each field of the instance being created, no initialization of the temporary variable is necessary.
  - The instance constructor is invoked according to the rules of function member invocation ([§12.6.6](expressions.md#1266-function-member-invocation)). A reference to the newly allocated instance is automatically passed to the instance constructor and the instance can be accessed from within that constructor as this.

##### 12.8.18.2.2 Object initializers

An ***object initializer*** specifies values for zero or more fields, properties, or indexed elements of an object.

```ANTLR
object_initializer
    : '{' member_initializer_list? '}'
    | '{' member_initializer_list ',' '}'
    ;

member_initializer_list
    : member_initializer (',' member_initializer)*
    ;

member_initializer
    : initializer_target '=' initializer_value
    ;

initializer_target
    : identifier
    | '[' argument_list ']'
    ;

initializer_value
    : expression
    | 'ref' variable_reference
    | object_or_collection_initializer
    ;
```

An object initializer consists of a sequence of member initializers, enclosed by `{` and `}` tokens and separated by commas. Each *member_initializer* shall designate a target for the initialization. An *identifier* shall name an accessible field or property of the object being initialized, whereas an *argument_list* enclosed in square brackets shall specify arguments for an accessible indexer on the object being initialized. If ordinary member lookup for an *identifier* finds no match, extension member lookup ([§15.14.3](classes.md#15143-extension-member-lookup)) is performed with the object being initialized as the receiver; the result shall be an instance property. It is an error for an object initializer to include more than one member initializer for the same field or property.

> *Note*: While an object initializer is not permitted to set the same field or property more than once, there are no such restrictions for indexers. An object initializer may contain multiple initializer targets referring to indexers, and may even use the same indexer arguments multiple times. *end note*

Each *initializer_target* is followed by an equals sign and either an expression, `ref` followed by a *variable_reference*, an object initializer or a collection initializer. It is not possible for expressions within the object initializer to refer to the newly created object it is initializing.

In the *argument_list* of an *initializer_target* there is no implicit support for arguments of type `Range` ([§18.4.3](ranges.md#1843-implicit-range-support)).

A member initializer that specifies an expression after the equals sign is processed in the same way as an assignment ([§12.24.2](expressions.md#12242-simple-assignment)) to the target.

A member initializer that specifies `ref` followed by a *variable_reference* retargets a ref field of the object being initialized. It is processed as a ref assignment ([§12.24.4](expressions.md#12244-ref-assignment)) to that field, including the requirements on the target, identity conversion, writability, and safe-contexts.

A member initializer that specifies an object initializer after the equals sign is a ***nested object initializer***, i.e., an initialization of an embedded object. Instead of assigning a new value to the field or property, the assignments in the nested object initializer are treated as assignments to members of the field or property. Nested object initializers cannot be applied to properties with a value type, or to read-only fields with a value type.

A member initializer that specifies a collection initializer after the equals sign is an initialization of an embedded collection. Instead of assigning a new collection to the target field, property, or indexer, the elements given in the initializer are added to the collection referenced by the target. The target shall be of a collection type that satisfies the requirements specified in [§12.8.18.2.3](expressions.md#1281823-collection-initializers).

When the invoked constructor requires a member to be initialized ([§15.11.1](classes.md#15111-general)), the object initializer shall include an assignment to that member, whether a simple assignment ([§12.24.2](expressions.md#12242-simple-assignment)) or, for a ref field, a ref assignment ([§12.24.4](expressions.md#12244-ref-assignment)). A nested object initializer or collection initializer for that member is a compile-time error. If the constructor is decorated with the `SetsRequiredMembers` attribute ([§23.5.12.1](attributes.md#235121-the-setsrequiredmembers-attribute)), this requirement does not apply.

When an initializer target refers to an indexer, the arguments to the indexer shall always be evaluated exactly once. Thus, even if the arguments end up never getting used (e.g., because of an empty nested initializer), they are evaluated for their side effects.

For an expanded non-array parameter collection, this evaluation includes constructing and saving the collection even if there are no expanded arguments or the nested initializer is empty. The saved collection is reused for every accessor invocation generated for this initializer target. Array parameter collections instead save the expanded element values, as specified in [§12.6.2.3](expressions.md#12623-run-time-evaluation-of-argument-lists).

> *Example*: A non-array parameter collection is constructed once for a nested initializer target, including an empty nested initializer:
>
> <!-- Example: {template:"standalone-console-without-using", name:"ParamsIndexerCollectionCaching", inferOutput:true} -->
> ```csharp
> using System;
> using System.Collections;
> using System.Collections.Generic;
>
> class Elements : IEnumerable<int>
> {
>     private static int nextId;
>     public int Id { get; } = ++nextId;
>
>     public Elements() => Console.WriteLine($"Create {Id}");
>     public void Add(int value) => Console.WriteLine($"Add {value}");
>     public IEnumerator<int> GetEnumerator() => throw null;
>     IEnumerator IEnumerable.GetEnumerator() => GetEnumerator();
> }
>
> class Item
> {
>     public int A { get; set; }
>     public int B { get; set; }
> }
>
> class C
> {
>     public Item this[int key, params Elements values]
>     {
>         get
>         {
>             Console.WriteLine($"Get {values.Id}");
>             return new Item();
>         }
>     }
>
>     static void Main()
>     {
>         _ = new C { [1, 2] = { A = 3, B = 4 } };
>         _ = new C { [1] = { } };
>     }
> }
> ```
>
> produces the output:
>
> ```console
> Create 1
> Add 2
> Get 1
> Get 1
> Create 2
> ```
>
> `Elements` has no `Count` or `Length` member. The empty nested initializer still constructs an empty `Elements`, but does not invoke the getter.
>
> *end example*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
When an initializer target uses implicit `Index` support ([§18.4.2](ranges.md#1842-implicit-index-support)), a nonempty nested initializer shall compute the integer offset passed to the `int`-based indexer once and reuse it for each indexer access required by that initializer. Any required evaluation of the countable property shall occur once, as part of that computation. For an empty nested initializer, the argument expression is evaluated, but neither the countable property nor the indexer is accessed.

> *Example*: The following class represents a point with two coordinates:
>
> <!-- Example: {template:"standalone-lib-without-using", name:"ObjectInitializers1"} -->
> ```csharp
> public class Point
> {
>     public int X { get; set; }
>     public int Y { get; set; }
> }
> ```
>
> An instance of `Point` can be created and initialized as follows:
>
> <!-- Example: {template:"code-in-main", name:"ObjectInitializers1User", additionalFiles:["PointWithAutoProps.cs"]} -->
> ```csharp
> Point a = new Point { X = 0, Y = 1 };
> ```
>
> This has the same effect as
>
> <!-- Example: {template:"code-in-main", name:"ObjectInitializers1UserB", additionalFiles:["PointWithAutoProps.cs"]} -->
> ```csharp
> Point __a = new Point();
> __a.X = 0;
> __a.Y = 1;
> Point a = __a;
> ```
>
> where `__a` is an otherwise invisible and inaccessible temporary variable.
>
> The following class shows a rectangle created from two points, and the creation and initialization of a `Rectangle` instance:
>
> <!-- Example: {template:"standalone-lib-without-using", name:"ObjectInitializers2", additionalFiles:["PointWithAutoProps.cs"]} -->
> ```csharp
> public class Rectangle
> {
>     public Point P1 { get; set; }
>     public Point P2 { get; set; }
> }
> ```
>
> An instance of `Rectangle` can be created and initialized as follows:
>
> <!-- Example: {template:"code-in-main-without-using", name:"ObjectInitializers2User", additionalFiles:["PointWithAutoProps.cs","Rectangle.cs"]} -->
> ```csharp
> Rectangle r = new Rectangle
> {
>     P1 = new Point { X = 0, Y = 1 },
>     P2 = new Point { X = 2, Y = 3 }
> };
> ```
>
> This has the same effect as
>
> <!-- Example: {template:"code-in-main-without-using", name:"ObjectInitializers2UserB", additionalFiles:["PointWithAutoProps.cs","Rectangle.cs"]} -->
> ```csharp
> Rectangle __r = new Rectangle();
> Point __p1 = new Point();
> __p1.X = 0;
> __p1.Y = 1;
> __r.P1 = __p1;
> Point __p2 = new Point();
> __p2.X = 2;
> __p2.Y = 3;
> __r.P2 = __p2;
> Rectangle r = __r;
> ```
>
> where `__r`, `__p1` and `__p2` are temporary variables that are otherwise invisible and inaccessible.
>
> If `Rectangle`’s constructor allocates the two embedded `Point` instances, they can be used to initialize the embedded `Point` instances instead of assigning new instances:
>
> <!-- Example: {template:"standalone-lib-without-using", name:"ObjectInitializers3", additionalFiles:["PointWithAutoProps.cs"]} -->
> ```csharp
> public class Rectangle
> {
>     public Point P1 { get; } = new Point();
>     public Point P2 { get; } = new Point();
> }
> ```
>
> the following construct can be used to initialize the embedded `Point` instances instead of assigning new instances:
>
> <!-- Example: {template:"code-in-main-without-using", name:"ObjectInitializers3User", additionalFiles:["PointWithAutoProps.cs","RectangleWithConstructorPointAllocation.cs"]} -->
> ```csharp
> Rectangle r = new Rectangle
> {
>     P1 = { X = 0, Y = 1 },
>     P2 = { X = 2, Y = 3 }
> };
> ```
>
> This has the same effect as
>
> <!-- Example: {template:"code-in-main-without-using", name:"ObjectInitializers3UserB", additionalFiles:["PointWithAutoProps.cs","RectangleWithConstructorPointAllocation.cs"]} -->
> ```csharp
> Rectangle __r = new Rectangle();
> __r.P1.X = 0;
> __r.P1.Y = 1;
> __r.P2.X = 2;
> __r.P2.Y = 3;
> Rectangle r = __r;
> ```
>
> *end example*

##### 12.8.18.2.3 Collection initializers

A collection initializer specifies the elements of a collection.

```ANTLR
collection_initializer
    : '{' element_initializer_list '}'
    | '{' element_initializer_list ',' '}'
    ;

element_initializer_list
    : element_initializer (',' element_initializer)*
    ;

element_initializer
    : non_assignment_expression
    | '{' expression_list '}'
    ;

expression_list
    : expression (',' expression)*
    ;
```

A collection initializer consists of a sequence of element initializers, enclosed by `{` and `}` tokens and separated by commas. Each element initializer specifies an element to be added to the collection object being initialized, and consists of a list of expressions enclosed by `{` and `}` tokens and separated by commas. A single-expression element initializer can be written without braces, but cannot then be an assignment expression, to avoid ambiguity with member initializers. The *non_assignment_expression* production is defined in [§12.25](expressions.md#1225-expression).

> *Example*:
> The following is an example of an object creation expression that includes a collection initializer:
>
> <!-- Example: {template:"standalone-console", name:"CollectionInitializers1"} -->
> ```csharp
> List<int> digits = new List<int> { 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 };
> ```
>
> *end example*

The collection object to which a collection initializer is applied shall be of a type that implements `System.Collections.IEnumerable` or a compile-time error occurs. For each specified element in order from left to right, normal member lookup is applied to find a member named `Add`. If the result of the member lookup is not a method group, a compile-time error occurs. Otherwise, overload resolution is applied with the expression list of the element initializer as the argument list, and the collection initializer invokes the resulting method. Thus, the collection object shall contain an applicable instance or extension method with the name `Add` for each element initializer.

> *Example*: The following shows a class that represents a contact with a name and a list of phone numbers, and the creation and initialization of a `List<Contact>`:
>
> <!-- Example: {template:"standalone-lib", name:"CollectionInitializers2"} -->
> ```csharp
> public class Contact
> {
>     public string Name { get; set; }
>     public List<string> PhoneNumbers { get; } = new List<string>();
> }
>
> class A
> {
>     static void M()
>     {
>         var contacts = new List<Contact>
>         {
>             new Contact
>             {
>                 Name = "Chris Smith",
>                 PhoneNumbers = { "206-555-0101", "425-882-8080" }
>             },
>             new Contact
>             {
>                 Name = "Bob Harris",
>                 PhoneNumbers = { "650-555-0199" }
>             }
>         };
>     }
> }
> ```
>
> which has the same effect as
>
> ```csharp
> var __clist = new List<Contact>();
> Contact __c1 = new Contact();
> __c1.Name = "Chris Smith";
> __c1.PhoneNumbers.Add("206-555-0101");
> __c1.PhoneNumbers.Add("425-882-8080");
> __clist.Add(__c1);
> Contact __c2 = new Contact();
> __c2.Name = "Bob Harris";
> __c2.PhoneNumbers.Add("650-555-0199");
> __clist.Add(__c2);
> var contacts = __clist;
> ```
>
> where `__clist`, `__c1` and `__c2` are temporary variables that are otherwise invisible and inaccessible.
>
> *end example*

#### 12.8.18.3 Anonymous object creation expressions

An *anonymous_object_creation_expression* is used to create an object of an anonymous type.

```ANTLR
anonymous_object_creation_expression
    : 'new' anonymous_object_initializer
    ;

anonymous_object_initializer
    : '{' member_declarator_list? '}'
    | '{' member_declarator_list ',' '}'
    ;

member_declarator_list
    : member_declarator (',' member_declarator)*
    ;

member_declarator
    : simple_name
    | member_access
    | null_conditional_projection_initializer
    | base_access
    | identifier '=' expression
    ;
```

An anonymous object initializer declares an anonymous type and returns an instance of that type. An anonymous type is a nameless class type that inherits directly from `object`. The members of an anonymous type are a sequence of read-only properties inferred from the anonymous object initializer used to create an instance of the type. Specifically, an anonymous object initializer of the form

`new {` *p₁* `=` *e₁* `,` *p₂* `=` *e₂* `,` … *pᵥ* `=` *eᵥ* `}`

declares an anonymous type of the form

```csharp
class __Anonymous1
{
    private readonly «T1» «f1»;
    private readonly «T2» «f2»;
    ...
    private readonly «Tn» «fn»;

    public __Anonymous1(«T1» «a1», «T2» «a2»,..., «Tn» «an»)
    {
        «f1» = «a1»;
        «f2» = «a2»;
        ...
        «fn» = «an»;
    }

    public «T1» «p1» { get { return «f1»; } }
    public «T2» «p2» { get { return «f2»; } }
    ...
    public «Tn» «pn» { get { return «fn»; } }
    public override bool Equals(object __o) { ... }
    public override int GetHashCode() { ... }
}
```

where each «Tx» is the type of the corresponding expression «ex». The expression used in a *member_declarator* shall have a type. Thus, it is a compile-time error for an expression in a *member_declarator* to be `null` or an anonymous function.

The names of an anonymous type and of the parameter to its `Equals` method are automatically generated by the compiler and cannot be referenced in program text.

Within the same program, two anonymous object initializers that specify a sequence of properties of the same names and compile-time types in the same order will produce instances of the same anonymous type.

> *Example*: In the example
>
> <!-- Example: {template:"standalone-console-without-using", name:"AnonymousObjectCreationExpressions"} -->
> ```csharp
> var p1 = new { Name = "Lawnmower", Price = 495.00 };
> var p2 = new { Name = "Shovel", Price = 26.95 };
> p1 = p2;
> ```
>
> the assignment on the last line is permitted because `p1` and `p2` are of the same anonymous type.
>
> *end example*

The `Equals` and `GetHashcode` methods on anonymous types override the methods inherited from `object`, and are defined in terms of the `Equals` and `GetHashcode` of the properties, so that two instances of the same anonymous type are equal if and only if all their properties are equal.

A member declarator can be abbreviated to a simple name ([§12.8.4](expressions.md#1284-simple-names)), a member access ([§12.8.7](expressions.md#1287-member-access)), a null conditional projection initializer [§12.8.8](expressions.md#1288-null-conditional-member-access) or a base access ([§12.8.16](expressions.md#12816-base-access)). This is called a ***projection initializer*** and is shorthand for a declaration of and assignment to a property with the same name. Specifically, member declarators of the forms

`«identifier»`, `«expr» . «identifier»` and `«expr» ? . «identifier»`

are precisely equivalent to the following, respectively:

`«identifier» = «identifier»`, `«identifier» = «expr» . «identifier»` and `«identifier» = «expr» ? . «identifier»`

Thus, in a projection initializer the identifier selects both the value and the field or property to which the value is assigned. Intuitively, a projection initializer projects not just a value, but also the name of the value.

#### 12.8.18.4 Array creation expressions

An *array_creation_expression* is used to create a new instance of an *array_type*.

```ANTLR
array_creation_expression
    : 'new' non_array_type '[' expression_list ']' rank_specifier*
      array_initializer?
    | 'new' array_type array_initializer
    | 'new' rank_specifier array_initializer
    ;
```

An array creation expression of the first form allocates an array instance of the type that results from deleting each of the individual expressions from the expression list.

> *Example*: The array creation expression `new int[10,20]` produces an array instance of type `int[,]`, and the array creation expression new `int[10][,]` produces an array instance of type `int[][,]`. *end example*

Each expression in the expression list shall be of type `int`, `uint`, `long`, or `ulong`, or implicitly convertible to one or more of these types. The value of each expression determines the length of the corresponding dimension in the newly allocated array instance. Since the length of an array dimension shall be nonnegative, it is a compile-time error to have a constant expression with a negative value, in the expression list.

Except in an unsafe context ([§24.2](unsafe-code.md#242-unsafe-contexts)), the layout of arrays is unspecified.

If an array creation expression of the first form includes an array initializer, each expression in the expression list shall be a constant and the rank and dimension lengths specified by the expression list shall match those of the array initializer.

In an array creation expression of the second or third form, the rank of the specified array type or rank specifier shall match that of the array initializer. The individual dimension lengths are inferred from the number of elements in each of the corresponding nesting levels of the array initializer. Thus, the initializer expression in the following declaration

<!-- Example: {template:"standalone-console-without-using", name:"ArrayCreationExpressions1"} -->
```csharp
var a = new int[,] {{0, 1}, {2, 3}, {4, 5}};
```

exactly corresponds to

<!-- Example: {template:"standalone-console-without-using", name:"ArrayCreationExpressions2"} -->
```csharp
var a = new int[3, 2] {{0, 1}, {2, 3}, {4, 5}};
```

An array creation expression of the third form is referred to as an ***implicitly typed array-creation expression***. It is similar to the second form, except that the element type of the array is not explicitly given, but determined as the best common type ([§12.6.3.17](expressions.md#126317-finding-the-best-common-type-of-a-set-of-expressions)) of the set of expressions in the array initializer. For a multidimensional array, i.e., one where the *rank_specifier* contains at least one comma, this set comprises all *expression*s found in nested *array_initializer*s.

Array initializers are described further in [§17.7](arrays.md#177-array-initializers).

The result of evaluating an array creation expression is classified as a value, namely a reference to the newly allocated array instance. The run-time processing of an array creation expression consists of the following steps:

- The dimension length expressions of the *expression_list* are evaluated in order, from left to right. Following evaluation of each expression, an implicit conversion ([§10.2](conversions.md#102-implicit-conversions)) to one of the following types is performed: `int`, `uint`, `long`, `ulong`. The first type in this list for which an implicit conversion exists is chosen. If evaluation of an expression or the subsequent implicit conversion causes an exception, then no further expressions are evaluated and no further steps are executed.
- The computed values for the dimension lengths are validated, as follows: If one or more of the values are less than zero, a `System.OverflowException` is thrown and no further steps are executed.
- An array instance with the given dimension lengths is allocated. If there is not enough memory available to allocate the new instance, a `System.OutOfMemoryException` is thrown and no further steps are executed.
- All elements of the new array instance are initialized to their default values ([§9.3](variables.md#93-default-values)).
- If the array creation expression contains an array initializer, then each expression in the array initializer is evaluated and assigned to its corresponding array element. The evaluations and assignments are performed in the order the expressions are written in the array initializer—in other words, elements are initialized in increasing index order, with the rightmost dimension increasing first. If evaluation of a given expression or the subsequent assignment to the corresponding array element causes an exception, then no further elements are initialized (and the remaining elements will thus have their default values).

An array creation expression permits instantiation of an array with elements of an array type, but the elements of such an array shall be manually initialized.

> *Example*: The statement
>
> <!-- Example: {template:"standalone-console-without-using", name:"ArrayCreationExpressions3"} -->
> ```csharp
> int[][] a = new int[100][];
> ```
>
> creates a single-dimensional array with 100 elements of type `int[]`. The initial value of each element is `null`. It is not possible for the same array creation expression to also instantiate the sub-arrays, and the statement
>
> <!-- Example: {template:"standalone-console-without-using", name:"ArrayCreationExpressions4", expectedErrors:["CS0178"]} -->
> ```csharp
> int[][] a = new int[100][5]; // Error
> ```
>
> results in a compile-time error. Instantiation of the sub-arrays can instead be performed manually, as in
>
> <!-- Example: {template:"standalone-console-without-using", name:"ArrayCreationExpressions5"} -->
> ```csharp
> int[][] a = new int[100][];
> for (int i = 0; i < 100; i++)
> {
>     a[i] = new int[5];
> }
> ```
>
> *end example*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Note*:  When an array of arrays has a “rectangular” shape, that is when the sub-arrays are all of the same length, it is more efficient to use a multi-dimensional array. In the example above, instantiation of the array of arrays creates 101 objects—one outer array and 100 sub-arrays. In contrast,
>
> <!-- Example: {template:"code-in-main-without-using", name:"ArrayCreationExpressions6"} -->
> ```csharp
> int[,] a = new int[100, 5];
> ```
>
> creates only a single object, a two-dimensional array, and accomplishes the allocation in a single statement.
>
> *end note*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Example*: The following are examples of implicitly typed array creation expressions:
>
> <!-- Example: {template:"standalone-console-without-using", name:"ArrayCreationExpressions7", expectedErrors:["CS0826"]} -->
> ```csharp
> var a = new[] { 1, 10, 100, 1000 };                     // int[]
> var b = new[] { 1, 1.5, 2, 2.5 };                       // double[]
> var c = new[,] { { "hello", null }, { "world", "!" } }; // string[,]
> var d = new[] { 1, "one", 2, "two" };                   // Error
> ```
>
> The last expression causes a compile-time error because neither `int` nor `string` is implicitly convertible to the other, and so there is no best common type. An explicitly typed array creation expression must be used in this case, for example specifying the type to be `object[]`. Alternatively, one of the elements can be cast to a common base type, which would then become the inferred element type.
>
> *end example*

Implicitly typed array creation expressions can be combined with anonymous object initializers ([§12.8.18.3](expressions.md#128183-anonymous-object-creation-expressions)) to create anonymously typed data structures.

> *Example*:
>
> <!-- Example: {template:"standalone-console-without-using", name:"ArrayCreationExpressions8"} -->
> ```csharp
> var contacts = new[]
> {
>     new
>     {
>         Name = "Chris Smith",
>         PhoneNumbers = new[] { "206-555-0101", "425-882-8080" }
>     },
>     new 
>     {
>         Name = "Bob Harris",
>        PhoneNumbers = new[] { "650-555-0199" }
>     }
> };
> ```
>
> *end example*

#### 12.8.18.5 Delegate creation expressions

A *delegate_creation_expression* is used to obtain an instance of a *delegate_type*.

```ANTLR
delegate_creation_expression
    : 'new' delegate_type '(' expression ')'
    ;
```

The argument of a delegate creation expression shall be a method group, an anonymous function, or a value of either the compile-time type `dynamic` or a *delegate_type*. If the argument is a method group, it identifies the method and, for an instance method, the object for which to create a delegate. If the argument is an anonymous function it directly defines the parameters and method body of the delegate target. If the argument is a value it identifies a delegate instance of which to create a copy.

If the *expression* has the compile-time type `dynamic`, the *delegate_creation_expression* is dynamically bound ([§12.8.18.5](expressions.md#128185-delegate-creation-expressions)), and the rules below are applied at run-time using the run-time type of the *expression*. Otherwise, the rules are applied at compile-time.

The binding-time processing of a *delegate_creation_expression* of the form new `D(E)`, where `D` is a *delegate_type* and `E` is an *expression*, consists of the following steps:

- If `E` is a method group, the delegate creation expression is processed in the same way as a method group conversion ([§10.8](conversions.md#108-method-group-conversions)) from `E` to `D`.

- If `E` is an anonymous function, the delegate creation expression is processed in the same way as an anonymous function conversion ([§10.7](conversions.md#107-anonymous-function-conversions)) from `E` to `D`.
- If `E` is a value, `E` shall be compatible ([§21.2](delegates.md#212-delegate-declarations)) with `D`, and the result is a reference to a newly created delegate with a single-entry invocation list that invokes  `E`.

The run-time processing of a *delegate_creation_expression* of the form new `D(E)`, where `D` is a *delegate_type* and `E` is an *expression*, consists of the following steps:

- If `E` is a method group, the delegate creation expression is evaluated as a method group conversion ([§10.8](conversions.md#108-method-group-conversions)) from `E` to `D`.
- If `E` is an anonymous function, the delegate creation is evaluated as an anonymous function conversion from `E` to `D` ([§10.7](conversions.md#107-anonymous-function-conversions)).
- If `E` is a value of a *delegate_type*:
  - `E` is evaluated. If this evaluation causes an exception, no further steps are executed.
  - If the value of `E` is `null`, a `System.NullReferenceException` is thrown and no further steps are executed.
  - A new instance of the delegate type `D` is allocated. If there is not enough memory available to allocate the new instance, a `System.OutOfMemoryException` is thrown and no further steps are executed.
  - The new delegate instance is initialized with a single-entry invocation list that invokes `E`.

The invocation list of a delegate is determined when the delegate is instantiated and then remains constant for the entire lifetime of the delegate. In other words, it is not possible to change the target callable entities of a delegate once it has been created.

> *Note*: Remember, when two delegates are combined or one is removed from another, a new delegate results; no existing delegate has its content changed. *end note*

It is not possible to create a delegate that refers to a property, indexer, user-defined operator, instance constructor, finalizer, or static constructor.

> *Example*: As described above, when a delegate is created from a method group, the parameter list and return type of the delegate determine which of the overloaded methods to select. In the example
>
> <!-- Example: {template:"standalone-lib-without-using", name:"DelegateCreationExpressions"} -->
> ```csharp
> delegate double DoubleFunc(double x);
>
> class A
> {
>     DoubleFunc f = new DoubleFunc(Square);
>
>     static float Square(float x) => x * x;
>     static double Square(double x) => x * x;
> }
> ```
>
> the `A.f` field is initialized with a delegate that refers to the second `Square` method because that method exactly matches the parameter list and return type of `DoubleFunc`. Had the second `Square` method not been present, a compile-time error would have occurred.
>
> *end example*

### 12.8.19 The typeof operator

The `typeof` operator is used to obtain the `System.Type` object for a type.

```ANTLR
typeof_expression
    : 'typeof' '(' type ')'
    | 'typeof' '(' unbound_type_name ')'
    | 'typeof' '(' 'void' ')'
    ;

unbound_type_name
    : identifier generic_dimension_specifier?
      ('.' identifier generic_dimension_specifier?)*
    | unbound_qualified_alias_member
      ('.' identifier generic_dimension_specifier?)*
    ;

unbound_qualified_alias_member
    : identifier '::' identifier generic_dimension_specifier?
    ;

generic_dimension_specifier
    : '<' comma* '>'
    ;

comma
    : ','
    ;

```

The first form of *typeof_expression* consists of a `typeof` keyword followed by a parenthesized type. The result of an expression of this form is the `System.Type` object for the indicated type. There is only one `System.Type` object for any given type. This means that for a type `T`, `typeof(T) == typeof(T)` is always true. The type cannot be `dynamic`.

The second form of *typeof_expression* consists of a `typeof` keyword followed by a parenthesized *unbound_type_name*.

> *Note*: The grammars of *unbound_type_name* and *unbound_qualified_alias_member* follow those of *type_name* ([§7.7](basic-concepts.md#77-namespace-and-type-names)) and *qualified_alias_member* ([§14.9.1](namespaces.md#1491-general)) except that *generic_dimension_specifier*s are substituted for *type_argument_list*s. *end note*

When recognising the operand of a *typeof_expression* if both *unbound_type_name* and *type_name* are applicable, namely when it contains neither a *generic_dimension_specifier* nor a *type_argument_list*, then *type_name* shall be chosen.

> *Note*: ANTLR makes the specified choice automatically due to the ordering of the alternatives of *typeof_expression*. *end note*

The meaning of an *unbound_type_name* is determined as if:

- The sequence of tokens is converted to a *type_name* by replacing each *generic_dimension_specifier* with a *type_argument_list* having the same number of commas and the keyword `object` as each *type_argument*.
- The resulting *type_name* is resolved to a constructed type ([§7.7](basic-concepts.md#77-namespace-and-type-names)).
- The *unbound_type_name* is then the unbound generic type associated with the resolved constructed type ([§8.4](types.md#84-constructed-types)).

> *Note*: There is no requirement for an implementation to transform the sequence of tokens, or produce the intermediary constructed type, just that the unbound generic type that is determined is “as if” this process was followed. *end note*

It is an error for the type name to be a nullable reference type.

The result of the *typeof_expression* is the `System.Type` object for the resulting unbound generic type.

The third form of *typeof_expression* consists of a `typeof` keyword followed by a parenthesized `void` keyword. The result of an expression of this form is the `System.Type` object that represents the absence of a type. The type object returned by `typeof(void)` is distinct from the type object returned for any type.

> *Note*: This special `System.Type` object is useful in class libraries that allow reflection onto methods in the language, where those methods wish to have a way to represent the return type of any method, including `void` methods, with an instance of `System.Type`. *end note*

The `typeof` operator can be used on a type parameter. It is a compile time error if the type name is known to be a nullable reference type. The result is the `System.Type` object for the run-time type that was bound to the type parameter. If the run-time type is a nullable reference type, the result is the corresponding non-nullable reference type. The `typeof` operator can also be used on a constructed type or an unbound generic type ([§8.4.4](types.md#844-bound-and-unbound-types)). The `System.Type` object for an unbound generic type is not the same as the `System.Type` object of the instance type ([§15.3.2](classes.md#1532-the-instance-type)). The instance type is always a closed constructed type at run-time so its `System.Type` object depends on the run-time type arguments in use. The unbound generic type, on the other hand, has no type arguments, and yields the same `System.Type` object regardless of runtime type arguments.

> *Example*: The example
>
> <!-- Example: {template:"standalone-console", name:"TypeofOperator", inferOutput:true} -->
> ```csharp
> class X<T>
> {
>     public static void PrintTypes()
>     {
>         Type[] t =
>         {
>             typeof(int),
>             typeof(System.Int32),
>             typeof(string),
>             typeof(double[]),
>             typeof(void),
>             typeof(T),
>             typeof(X<T>),
>             typeof(X<X<T>>),
>             typeof(X<>)
>         };
>         for (int i = 0; i < t.Length; i++)
>         {
>             Console.WriteLine(t[i]);
>         }
>     }
> }
>
> class Test
> {
>     static void Main()
>     {
>         X<int>.PrintTypes();
>     }
> }
> ```
>
> produces the following output:
>
> ```console
> System.Int32
> System.Int32
> System.String
> System.Double[]
> System.Void
> System.Int32
> X`1[System.Int32]
> X`1[X`1[System.Int32]]
> X`1[T]
> ```
>
> Note that `int` and `System.Int32` are the same type.
> The result of `typeof(X<>)` does not depend on the type argument but the result of `typeof(X<T>)` does.
>
> *end example*

It is an error to use `generic_dimension_specifier` outside of a `typeof` or `nameof` expression.  Within either of those expressions it is an error to use `generic_dimension_specifier` within a `type_argument_list`, `array_type`, `pointer_type`, or `nullable_type`.

### 12.8.20 The sizeof operator

The `sizeof` operator returns the number of 8-bit bytes occupied by a variable of a given type.

```ANTLR
sizeof_expression
    : 'sizeof' '(' unmanaged_type ')'
    ;
```

For certain types the `sizeof` operator yields a constant `int` value as shown in the table below:

|**Expression**     | **Result** |
|-----------------  | ---------- |
|`sizeof(sbyte)`    | 1          |
|`sizeof(byte)`     | 1          |
|`sizeof(short)`    | 2          |
|`sizeof(ushort)`   | 2          |
|`sizeof(int)`      | 4          |
|`sizeof(uint)`     | 4          |
|`sizeof(long)`     | 8          |
|`sizeof(ulong)`    | 8          |
|`sizeof(char)`     | 2          |
|`sizeof(float)`    | 4          |
|`sizeof(double)`   | 8          |
|`sizeof(bool)`     | 1          |
|`sizeof(decimal)`  | 16         |

For an enum type `T`, the result of the expression `sizeof(T)` is a constant value equal to the size of its underlying type, as given above.

For all other operand types, the `sizeof` operator is specified in [§24.6.9](unsafe-code.md#2469-the-sizeof-operator), and is allowed only in an unsafe context.

### 12.8.21 The checked and unchecked operators

The `checked` and `unchecked` operators are used to control the overflow-checking context for integral-type arithmetic operations and conversions. They may also be used to control the overflow-checking context for various operations and conversions involving user-defined types ([§15.10.1](classes.md#15101-general)).

```ANTLR
checked_expression
    : 'checked' '(' expression ')'
    ;

unchecked_expression
    : 'unchecked' '(' expression ')'
    ;
```

The `checked` operator evaluates the contained expression in a checked context, and the `unchecked` operator evaluates the contained expression in an unchecked context. A *checked_expression* or *unchecked_expression* corresponds exactly to a *parenthesized_expression* ([§12.8.5](expressions.md#1285-parenthesized-expressions)), except that the contained expression is evaluated in the given overflow checking context.

The overflow checking context can also be controlled through the `checked` and `unchecked` statements ([§13.12](statements.md#1312-the-checked-and-unchecked-statements)).

The following operations are affected by the overflow checking context established by the checked and unchecked operators and statements:

- The predefined `++` and `--` operators ([§12.8.17](expressions.md#12817-postfix-increment-and-decrement-operators) and [§12.9.7](expressions.md#1297-prefix-increment-and-decrement-operators)), when the operand is of an integral or enum type.
- The predefined `-` unary operator ([§12.9.3](expressions.md#1293-unary-minus-operator)), when the operand is of an integral type.
- The predefined `+`, `-`, `*`, and `/` binary operators ([§12.13](expressions.md#1213-arithmetic-operators)), when both operands are of integral or enum types.
- Explicit numeric conversions ([§10.3.2](conversions.md#1032-explicit-numeric-conversions)) from one integral or enum type to another integral or enum type, or from `float` or `double` to an integral or enum type.
- User-defined `++`, `--`, unary `-`, and binary `+`, `-`, `*`, and `/` operators ([§15.10.1](classes.md#15101-general)), when a checked form of the operator is declared on the operand type.
- User-defined explicit conversion operators ([§15.10.4](classes.md#15104-conversion-operators)), when a checked form of the conversion operator is declared.

When one of the predefined operators or explicit numeric conversions listed above produces a result that is too large to represent in the destination type, the context in which the operation is performed controls the resulting behavior:

- In a `checked` context, if the operation is a constant expression ([§12.26](expressions.md#1226-constant-expressions)), a compile-time error occurs. Otherwise, when the operation is performed at run-time, a `System.OverflowException` is thrown.
- In an `unchecked` context, the result is truncated by discarding any high-order bits that do not fit in the destination type.

For user-defined operators and conversions, the overflow checking context affects the selection of the operator ([§12.4.7](expressions.md#1247-candidate-user-defined-operators), [§10.5.5](conversions.md#1055-user-defined-explicit-conversions)). It does not impose overflow behavior on the selected operator or change the overflow checking context of its body ([§15.10.1](classes.md#15101-general)).

For non-constant expressions ([§12.26](expressions.md#1226-constant-expressions)) (expressions that are evaluated at run-time) that are not enclosed by any `checked` or `unchecked` operators or statements, the default overflow checking context is unchecked, unless external factors (such as compiler switches and execution environment configuration) call for checked evaluation.

For constant expressions ([§12.26](expressions.md#1226-constant-expressions)) (expressions that can be fully evaluated at compile-time), the default overflow checking context is always checked. Unless a constant expression is explicitly placed in an `unchecked` context, overflows that occur during the compile-time evaluation of the expression always cause compile-time errors.

The body of an anonymous function is not affected by `checked` or `unchecked` contexts in which the anonymous function occurs.

> *Example*: In the following code
>
> <!-- Example: {template:"standalone-lib-without-using", name:"CheckedAndUncheckedOperators1"} -->
> ```csharp
> class Test
> {
>     static readonly int x = 1000000;
>     static readonly int y = 1000000;
>
>     static int F() => checked(x * y);    // Throws OverflowException
>     static int G() => unchecked(x * y);  // Returns -727379968
>     static int H() => x * y;             // Depends on default
> }
> ```
>
> no compile-time errors are reported since neither of the expressions can be evaluated at compile-time. At run-time, the `F` method throws a `System.OverflowException`, and the `G` method returns –727379968 (the lower 32 bits of the out-of-range result). The behavior of the `H` method depends on the default overflow-checking context for the compilation, but it is either the same as `F` or the same as `G`.
>
> *end example*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Example*: In the following code
>
> <!-- Example: {template:"standalone-lib-without-using", name:"CheckedAndUncheckedOperators2", expectedErrors:["CS0220","CS0220"]} -->
> ```csharp
> class Test
> {
>     const int x = 1000000;
>     const int y = 1000000;
>
>     static int F() => checked(x * y);    // Compile-time error, overflow
>     static int G() => unchecked(x * y);  // Returns -727379968
>     static int H() => x * y;             // Compile-time error, overflow
> }
> ```
>
> the overflows that occur when evaluating the constant expressions in `F` and `H` cause compile-time errors to be reported because the expressions are evaluated in a `checked` context. An overflow also occurs when evaluating the constant expression in `G`, but since the evaluation takes place in an `unchecked` context, the overflow is not reported.
>
> *end example*

The `checked` and `unchecked` operators only affect the overflow checking context for those operations that are textually contained within the “`(`” and “`)`” tokens. The operators have no effect on function members that are invoked as a result of evaluating the contained expression.

> *Example*: In the following code
>
> <!-- Example: {template:"standalone-lib-without-using", name:"CheckedAndUncheckedOperators3"} -->
> ```csharp
> class Test
> {
>     static int Multiply(int x, int y) => x * y;
>
>     static int F() => checked(Multiply(1000000, 1000000));
> }
> ```
>
> the use of `checked` in F does not affect the evaluation of `x * y` in `Multiply`, so `x * y` is evaluated in the default overflow checking context.
>
> *end example*

The `unchecked` operator is convenient when writing constants of the signed integral types in hexadecimal notation.

> *Example*:
>
> <!-- Example: {template:"standalone-lib-without-using", name:"CheckedAndUncheckedOperators4"} -->
> ```csharp
> class Test
> {
>     public const int AllBits = unchecked((int)0xFFFFFFFF);
>     public const int HighBit = unchecked((int)0x80000000);
> }
> ```
>
> Both of the hexadecimal constants above are of type `uint`. Because the constants are outside the `int` range, without the `unchecked` operator, the casts to `int` would produce compile-time errors.
>
> *end example*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Note*: The `checked` and `unchecked` operators and statements allow programmers to control certain aspects of some numeric calculations. However, the behavior of some numeric operators depends on their operands’ data types. For example, multiplying two decimals always results in an exception on overflow even within an explicitly unchecked construct. Similarly, multiplying two floats never results in an exception on overflow even within an explicitly checked construct. In addition, other operators are never affected by the mode of checking, whether default or explicit. *end note*

### 12.8.22 Default value expressions

A default value expression is used to obtain the default value ([§9.3](variables.md#93-default-values)) of a type.

```ANTLR
default_value_expression
    : explicitly_typed_default
    | default_literal
    ;

explicitly_typed_default
    : 'default' '(' type ')'
    ;

default_literal
    : 'default'
    ;
```

A *default_literal* represents a default value ([§9.3](variables.md#93-default-values)). It does not have a type, but can be converted to any type through a default literal conversion ([§10.2.16](conversions.md#10216-default-literal-conversions)).

The result of a *default_value_expression* is the default ([§9.3](variables.md#93-default-values)) of the explicit type in an *explicitly_typed_default*, or the target type of the conversion for a *default_value_expression*.

A *default_value_expression* is a constant expression ([§12.26](expressions.md#1226-constant-expressions)) if the type is one of:

- a reference type
- a type parameter that is known to be a reference type ([§8.2](types.md#82-reference-types));
- one of the following value types: `sbyte`, `byte`, `short`, `ushort`, `int`, `uint`, `nint`, `nuint`, `long`, `ulong`, `char`, `float`, `double`, `decimal`, `bool`; or
- any enumeration type.

A reference variable field `rv` of type `T` shall not have an explicit initializer of `default`.

> *Note*: If one tries to initialize `rv` using `rv = default`, this does not set the reference variable to `null`. Instead, it attempts to set the value of the (possibly non-existent) referent to the default value for type `T`. *end note*

When an instance of a struct `S` having a required member list ([§15.7.1](classes.md#1571-general)) is created with a value of `default` or `default(S)`, required-member setting is not enforced. However, such setting is enforced for an instance created with `new S()`, even when `S` has no parameterless constructor and the default struct constructor is used.

> *Example*: Consider the following:
>
> <!-- Example: {template:"standalone-console", name:"RequiredMembers", expectedErrors:["CS9035"], expectedWarnings:["CS0219","CS0219","CS0219"]} -->
> ```csharp
> S v1 = default;     // OK: no checking for required members
> S v2 = default(S);  // OK: no checking for required members
> S v3 = new S();     // error: required member must be set
> S v4 = new S() { reqInt = default };  // OK: required member is set
>
> public struct S
> {
>     public required int reqInt;
> }
> ```
>
> *end example*

### 12.8.23 Stack allocation

A stack allocation expression allocates a block of memory from the execution stack. The ***execution stack*** is an area of memory where local variables are stored. The execution stack is not part of the managed heap. The memory used for local variable storage is automatically recovered when the current function returns.

The safe context rules for a stack allocation expression are described in [§16.8.15.10](structs.md#1681510-stackalloc).

```ANTLR
stackalloc_expression
    : 'stackalloc' unmanaged_type '[' expression ']'
    | 'stackalloc' unmanaged_type? '[' constant_expression? ']' stackalloc_initializer
    ;

stackalloc_initializer
     : '{' stackalloc_initializer_element_list '}'
     ;

stackalloc_initializer_element_list
     : stackalloc_element_initializer (',' stackalloc_element_initializer)* ','?
     ;
    
stackalloc_element_initializer
    : expression
    ;
```

The *unmanaged_type* ([§8.8](types.md#88-unmanaged-types)) indicates the type of the items that will be stored in the newly allocated location, and the *expression* indicates the number of these items. Taken together, these specify the required allocation size. The type of *expression* shall be implicitly convertible to the type `int`.

As the size of a stack allocation cannot be negative, it is a compile-time error to specify the number of items as a *constant_expression* that evaluates to a negative value.

At runtime if the number of items to be allocated is a negative value then the behavior is undefined. If it is zero, then no allocation is made, and the value returned is implementation-defined. If there is not enough memory available to allocate the items a `System.StackOverflowException` is thrown.

When a *stackalloc_initializer* is present:

- If *unmanaged_type* is omitted, it is inferred following the rules for best common type ([§12.6.3.17](expressions.md#126317-finding-the-best-common-type-of-a-set-of-expressions)) for the set of *stackalloc_element_initializer*s.
- If *constant_expression* is omitted it is inferred to be the number of *stackalloc_element_initializer*s.
- If *constant_expression* is present it shall equal the number of *stackalloc_element_initializer*s.

Each *stackalloc_element_initializer* shall have an implicit conversion to *unmanaged_type* ([§10.2](conversions.md#102-implicit-conversions)). The *stackalloc_element_initializer*s initialize elements in the allocated memory in increasing order, starting with the element at index zero. In the absence of a *stackalloc_initializer*, the content of the newly allocated memory is undefined.

If a *stackalloc_expression* occurs directly as the initializing expression of a *local_variable_declaration* ([§13.6.2](statements.md#1362-local-variable-declarations)), where the *local_variable_type* is either a pointer type ([§24.3](unsafe-code.md#243-pointer-types)) or inferred (`var`), then the result of the *stackalloc_expression* is a pointer of type `T*` ([§24.9](unsafe-code.md#249-stack-allocation)). In this case the *stackalloc_expression* must appear in unsafe code. Otherwise the result of a *stackalloc_expression* is an instance of type `Span<T>`, where `T` is the *unmanaged_type*:

- `Span<T>` ([§C.3](standard-library.md#c3-standard-library-types-not-defined-in-isoiec-23271)) is a ref struct type ([§16.2.3](structs.md#1623-ref-modifier)), which presents a block of memory, here the block allocated by the *stackalloc_expression*, as an indexable collection of typed (`T`) items.
- The result’s `Length` property returns the number of items allocated.
- The result’s indexer ([§15.9](classes.md#159-indexers)) returns a *variable_reference* ([§9.5](variables.md#95-variable-references)) to an item of the allocated block and is range checked.

Stack allocation initializers are not permitted in `catch` or `finally` blocks ([§13.11](statements.md#1311-the-try-statement)).

> *Note*: There is no way to explicitly free memory allocated using `stackalloc`. *end note*

All stack-allocated memory blocks created during the execution of a function member are automatically discarded when that function member returns.

Except for the `stackalloc` operator, C# provides no predefined constructs for managing non-garbage collected memory. Such services are typically provided by supporting class libraries or imported directly from the underlying operating system.

> *Example*:
>
> <!-- Example: {template:"standalone-console", name:"StackAllocation", expectedErrors:["CS0214","CS8346"]} -->
> ```csharp
> // Memory uninitialized
> Span<int> span1 = stackalloc int[3];
> // Memory initialized
> Span<int> span2 = stackalloc int[3] { -10, -15, -30 };
> // Type int is inferred
> Span<int> span3 = stackalloc[] { 11, 12, 13 };
> // Error; result is int*, not allowed in a safe context
> var span4 = stackalloc[] { 11, 12, 13 };
> // Error; no conversion from Span<int> to Span<long>
> Span<long> span5 = stackalloc[] { 11, 12, 13 };
> // Converts 11 and 13, and returns Span<long> 
> Span<long> span6 = stackalloc[] { 11, 12L, 13 };
> // Converts all and returns Span<long>
> Span<long> span7 = stackalloc long[] { 11, 12, 13 };
> // Implicit conversion of Span<T>
> ReadOnlySpan<int> span8 = stackalloc int[] { 10, 22, 30 };
> // Implicit conversion of Span<T>
> Widget<double> span9 = stackalloc double[] { 1.2, 5.6 };
> 
> public class Widget<T>
> {
>     public static implicit operator Widget<T>(Span<double> sp) { return null; }
> }
> ```
>
> In the case of `span8`, `stackalloc` results in a `Span<int>`, which is converted by an implicit operator to `ReadOnlySpan<int>`. Similarly, for `span9`, the resulting `Span<double>` is converted to the user-defined type `Widget<double>` using the conversion, as shown.
> *end example*

### 12.8.24 The nameof operator

A *nameof_expression* is used to obtain the name of a program entity as a constant string.

```ANTLR
nameof_expression
    : 'nameof' '(' named_entity ')'
    ;
    
named_entity
    : named_entity_target ('.' identifier
        (type_argument_list | generic_dimension_specifier)?)*
    ;
    
named_entity_target
    : simple_name
    | 'this'
    | 'base'
    | predefined_type 
    | qualified_alias_member
    ;
```

Because `nameof` is not a keyword, a *nameof_expression* is always syntactically ambiguous with an invocation of the simple name `nameof`. For compatibility reasons, if a name lookup ([§12.8.4](expressions.md#1284-simple-names)) of the name `nameof` succeeds, the expression is treated as an *invocation_expression* — regardless of whether the invocation is valid. Otherwise it is a *nameof_expression*.

Each segment of the *named_entity* is resolved at compile time using simple name lookup ([§12.8.4](expressions.md#1284-simple-names)), member access lookup ([§12.8.7](expressions.md#1287-member-access)), or qualified alias member lookup ([§14.9](namespaces.md#149-qualified-alias-member)), as appropriate, with the following additional rules:

- A segment with a *generic_dimension_specifier* is looked up with the arity determined in [§12.8.4](expressions.md#1284-simple-names) and shall identify a generic type with that number of type parameters. Where the lookup rules would construct a type with the given type arguments, such a segment instead refers to the unbound generic type identified by lookup.
- Subsequent member lookup uses the declared type parameters, including their constraints, in place of the type arguments omitted by each *generic_dimension_specifier*. Explicitly supplied type arguments for other segments retain their specified meanings. Accessibility is checked at the location of the *nameof_expression*.
- Where lookup results in an error because an instance member was found in a static context, a *nameof_expression* produces no such error.

It is a compile-time error for a *named_entity* designating a method group to have a *type_argument_list*. In a context where `field` denotes a property’s backing field ([§12.8.15](expressions.md#12815-backing-field-access)), it is a compile-time error for the *named_entity* to be the unescaped keyword `field`. It is a compile time error for a *named_entity_target* to have the type `dynamic`.

A *nameof_expression* is a constant expression of type `string`, and has no effect at runtime. Specifically, its *named_entity* is not evaluated, and is ignored for the purposes of definite assignment analysis ([§9.4.4.22](variables.md#94422-general-rules-for-simple-expressions)). Its value is the last identifier of the *named_entity* before the optional final *type_argument_list* or *generic_dimension_specifier*, transformed in the following way:

- The prefix “`@`”, if used, is removed.
- Each *unicode_escape_sequence* is transformed into its corresponding Unicode character.
- Any *formatting_characters* are removed.

These are the same transformations applied in [§6.4.3](lexical-structure.md#643-identifiers) when testing equality between identifiers.

> *Example*: The following illustrates the results of various `nameof` expressions, assuming a generic type `List<T>` declared within the `System.Collections.Generic` namespace:
>
> <!-- Example: {template:"standalone-console", name:"NameofExpressions", ignoredWarnings:["CS0219"]} -->
> ```csharp
> using TestAlias = System.String;
> 
> class Program
> {
>     static void Main()
>     {
>         var point = (x: 3, y: 4);
> 
>         string n1 = nameof(System);                      // "System"
>         string n2 = nameof(System.Collections.Generic);  // "Generic"
>         string n3 = nameof(point);                       // "point"
>         string n4 = nameof(point.x);                     // "x"
>         string n5 = nameof(Program);                     // "Program"
>         string n6 = nameof(System.Int32);                // "Int32"
>         string n7 = nameof(TestAlias);                   // "TestAlias"
>         string n8 = nameof(List<int>);                   // "List"
>         string n9 = nameof(Program.InstanceMethod);      // "InstanceMethod"
>         string n10 = nameof(Program.GenericMethod);      // "GenericMethod"
>         string n11 = nameof(Program.NestedClass);        // "NestedClass"
>         string x1 = nameof(List<>);                      // "List"
>
>         // Invalid
>         // string x2 = nameof(List<T>);           // T is not in scope
>         // string x3 = nameof(GenericMethod<>);   // Empty type argument list
>         // string x4 = nameof(GenericMethod<T>);  // T is not in scope
>         // string x5 = nameof(int);               // Keywords not permitted
>         // Type arguments not permitted for method group
>         // string x6 = nameof(GenericMethod<Program>);
>     }
> 
>     void InstanceMethod() { }
> 
>     void GenericMethod<T>()
>     {
>         string n1 = nameof(List<T>); // "List"
>         string n2 = nameof(T);       // "T"
>     }
> 
>     class NestedClass { }
> }
> ```
>
> Potentially surprising parts of this example are the resolution of `nameof(System.Collections.Generic)` to just “Generic” instead of the full namespace, and of `nameof(TestAlias)` to “TestAlias” rather than “String”.
> *end example*

### 12.8.25 Anonymous method expressions

An *anonymous_method_expression* is one of two ways of defining an anonymous function. These are further described in [§12.22](expressions.md#1222-anonymous-function-expressions).

### 12.8.26 Collection expressions

A ***collection expression*** is a `[]`-delimited, comma-separated set of zero or more *collection_element*s that together represent a collection.

```ANTLR
collection_expression
    : '[' (collection_element (',' collection_element)* ','?)? ']'
    ;

collection_element
    : expression_element
    | spread_element
    ;

expression_element
    : expression
    ;

spread_element
    : '..' expression
    ;
```

An unparenthesized *collection_element* that begins with `..` is interpreted as a *spread_element*, rather than an *expression_element* containing a range expression. A parenthesized range expression, such as `(..2)`, may be an *expression_element*.

On its own, a *collection_expression* has no type, but, rather, it is target-typed; that is, depending on the context in which it is used, it is converted ([§10.2.22](conversions.md#10222-implicit-collection-expression-conversions)) to the type of the target (presuming such a conversion is permitted). The valid target types and their constructibility requirements are specified in [§10.2.22](conversions.md#10222-implicit-collection-expression-conversions). These include certain types that support a *collection_initializer* ([§12.8.18.2.3](expressions.md#1281823-collection-initializers)) and types with a collection-creation method ([§15.18.1](classes.md#15181-general)).

The *expression* of a *collection_element* need not be a constant. A *collection_expression* is not a compile-time constant, even if all its *collection_element*s are.

> *Example*:
>
> <!-- Example: {template:"standalone-console", name:"CollectionExpressions1"} -->
> ```csharp
> string[] colors = ["red", "white", "blue"];  // initialization
> List<int> counts = [10, 25, 45, 67];
> Span<double> list = [5.4, 3.9F, 123, 'x'];
> ReadOnlySpan<object> items = [counts[2], 19.5, 'X', colors[1]];
> int v = ((int[])[10, 20])[1];  // explicit target type cast
> ```
>
> In the case of `colors`, the collection expression is converted to a `string[]` having `Length` 3. For `counts`, the collection expression is converted to a `List<int>` having `Count` 4. For `list`, the collection expression is converted to a `Span<double>` having `Length` 4, with the *expression*s being converted implicitly to `double`, as necessary. For `items`, the collection expression is converted to a `ReadOnlySpan<object>` having `Length` 4, with the *expression*s being boxed. *end example*

The *collection_expression* `[]` represents an empty collection. The conversion of such an expression results in a collection with no elements. No `Count` or `Length` member is required; where such a member is present, it reports 0, and any property `IsEmpty` reports `true`.

A *spread_element* causes the set of *collection_element*s designated by *expression* to be copied to the new collection starting at the location of that *spread_element*. *expression* shall designate an entity that is enumerable using a `foreach` statement.

> *Example*:
>
> <!-- Example: {template:"standalone-console", name:"CollectionExpressions2"} -->
> ```csharp
> string[] colors1 = ["red", "white", "blue"];
> string[] colors2 = ["black", .. colors1, "yellow"];
> List<string> directions = ["north", "south", "east", "west"];
> Span<string> words = ["March", .. colors1, "Hello",.. directions];
> ReadOnlySpan<object> things = [123, 10.5, .. directions];
>
> int[] counts = [10, 20, 30];
> List<double> values = [1.2, 3.5];
> Span<ValueType> numbers = [.. counts, .. values];
> ```
>
> `colors2` contains five elements: `"black"`, `"red"`, `"white"`, `"blue"`, and `"yellow"`. `words` is created from two elements of type `string` plus all the elements of a `string[]` and a `List<string>`, in the order shown. And `things` is created from an `int`, a `double`, and all the elements of a `List<string>`. As shown, the types of the container from which a collection is copied is immaterial. And in the case of `numbers`, the element types need not be the same. *end example*

If the *expression* in a *spread_element* is `[]`, that *spread_element* may be ignored, as it contributes no elements.

The safe-context ([§16.8.15](structs.md#16815-safe-context-constraint)) of a collection expression is determined as follows:

- An empty collection expression `[]` has safe-context of caller-context.
- A collection expression converted to `System.ReadOnlySpan<T>` has safe-context of caller-context if all its elements are constant expressions and `T` is `bool`, `sbyte`, `byte`, `short`, `ushort`, `char`, `int`, `uint`, `long`, `ulong`, `float`, or `double`.
- Any other collection expression converted to `System.Span<T>` or `System.ReadOnlySpan<T>` has safe-context of declaration-block.
- For a collection expression converted to a ref struct type with a collection-creation method, its safe-context is that of an invocation of that method ([§16.8.15.6](structs.md#168156-method-and-property-invocation)), with the collection expression converted to the method's `ReadOnlySpan<T>` parameter type as the argument. The preceding rules determine the argument's safe-context; whether the parameter is `scoped` determines whether that context contributes to the result.
- Otherwise, the safe-context is caller-context.

These contexts constrain the lifetime of the result independently of the storage strategy used to construct it ([§15.18.2](classes.md#15182-collection-construction)).

## 12.9 Unary operators

### 12.9.1 General

The `+`, `-`, `!` (logical negation [§12.9.4](expressions.md#1294-logical-negation-operator) only), `~`, `^`, `++`, `--`, cast, and `await` operators are called the unary operators.

> *Note*: The postfix null-forgiving operator ([§12.8.9](expressions.md#1289-null-forgiving-expressions)), `!`, due to its compile-time and non-overloadable only nature, is excluded from the above list. *end note*

```ANTLR
unary_expression
    : primary_expression
    | '+' unary_expression
    | '-' unary_expression
    | logical_negation_operator unary_expression
    | '~' unary_expression
    | '^' unary_expression
    | pre_increment_expression
    | pre_decrement_expression
    | cast_expression
    | await_expression
    | pointer_indirection_expression    // unsafe code support
    | addressof_expression              // unsafe code support
    ;
```

*pointer_indirection_expression* ([§24.6.2](unsafe-code.md#2462-pointer-indirection)) and *addressof_expression* ([§24.6.5](unsafe-code.md#2465-the-address-of-operator)) are available only in unsafe code ([§24](unsafe-code.md#24-unsafe-code)).

If the operand of a *unary_expression* has the compile-time type `dynamic`, it is dynamically bound ([§12.3.3](expressions.md#1233-dynamic-binding)). In this case:

- the compile-time type of the *unary_expression* is:
  - `Index` for the `^` index from-end operator ([§12.9.6](expressions.md#1296-index-from-end-operator))
  - `dynamic` for all other unary operators; and
- the resolution described below will take place at run-time using the run-time type of the operand.

### 12.9.2 Unary plus operator

For an operation of the form `+x`, unary operator overload resolution ([§12.4.4](expressions.md#1244-unary-operator-overload-resolution)) is applied to select a specific operator implementation. The operand is converted to the parameter type of the selected operator, and the type of the result is the return type of the operator. The predefined unary plus operators are:

```csharp
int operator +(int x);
uint operator +(uint x);
nint operator +(nint x);
nuint operator +(nuint x);
long operator +(long x);
ulong operator +(ulong x);
float operator +(float x);
double operator +(double x);
decimal operator +(decimal x);
```

For each of these operators, the result is simply the value of the operand.

Lifted ([§12.4.9](expressions.md#1249-lifted-operators)) forms of the unlifted predefined unary plus operators defined above are also predefined.

### 12.9.3 Unary minus operator

For an operation of the form `-x`, unary operator overload resolution ([§12.4.4](expressions.md#1244-unary-operator-overload-resolution)) is applied to select a specific operator implementation. The operand is converted to the parameter type of the selected operator, and the type of the result is the return type of the operator. The predefined unary minus operators are:

- Integer negation:

  ```csharp
  int operator -(int x);
  nint operator -(nint x);
  long operator -(long x);
  ```

  The result is computed by subtracting `X` from zero. If the value of `X` is the smallest representable value of the operand type then the mathematical negation of `X` is not representable within the operand type. If this occurs within a `checked` context, a `System.OverflowException` is thrown; if it occurs within an `unchecked` context, the result is the value of the operand and the overflow is not reported.

  If the operand of the negation operator is of type `uint`, it is converted to type `long`, and the type of the result is `long`. An exception is the rule that permits the `int` value `−2147483648` (−2³¹) to be written as a decimal integer literal ([§6.4.5.3](lexical-structure.md#6453-integer-literals)).

  If the operand of the negation operator is of type `nuint`, a compile-time error occurs.

  If the operand of the negation operator is of type `ulong`, a compile-time error occurs. An exception is the rule that permits the `long` value `−9223372036854775808` (−2⁶³) to be written as a decimal integer literal ([§6.4.5.3](lexical-structure.md#6453-integer-literals))
- Floating-point negation:

  ```csharp
  float operator -(float x);
  double operator -(double x);
  ```

  The result is the value of `X` with its sign inverted. If `x` is `NaN`, the result is also `NaN`.
- Decimal negation:

  ```csharp
  decimal operator -(decimal x);
  ```

  The result is computed by subtracting `X` from zero. Decimal negation is equivalent to using the unary minus operator of type `System.Decimal`.

Lifted ([§12.4.9](expressions.md#1249-lifted-operators)) forms of the unlifted predefined unary minus operators defined above are also predefined.

### 12.9.4 Logical negation operator

For an operation of the form `!x`, unary operator overload resolution ([§12.4.4](expressions.md#1244-unary-operator-overload-resolution)) is applied to select a specific operator implementation. The operand is converted to the parameter type of the selected operator, and the type of the result is the return type of the operator. Only one predefined logical negation operator exists:

```csharp
bool operator !(bool x);
```

This operator computes the logical negation of the operand: If the operand is `true`, the result is `false`. If the operand is `false`, the result is `true`.

Lifted ([§12.4.9](expressions.md#1249-lifted-operators)) forms of the unlifted predefined logical negation operator defined above are also predefined.

*Note*: The prefix logical negation and postfix null-forgiving operators ([§12.8.9](expressions.md#1289-null-forgiving-expressions)), while represented by the same lexical token (`!`), are distinct. *end note*

### 12.9.5 Bitwise complement operator

For an operation of the form `~x`, unary operator overload resolution ([§12.4.4](expressions.md#1244-unary-operator-overload-resolution)) is applied to select a specific operator implementation. The operand is converted to the parameter type of the selected operator, and the type of the result is the return type of the operator. The predefined bitwise complement operators are:

```csharp
int operator ~(int x);
uint operator ~(uint x);
nint operator ~(nint x);
nuint operator ~(nuint x);
long operator ~(long x);
ulong operator ~(ulong x);
```

For each of these operators, the result of the operation is the bitwise complement of `x`.

Every enumeration type `E` implicitly provides the following bitwise complement operator:

```csharp
E operator ~(E x);
```

The result of evaluating `~x`, where `X` is an expression of an enumeration type `E` with an underlying type `U`, is exactly the same as evaluating `(E)(~(U)x)`, except that the conversion to `E` is always performed as if in an `unchecked` context ([§12.8.21](expressions.md#12821-the-checked-and-unchecked-operators)).

Lifted ([§12.4.9](expressions.md#1249-lifted-operators)) forms of the unlifted predefined bitwise complement operators defined above are also predefined.

### 12.9.6 Index from-end operator

The unary `^` operator is called the ***index from-end operator*** (which is colloquially referred to as the *hat operator*). This operator is not overloadable ([§12.4.3](expressions.md#1243-operator-overloading)) and there is a single predefined operator:

```csharp
Index operator ^(int x);
```

The result of an operation of the form `^x` is a from-end `Index` ([§18.2](ranges.md#182-the-index-type)) value equivalent to the result of the expression:

```csharp
new Index(x, true)
```

As with the other *unary_expression*s the operand may have a compile-time type of `dynamic` ([§12.9.1](expressions.md#1291-general)) and be dynamically bound ([§12.3.3](expressions.md#1233-dynamic-binding)). The compile-time type of the result is always `Index`.

A lifted ([§12.4.9](expressions.md#1249-lifted-operators)) form of the index from-end operator is also predefined.

### 12.9.7 Prefix increment and decrement operators

```ANTLR
pre_increment_expression
    : '++' unary_expression
    ;

pre_decrement_expression
    : '--' unary_expression
    ;
```

Instance extension operators are selected by extension operator lookup ([§15.14.6](classes.md#15146-extension-operators)) and use the binding and evaluation rules for the corresponding ordinary instance operator, invoking the implementation method instead.

The operand of a prefix increment or decrement operation shall be an expression classified as a variable, a property access, or an indexer access.

If the operand has compile-time type `dynamic`, the operation is dynamically bound ([§12.3.3](expressions.md#1233-dynamic-binding)) and has compile-time type `dynamic`. The following rules are applied at run-time using the run-time type of the operand.

For a statically bound operation `«op» x`, instance increment operator overload resolution ([§12.4.4.2](expressions.md#12442-instance-increment-operator-overload-resolution)) is attempted when `x` is classified as a variable. If an instance operator is selected, the operation is evaluated as specified in [§12.4.5](expressions.md#1245-evaluation-of-instance-increment-and-compound-assignment-operators).

The remaining rules of this subclause apply when instance resolution was not attempted or yielded no result without a binding-time error. In this case the result is a value of the same type as the operand.

If the operand of a prefix increment or decrement operation is a property or indexer access, the property or indexer shall have both a get and a set or init accessor. If this is not the case, a binding-time error occurs.

Unary operator overload resolution ([§12.4.4](expressions.md#1244-unary-operator-overload-resolution)) is applied to select a specific operator implementation. Predefined `++` and `--` operators exist for the following types: `sbyte`, `byte`, `short`, `ushort`, `int`, `uint`, `nint`, `nuint`, `long`, `ulong`, `char`, `float`, `double`, `decimal`, and any enum type. The predefined `++` operators return the value produced by adding `1` to the operand, and the predefined `--` operators return the value produced by subtracting `1` from the operand. In a `checked` context, if the result of this addition or subtraction is outside the range of the result type and the result type is an integral type or enum type, a `System.OverflowException` is thrown.

There shall be an implicit conversion from the return type of the selected unary operator to the type of the *unary_expression*, otherwise a compile-time error occurs.

The run-time processing of a prefix increment or decrement operation of the form `++x` or `--x` consists of the following steps:

- If `x` is classified as a variable:
  - `x` is evaluated to produce the variable.
  - The value of `x` is converted to the operand type of the selected operator and the operator is invoked with this value as its argument.
  - The value returned by the operator is converted to the type of `x`. The resulting value is stored in the location given by the evaluation of `x` and becomes the result of the operation.
- If `x` is classified as a property or indexer access:
  - The instance expression (if `x` is not `static`) and the argument list (if `x` is an indexer access) associated with `x` are evaluated, and the results are used in the subsequent get and set or init accessor invocations. This includes saving and reusing a constructed non-array parameter collection as specified in [§12.6.2.3](expressions.md#12623-run-time-evaluation-of-argument-lists).
  - The get accessor of `x` is invoked.
  - The value returned by the get accessor is converted to the operand type of the selected operator and operator is invoked with this value as its argument.
  - The value returned by the operator is converted to the type of `x`. The set or init accessor of `x` is invoked with this value as its value argument.
  - This value also becomes the result of the operation.

The `++` and `--` operators also support postfix notation ([§12.8.17](expressions.md#12817-postfix-increment-and-decrement-operators)). When both operations use static or predefined operators, the result of `x++` or `x--` is the value of `x` before the operation, whereas the result of `++x` or `--x` is the value of `x` after the operation. In either case, `x` itself has the same value after the operation.

An operator `++` or operator `--` implementation can be invoked using either postfix or prefix notation. It is not possible to have separate operator implementations for the two notations.

Lifted ([§12.4.9](expressions.md#1249-lifted-operators)) forms of the unlifted predefined prefix increment and decrement operators defined above are also predefined.

### 12.9.8 Cast expressions

A *cast_expression* is used to convert explicitly an expression to a given type.

```ANTLR
cast_expression
    : '(' type ')' unary_expression
    ;
```

A *cast_expression* of the form `(T)E`, where `T` is a type and `E` is a *unary_expression*, performs an explicit conversion ([§10.3](conversions.md#103-explicit-conversions)) of the value of `E` to type `T`. In the presence of a conditional expression conversion ([§10.2.20](conversions.md#10220-implicit-conditional-expression-conversions)) there may be more than one possible conversion from `E` to `T`, in which case, the conditional expression conversion shall only be used as a last resort. If no explicit conversion exists from `E` to `T`, a binding-time error occurs. Otherwise, the result is the value produced by the explicit conversion. The result is always classified as a value, even if `E` denotes a variable.

The grammar for a *cast_expression* leads to certain syntactic ambiguities.

> *Example*: The expression `(x)–y` could either be interpreted as a *cast_expression* (a cast of `–y` to type `x`) or as an *additive_expression* combined with a *parenthesized_expression* (which computes the value `x – y`). *end example*

To resolve *cast_expression* ambiguities, the following rule exists: A sequence of one or more tokens ([§6.4](lexical-structure.md#64-tokens)) enclosed in parentheses is considered the start of a *cast_expression* only if at least one of the following are true:

- The sequence of tokens is correct grammar for a type, but not for an expression.
- The sequence of tokens is correct grammar for a type, and the token immediately following the closing parentheses is the token “`~`”, the token “`!`”, the token “`(`”, an identifier ([§6.4.3](lexical-structure.md#643-identifiers)), a literal ([§6.4.5](lexical-structure.md#645-literals)), or any keyword ([§6.4.4](lexical-structure.md#644-keywords)) except `as` and `is`.

The term “correct grammar” above means only that the sequence of tokens shall conform to the particular grammatical production. It specifically does not consider the actual meaning of any constituent identifiers.

> *Example*: If `x` and `y` are identifiers, then `x.y` is correct grammar for a type, even if `x.y` does not actually denote a type. *end example*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Note*: From the disambiguation rule, it follows that, if `x` and `y` are identifiers, `(x)y`, `(x)(y)`, and `(x)(-y)` are *cast_expression*s, but `(x)-y` is not, even if `x` identifies a type. However, if `x` is a keyword that identifies a predefined type (such as `int`), then all four forms are *cast_expression*s (because such a keyword could not possibly be an expression by itself). *end note*

### 12.9.9 Await expressions

#### 12.9.9.1 General

The `await` operator is used to suspend evaluation of the enclosing async function until the asynchronous operation represented by the operand has completed.

```ANTLR
await_expression
    : 'await' unary_expression
    ;
```

An *await_expression* is only allowed in the body of an async function ([§15.15](classes.md#1515-async-functions)). Within the nearest enclosing async function, an *await_expression* shall not occur in these places:

- Inside a nested (non-async) anonymous function
- Inside the block of a *lock_statement*
- In an anonymous function conversion to an expression tree type ([§10.7.3](conversions.md#1073-evaluation-of-lambda-expression-conversions-to-expression-tree-types))
- In an unsafe context

> *Note*: An *await_expression* cannot occur in most places within a *query_expression*, because those are syntactically transformed to use non-async lambda expressions. *end note*

Inside an async function, `await` shall not be used as an *available_identifier* although the verbatim identifier `@await` may be used. There is therefore no syntactic ambiguity between *await_expression*s and various expressions involving identifiers. Outside of async functions, `await` acts as a normal identifier.

The operand of an *await_expression* is called the ***task***. It represents an asynchronous operation that might or might not be complete at the time the *await_expression* is evaluated. The purpose of the `await` operator is to suspend execution of the enclosing async function until the awaited task is complete, and then obtain its outcome.

#### 12.9.9.2 Awaitable expressions

The task of an *await_expression* is required to be ***awaitable***. An expression `t` is awaitable if one of the following holds:

- `t` is of compile-time type `dynamic`
- `t` has an accessible instance or extension method called `GetAwaiter` with no parameters and no type parameters, and a return type `A` for which all of the following hold:
  - `A` implements the interface `System.Runtime.CompilerServices.INotifyCompletion` (hereafter known as `INotifyCompletion` for brevity)
  - `A` has an accessible, readable instance property `IsCompleted` of type `bool`
  - `A` has an accessible instance method `GetResult` with no parameters and no type parameters

The purpose of the `GetAwaiter` method is to obtain an ***awaiter*** for the task. The type `A` is called the ***awaiter type*** for the await expression.

The purpose of the `IsCompleted` property is to determine if the task is already complete. If so, there is no need to suspend evaluation.

The purpose of the `INotifyCompletion.OnCompleted` method is to sign up a “continuation” to the task; i.e., a delegate (of type `System.Action`) that will be invoked once the task is complete.

The purpose of the `GetResult` method is to obtain the outcome of the task once it is complete. This outcome may be successful completion, possibly with a result value, or it may be an exception which is thrown by the `GetResult` method.

#### 12.9.9.3 Classification of await expressions

The expression `await t` is classified the same way as the expression `(t).GetAwaiter().GetResult()`. Thus, if the return type of `GetResult` is `void`, the *await_expression* is classified as nothing. If it has a non-`void` return type `T`, the *await_expression* is classified as a value of type `T`.

#### 12.9.9.4 Run-time evaluation of await expressions

At run-time, the expression `await t` is evaluated as follows:

- An awaiter `a` is obtained by evaluating the expression `(t).GetAwaiter()`.
- A `bool` `b` is obtained by evaluating the expression `(a).IsCompleted`.
- If `b` is `false` then evaluation depends on whether `a` implements the interface `System.Runtime.CompilerServices.ICriticalNotifyCompletion` (hereafter known as `ICriticalNotifyCompletion` for brevity). This check is done at binding time; i.e., at run-time if `a` has the compile-time type `dynamic`, and at compile-time otherwise. Let `r` denote the resumption delegate ([§15.15](classes.md#1515-async-functions)):
  - If `a` does not implement `ICriticalNotifyCompletion`, then the expression
    `((a) as INotifyCompletion).OnCompleted(r)` is evaluated.
  - If `a` does implement `ICriticalNotifyCompletion`, then the expression
    `((a) as ICriticalNotifyCompletion).UnsafeOnCompleted(r)` is evaluated.
  - Evaluation is then suspended, and control is returned to the current caller of the async function.
- Either immediately after (if `b` was `true`), or upon later invocation of the resumption delegate (if `b` was `false`), the expression `(a).GetResult()` is evaluated. If it returns a value, that value is the result of the *await_expression*. Otherwise, the result is nothing.

An awaiter’s implementation of the interface methods `INotifyCompletion.OnCompleted` and `ICriticalNotifyCompletion.UnsafeOnCompleted` should cause the delegate `r` to be invoked at most once. Otherwise, the behavior of the enclosing async function is undefined.

## 12.10 With expressions

A *with_expression* allows for ***non-destructive mutation*** by making a copy of an existing value or object, optionally with specified properties and fields modified.

```ANTLR
with_expression
    : switch_expression
    | switch_expression 'with' '{' member_initializer_list? '}'
    ;
```

A *with_expression* is not permitted as a statement.

The receiver is the *switch_expression* preceding `with`. Its compile-time type shall be one of the following:

- A record class type, or a type parameter whose effective base class ([§15.2.5](classes.md#1525-type-parameter-constraints)) is a record class type.
- An anonymous type ([§12.8.18.3](expressions.md#128183-anonymous-object-creation-expressions)).
- A value type other than `void`, or a type parameter constrained to be a value type.

Each *identifier* in the *member_initializer_list* shall name an accessible instance field or property of the receiver’s type. If ordinary member lookup finds no match, extension member lookup ([§15.14.3](classes.md#15143-extension-member-lookup)) is performed with the copied receiver as the receiver; the result shall be an instance property. A member shall not be initialized more than once.

For a receiver other than an anonymous type, each member initializer is subject to the same rules as an assignment to the corresponding member of a variable of the receiver’s type. A property assignment requires an accessible `set` or `init` accessor, but does not require a `get` accessor. An `init` accessor is permitted in this context ([§15.7.3](classes.md#1573-accessors)); the usual accessibility and readonly-field restrictions apply.

A member initializer specifying `ref` followed by a *variable_reference* is processed as a ref assignment to a ref field of the copy, as specified for object initializers ([§12.8.18.2.2](expressions.md#1281822-object-initializers)).

For a ref struct receiver, the safe-context of the result is determined by [§16.8.15.9](structs.md#168159-object-initializer-safe-context), using the safe-context of the receiver in place of that of a constructor invocation.

For an anonymous-type receiver, each initializer shall specify an expression implicitly convertible to the type of the named property. The absence of a setter on that property does not prevent its initialization by a *with_expression*.

The type of the result is the compile-time type of the receiver. At run time, the receiver is evaluated once, before any member initializer expressions. Subsequent evaluation depends on its compile-time type:

- For a record class type, or a type parameter whose effective base class is a record class type, the receiver’s clone method ([§15.17.4.4](classes.md#151744-copy-and-clone-members)) is invoked, and its result is converted to the receiver’s type. Each *member_initializer* is then processed as an assignment to a field or property of that result, in lexical order.
- For a value type, or a type parameter constrained to be a value type, the receiver’s value is copied. Each *member_initializer* is then processed as an assignment to a field or property of that copy, in lexical order. No record-class clone method is invoked.
- For an anonymous type, the member initializer expressions are evaluated in lexical order and their converted values are retained. A new instance of the same anonymous type is constructed with those values for the named properties and the values from the evaluated receiver for every remaining property. Its read-only properties are initialized by construction, not by subsequent assignments.

If *member_initializer_list* is omitted, no member assignments or replacements are performed after the applicable copying operation.

> *Example*:
>
> <!-- Example: {template:"standalone-console", name:"WithExpression"} -->
> ```csharp
> Person person1 = new("Mary", "Smith") { Age = 35 };    // create an immutable record
> Person person2 = person1 with { FirstName = "Jane" };  // copy with FirstName changed
> person2 = person1 with { Age = 40 };                   // copy with Age changed
> person2 = person1 with { };                            // copy with no changes
>
> public record Person(string FirstName, string LastName)
> {
>     public int Age { get; init; }
> }
> ```
>
> *end example*
>
> *Example*: Assignment to a setter-only property does not require reading that property. Anonymous-type copying preserves unmodified properties:
>
> <!-- Example: {template:"standalone-console", name:"WithValueAndAnonymous", expectedOutput:["1/5","123/10/2/30"]} -->
> ```csharp
> var original = new S { X = 1 };
> var changed = original with { X = 5 };
> Console.WriteLine($"{original.Value}/{changed.Value}");
>
> int sequence = 0;
> T Mark<T>(T value)
> {
>     Console.Write(++sequence);
>     return value;
> }
> var source = new { A = 1, B = 2, C = 3 };
> var copy = Mark(source) with { C = Mark(30), A = Mark(10) };
> Console.WriteLine($"/{copy.A}/{copy.B}/{copy.C}");
>
> struct S
> {
>     public int Value;
>     public int X { set { Value = value; } }
> }
> ```
>
> The receiver is evaluated before `Mark(30)` and `Mark(10)`, even though the property order in the anonymous type is `A`, `B`, `C`. *end example*

## 12.11 Range operator

The `..` operator is called the *range* operator.

```ANTLR
range_expression
    : unary_expression
    | unary_expression? '..' unary_expression?
    ;
```

The predefined range operator is:

```csharp
Range operator ..(Index x, Index y);
```

The range operator is not overloadable ([§12.4.3](expressions.md#1243-operator-overloading)).

All range expressions are treated as having the form `x..y`, where:

- `x` is the left operand if present, otherwise the expression `0`; and
- `y` is the right operand if present, otherwise the expression `^0`.

The result of the operation is a `Range` ([§18.3](ranges.md#183-the-range-type)) value equivalent to the result of the expression:

```csharp
new Range(x, y)
```

If either or both operands in a range expression have the compile-time type `dynamic`, then the expression is dynamically bound ([§12.3.3](expressions.md#1233-dynamic-binding)). The compile-time type of the result is always `Range`.

A lifted ([§12.4.9](expressions.md#1249-lifted-operators)) form of the range operator is also predefined.

The range operator is non-associative ([§12.4.2](expressions.md#1242-operator-precedence-and-associativity)).

## 12.12 Switch expression

A *switch_expression* provides `switch`-like semantics in an expression context.

```ANTLR
switch_expression
    : range_expression
    | switch_expression 'switch' '{' switch_expression_arms? '}'
    ;

switch_expression_arms
    : switch_expression_arm (',' switch_expression_arm)* ','?
    ;

switch_expression_arm
    : pattern case_guard? '=>' switch_expression_arm_expression
    ;

switch_expression_arm_expression
    : expression
    ;
```

The type of a *switch_expression* is the best common type [§12.6.3.17](expressions.md#126317-finding-the-best-common-type-of-a-set-of-expressions)) of the *switch_expression_arm_expression*s of the *switch_expression_arm*s, if such a type exists, and if each *switch_expression_arm_expression* can be implicitly converted to that type. Otherwise, the *switch_expression* has no type, but may still be subject to *switch expression conversions* ([§10.2.18](conversions.md#10218-switch-expression-conversion)).
<!-- The best common type is the “natural type” when we add natural types for lambda expressions and other typeless expressions -->

It is an error if the pattern of any *switch_expression_arm* is *subsumed* by ([§11.1](patterns.md#111-general)) the set of patterns of earlier *unguarded* ([§13.8.3](statements.md#1383-the-switch-statement)) *switch_expression_arm*s of the switch expression.

A switch expression is *exhaustive* if every value of its input is handled by at least one arm of the switch expression. A warning may be issued if a switch expression is not exhaustive.

At runtime, the result of the *switch_expression* is the value of the *expression* of the first *switch_expression_arm* for which the expression on the left-hand-side of the *switch_expression* matches the *switch_expression_arm*’s pattern, and for which the *case_guard* of the *switch_expression_arm*, if present, evaluates to `true`. If there is no such *switch_expression_arm*, the *switch_expression* throws an instance of the exception `System.Runtime.CompilerServices.SwitchExpressionException`.

> *Note*: A corollary of the above is that a *switch_expression* with no *switch_expression_arms* will produce a compile time warning, and if evaluated at runtime will always throw an exception. *end note*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Example*: The following converts values of an enum representing visual directions on an online map to the corresponding cardinal directions:
>
> <!-- Example: {template:"code-in-class-lib", name:"SwitchExpression1", ignoredWarnings:["CS8321"]} -->
> ```csharp
> static Orientation ToOrientation(Direction direction) => direction switch
> {
>     Direction.Up    => Orientation.North,
>     Direction.Right => Orientation.East,
>     Direction.Down  => Orientation.South,
>     Direction.Left  => Orientation.West,
>     _ => throw new ArgumentOutOfRangeException(direction.ToString()),
> };
>
> public enum Direction
> {
>     Up,
>     Down,
>     Right,
>     Left
> }
>
> public enum Orientation
> {
>     North,
>     South,
>     East,
>     West
> }
> ```
>
> *end example*

## 12.13 Arithmetic operators

### 12.13.1 General

The `*`, `/`, `%`, `+`, and `-` operators are called the arithmetic operators.

```ANTLR
multiplicative_expression
    : switch_expression
    | multiplicative_expression '*' switch_expression
    | multiplicative_expression '/' switch_expression
    | multiplicative_expression '%' switch_expression
    ;

additive_expression
    : multiplicative_expression
    | additive_expression '+' multiplicative_expression
    | additive_expression '-' multiplicative_expression
    ;
```

If an operand of an arithmetic operator has the compile-time type `dynamic`, then the expression is dynamically bound ([§12.3.3](expressions.md#1233-dynamic-binding)). In this case, the compile-time type of the expression is `dynamic`, and the resolution described below will take place at run-time using the run-time type of those operands that have the compile-time type `dynamic`.

### 12.13.2 Multiplication operator

For an operation of the form `x * y`, binary operator overload resolution ([§12.4.6](expressions.md#1246-binary-operator-overload-resolution)) is applied to select a specific operator implementation. The operands are converted to the parameter types of the selected operator, and the type of the result is the return type of the operator.

The predefined multiplication operators are listed below. The operators all compute the product of `x` and `y`.

- Integer multiplication:

  ```csharp
  int operator *(int x, int y);
  uint operator *(uint x, uint y);
  nint operator *(nint x, nint y);
  nuint operator *(nuint x, nuint y);
  long operator *(long x, long y);
  ulong operator *(ulong x, ulong y);
  ```

  In a `checked` context, if the product is outside the range of the result type, a `System.OverflowException` is thrown. In an `unchecked` context, overflows are not reported and any significant high-order bits outside the range of the result type are discarded.
- Floating-point multiplication:

  ```csharp
  float operator *(float x, float y);
  double operator *(double x, double y);
  ```

  The product is computed according to the rules of IEC 60559 arithmetic. The following table lists the results of all possible combinations of nonzero finite values, zeros, infinities, and NaNs. In the table, `x` and `y` are positive finite values. `z` is the result of `x * y`, rounded to the nearest representable value. If the magnitude of the result is too large for the destination type, `z` is infinity. Because of rounding, `z` may be zero even though neither `x` nor `y` is zero.

  |           | **`+y`** | **`-y`** | **`+0`** | **`-0`** | **`+∞`** | **`-∞`** | **`NaN`** |
  | :-------- | :------: | :------: | :------: | :------: | :------: | :------: | :-------: |
  | **`+x`**  |   `+z`   |   `-z`   |   `+0`   |   `-0`   |   `+∞`   |   `-∞`   |   `NaN`   |
  | **`-x`**  |   `-z`   |   `+z`   |   `-0`   |   `+0`   |   `-∞`   |   `+∞`   |   `NaN`   |
  | **`+0`**  |   `+0`   |   `-0`   |   `+0`   |   `-0`   |   `NaN`  |   `NaN`  |   `NaN`   |
  | **`-0`**  |   `-0`   |   `+0`   |   `-0`   |   `+0`   |   `NaN`  |   `NaN`  |   `NaN`   |
  | **`+∞`**  |   `+∞`   |   `-∞`   |   `NaN`  |   `NaN`  |   `+∞`   |   `-∞`   |   `NaN`   |
  | **`-∞`**  |   `-∞`   |   `+∞`   |   `NaN`  |   `NaN`  |   `-∞`   |   `+∞`   |   `NaN`   |
  | **`NaN`** |   `NaN`  |   `NaN`  |   `NaN`  |   `NaN`  |   `NaN`  |   `NaN`  |   `NaN`   |

  (Except where otherwise noted, in the floating-point tables in [§12.13.2](expressions.md#12132-multiplication-operator)–[§12.13.6](expressions.md#12136-subtraction-operator) the use of “`+`” means the value is positive; the use of “`-`” means the value is negative; and the lack of a sign means the value may be positive or negative or has no sign (NaN).)
- Decimal multiplication:

  ```csharp
  decimal operator *(decimal x, decimal y);
  ```

  If the magnitude of the resulting value is too large to represent in the decimal format, a `System.OverflowException` is thrown. Because of rounding, the result may be zero even though neither operand is zero. The scale of the result, before any rounding, is the sum of the scales of the two operands.
  Decimal multiplication is equivalent to using the multiplication operator of type `System.Decimal`.

Lifted ([§12.4.9](expressions.md#1249-lifted-operators)) forms of the unlifted predefined multiplication operators defined above are also predefined.

### 12.13.3 Division operator

For an operation of the form `x / y`, binary operator overload resolution ([§12.4.6](expressions.md#1246-binary-operator-overload-resolution)) is applied to select a specific operator implementation. The operands are converted to the parameter types of the selected operator, and the type of the result is the return type of the operator.

The predefined division operators are listed below. The operators all compute the quotient of `x` and `y`.

- Integer division:

  ```csharp
  int operator /(int x, int y);
  uint operator /(uint x, uint y);
  nint operator /(nint x, nint y);
  nuint operator /(nuint x, nuint y);
  long operator /(long x, long y);
  ulong operator /(ulong x, ulong y);
  ```

  If the value of the right operand is zero, a `System.DivideByZeroException` is thrown.

  The division rounds the result towards zero. Thus the absolute value of the result is the largest possible integer that is less than or equal to the absolute value of the quotient of the two operands. The result is zero or positive when the two operands have the same sign and zero or negative when the two operands have opposite signs.

  If the left operand is the smallest representable `int`, `nint`, or `long` value and the right operand is `–1`, an overflow occurs. In a `checked` context, this causes a `System.ArithmeticException` (or a subclass thereof) to be thrown. In an `unchecked` context, it is implementation-defined as to whether a `System.ArithmeticException` (or a subclass thereof) is thrown or the overflow goes unreported with the resulting value being that of the left operand.
- Floating-point division:

  ```csharp
  float operator /(float x, float y);
  double operator /(double x, double y);
  ```

  The quotient is computed according to the rules of IEC 60559 arithmetic. The following table lists the results of all possible combinations of nonzero finite values, zeros, infinities, and NaNs. In the table, `x` and `y` are positive finite values. `z` is the result of `x / y`, rounded to the nearest representable value.

  |           | **`+y`** | **`-y`** | **`+0`** | **`-0`** | **`+∞`** | **`-∞`** | **`NaN`** |
  | :-------- | :------: | :------: | :------: | :------: | :------: | :------: | :-------: |
  | **`+x`**  |   `+z`   |   `-z`   |   `+∞`   |   `-∞`   |   `+0`   |   `-0`   |   `NaN`   |
  | **`-x`**  |   `-z`   |   `+z`   |   `-∞`   |   `+∞`   |   `-0`   |   `+0`   |   `NaN`   |
  | **`+0`**  |   `+0`   |   `-0`   |   `NaN`  |   `NaN`  |   `+0`   |   `-0`   |   `NaN`   |
  | **`-0`**  |   `-0`   |   `+0`   |   `NaN`  |   `NaN`  |   `-0`   |   `+0`   |   `NaN`   |
  | **`+∞`**  |   `+∞`   |   `-∞`   |   `+∞`   |   `-∞`   |   `NaN`  |   `NaN`  |   `NaN`   |
  | **`-∞`**  |   `-∞`   |   `+∞`   |   `-∞`   |   `+∞`   |   `NaN`  |   `NaN`  |   `NaN`   |
  | **`NaN`** |   `NaN`  |   `NaN`  |   `NaN`  |   `NaN`  |   `NaN`  |   `NaN`  |   `NaN`   |

- Decimal division:

  ```csharp
  decimal operator /(decimal x, decimal y);
  ```

  If the value of the right operand is zero, a `System.DivideByZeroException` is thrown. If the magnitude of the resulting value is too large to represent in the decimal format, a `System.OverflowException` is thrown. Because of rounding, the result may be zero even though the first operand is not zero. The scale of the result, before any rounding, is the closest scale to the preferred scale that will preserve a result equal to the exact result. The preferred scale is the scale of `x` less the scale of `y`.

  Decimal division is equivalent to using the division operator of type `System.Decimal`.

Lifted ([§12.4.9](expressions.md#1249-lifted-operators)) forms of the unlifted predefined division operators defined above are also predefined.

### 12.13.4 Remainder operator

For an operation of the form `x % y`, binary operator overload resolution ([§12.4.6](expressions.md#1246-binary-operator-overload-resolution)) is applied to select a specific operator implementation. The operands are converted to the parameter types of the selected operator, and the type of the result is the return type of the operator.

The predefined remainder operators are listed below. The operators all compute the remainder of the division between `x` and `y`.

- Integer remainder:

  ```csharp
  int operator %(int x, int y);
  uint operator %(uint x, uint y);
  nint operator %(nint x, nint y);
  nuint operator %(nuint x, nuint y);
  long operator %(long x, long y);
  ulong operator %(ulong x, ulong y);
  ```

  The result of `x % y` is the value produced by `x – (x / y) * y`. If `y` is zero, a `System.DivideByZeroException` is thrown.

  If the left operand is the smallest `int`, `nint`, or `long` value and the right operand is `–1`, a `System.OverflowException` is thrown if and only if `x / y` would throw an exception.
- Floating-point remainder:

  ```csharp
  float operator %(float x, float y);
  double operator %(double x, double y);
  ```

  The following table lists the results of all possible combinations of nonzero finite values, zeros, infinities, and NaNs. In the table, `x` and `y` are positive finite values. `z` is the result of `x % y` and is computed as `x – n * y`, where n is the largest possible integer that is less than or equal to `x / y`. This method of computing the remainder is analogous to that used for integer operands, but differs from the IEC 60559 definition (in which `n` is the integer closest to `x / y`).

  |           | **`+y`** | **`-y`** | **`+0`** | **`-0`** | **`+∞`** | **`-∞`** | **`NaN`** |
  | :-------- | :------: | :------: | :------: | :------: | :------: | :------: | :-------: |
  | **`+x`**  |   `+z`   |   `+z`   |   `NaN`  |   `NaN`  |   `+x`   |   `+x`   |   `NaN`   |
  | **`-x`**  |   `-z`   |   `-z`   |   `NaN`  |   `NaN`  |   `-x`   |   `-x`   |   `NaN`   |
  | **`+0`**  |   `+0`   |   `+0`   |   `NaN`  |   `NaN`  |   `+0`   |   `+0`   |   `NaN`   |
  | **`-0`**  |   `-0`   |   `-0`   |   `NaN`  |   `NaN`  |   `-0`   |   `-0`   |   `NaN`   |
  | **`+∞`**  |   `NaN`  |   `NaN`  |   `NaN`  |   `NaN`  |   `NaN`  |   `NaN`  |   `NaN`   |
  | **`-∞`**  |   `NaN`  |   `NaN`  |   `NaN`  |   `NaN`  |   `NaN`  |   `NaN`  |   `NaN`   |
  | **`NaN`** |   `NaN`  |   `NaN`  |   `NaN`  |   `NaN`  |   `NaN`  |   `NaN`  |   `NaN`   |

- Decimal remainder:

  ```csharp
  decimal operator %(decimal x, decimal y);
  ```

  If the value of the right operand is zero, a `System.DivideByZeroException` is thrown. It is implementation-defined when a `System.ArithmeticException` (or a subclass thereof) is thrown. A conforming implementation shall not throw an exception for `x % y` in any case where `x / y` does not throw an exception. The scale of the result, before any rounding, is the larger of the scales of the two operands, and the sign of the result, if non-zero, is the same as that of `x`.

  Decimal remainder is equivalent to using the remainder operator of type `System.Decimal`.
  > *Note*: These rules ensure that for all types, the result never has the opposite sign of the left operand. *end note*

Lifted ([§12.4.9](expressions.md#1249-lifted-operators)) forms of the unlifted predefined remainder operators defined above are also predefined.

### 12.13.5 Addition operator

For an operation of the form `x + y`, binary operator overload resolution ([§12.4.6](expressions.md#1246-binary-operator-overload-resolution)) is applied to select a specific operator implementation. The operands are converted to the parameter types of the selected operator, and the type of the result is the return type of the operator.

The predefined addition operators are listed below. For numeric and enumeration types, the predefined addition operators compute the sum of the two operands. When one or both operands are of type `string`, the predefined addition operators concatenate the string representation of the operands. When both operands are of type `ReadOnlySpan<byte>` and both are semantically UTF-8 byte representations, the predefined addition operator concatenates the bytes of the operands.

- Integer addition:

  ```csharp
  int operator +(int x, int y);
  uint operator +(uint x, uint y);
  nint operator +(nint x, nint y);
  nuint operator +(nuint x, nuint y);
  long operator +(long x, long y);
  ulong operator +(ulong x, ulong y);
  ```

  In a `checked` context, if the sum is outside the range of the result type, a `System.OverflowException` is thrown. In an `unchecked` context, overflows are not reported and any significant high-order bits outside the range of the result type are discarded.

- Floating-point addition:

  ```csharp
  float operator +(float x, float y);
  double operator +(double x, double y);
  ```

  The sum is computed according to the rules of IEC 60559 arithmetic. The following table lists the results of all possible combinations of nonzero finite values, zeros, infinities, and NaNs. In the table, `x` and `y` are nonzero finite values, and `z` is the result of `x + y`. If `x` and `y` have the same magnitude but opposite signs, `z` is positive zero. If `x + y` is too large to represent in the destination type, `z` is an infinity with the same sign as `x + y`.

  |           | **`y`** | **`+0`** | **`-0`** | **`+∞`** | **`-∞`** | **`NaN`** |
  | :-------- | :-----: | :------: | :------: | :------: | :------: | :-------: |
  | **`x`**   |   `z`   |   `x`    |   `x`    |   `+∞`   |   `-∞`   |   `NaN`   |
  | **`+0`**  |   `y`   |   `+0`   |   `+0`   |   `+∞`   |   `–∞`   |   `NaN`   |
  | **`-0`**  |   `y`   |   `+0`   |   `-0`   |   `+∞`   |   `-∞`   |   `NaN`   |
  | **`+∞`**  |   `+∞`  |   `+∞`   |   `+∞`   |   `+∞`   |   `NaN`  |   `NaN`   |
  | **`-∞`**  |   `-∞`  |   `-∞`   |   `-∞`   |   `NaN`  |   `-∞`   |   `NaN`   |
  | **`NaN`** |   `NaN` |   `NaN`  |   `NaN`  |   `NaN`  |   `NaN`  |   `NaN`   |

- Decimal addition:

  ```csharp
  decimal operator +(decimal x, decimal y);
  ```

  If the magnitude of the resulting value is too large to represent in the decimal format, a `System.OverflowException` is thrown. The scale of the result, before any rounding, is the larger of the scales of the two operands.

  Decimal addition is equivalent to using the addition operator of type `System.Decimal`.
- Enumeration addition. Every enumeration type implicitly provides the following predefined operators, where `E` is the enum type, and `U` is the underlying type of `E`:

  ```csharp
  E operator +(E x, U y);
  E operator +(U x, E y);
  ```

  At run-time these operators are evaluated exactly as `(E)((U)x + (U)y`).
- UTF-16 string concatenation:

  ```csharp
  string operator +(string x, string y);
  string operator +(string x, object y);
  string operator +(object x, string y);
  ```

  These overloads of the binary `+` operator perform concatenation of UTF-16 strings. If an operand is `null`, an empty UTF-16 string is substituted. Otherwise, any non-`string` operand that is not of a potentially ref-like type ([§8.5](types.md#85-type-parameters)) is converted to its UTF-16 string representation by invoking the virtual `ToString` method inherited from type `object`. If `ToString` returns `null`, an empty UTF-16 string is substituted.

  > *Example*:
  >
  > <!-- Example: {template:"standalone-console", name:"AdditionOperator", expectedOutput:["s = ><","i = 1","f = 1.23E+15","d = 2.900"]} -->
  > ```csharp
  > class Test
  > {
  >     static void Main()
  >     {
  >         string s = null;
  >         Console.WriteLine("s = >" + s + "<");  // Displays s = ><
  >
  >         int i = 1;
  >         Console.WriteLine("i = " + i);         // Displays i = 1
  >
  >         float f = 1.2300E+15F;
  >         Console.WriteLine("f = " + f);         // Displays f = 1.23E+15
  >
  >         decimal d = 2.900m;
  >         Console.WriteLine("d = " + d);         // Displays d = 2.900
  >    }
  > }
  > ```
  >
  > The output shown in the comments is the typical result on a US-English system. The precise output might depend on the regional settings of the execution environment. The string-concatenation operator itself behaves the same way in each case, but the `ToString` methods implicitly called during execution might be affected by regional settings.
  >
  > *end example*

  The result of the operator is a `string` that consists of the characters of the left operand followed by the characters of the right operand. The string concatenation operator never returns a `null` value. A `System.OutOfMemoryException` may be thrown if there is not enough memory available to allocate the resulting string.
- UTF-8 string concatenation:

  ```csharp
  ReadOnlySpan<byte> operator +(ReadOnlySpan<byte> x, ReadOnlySpan<byte> y);
  ```

  This overload of the binary `+` operator performs concatenation of UTF-8 string literals and the results of other applications of this operator (which is much more restrictive than UTF-16 string concatenation). It is applicable if and only if both operands are *semantically UTF-8 byte representations*. An operand is *semantically a UTF-8 byte representation* if it is a UTF-8 string literal, the result of an application of this operator, or a parenthesized expression whose enclosed expression is *semantically a UTF-8 byte representation*.

  The result of the operator is a `ReadOnlySpan<byte>` that consists of the bytes of the left operand followed by the bytes of the right operand. A null terminator (a byte with value zero) is placed immediately beyond the last byte in memory (and outside the length of the `ReadOnlySpan<byte>`). The result is itself *semantically a UTF-8 byte representation*, and so may be used as an operand to a further application of this operator.

  > *Example*:
  >
  > <!-- Example: {template:"standalone-console", name:"AdditionOperator2", expectedErrors:["CS9047","CS9047"]} -->
  > ```csharp
  > ReadOnlySpan<byte> sp1 = "ABC"u8 + "DEF"u8;             // OK
  > ReadOnlySpan<byte> sp2 = sp1 + "DEF"u8;                 // error
  > ReadOnlySpan<byte> sp3 = "ABC"u8 + "DEF"u8 + "123"u8;   // OK
  > ReadOnlySpan<byte> sp4 = "ABC"u8 + (ReadOnlySpan<byte>)stackalloc byte[]
  >   { (byte)'D', (byte)'E', (byte)'F', (byte)'\x0' };     // error
  > ```
  >
  > In the case of `sp1`, both operands are UTF-8 string literals. However, once `sp1` is initialized, that UTF-8 pedigree is no longer tracked. That is, `sp1` itself is not seen as being UTF-8 encoded. As such, it is not permitted to be an operand in the case of the initialization of `sp2`. In the initializer for `sp3`, the left pair of operands is evaluated, and as they are both UTF-8 string literals, the result is deemed to also be UTF-8 encoded, so it can further be used as the left operand of the right operator. In the case of `sp4`, while both operands are `ReadOnlySpan<byte>`s, only the left operand is UTF-8 encoded, even though the `Span<byte>` returned by `stackalloc` has the internal form of a UTF-8 string literal (that is, an array of bytes with a null-byte terminator). See [§6.4.5.6](lexical-structure.md#6456-string-literals). *end example*
- Delegate combination. Every delegate type implicitly provides the following predefined operator, where `D` is the delegate type:

  ```csharp
  D operator +(D x, D y);
  ```

  If the first operand is `null`, the result of the operation is the value of the second operand (even if that is also `null`). Otherwise, if the second operand is `null`, then the result of the operation is the value of the first operand. Otherwise, the result of the operation is a new delegate instance whose invocation list consists of the elements in the invocation list of the first operand, followed by the elements in the invocation list of the second operand. That is, the invocation list of the resulting delegate is the concatenation of the invocation lists of the two operands.

  > *Note*: For examples of delegate combination, see [§12.13.6](expressions.md#12136-subtraction-operator) and [§21.6](delegates.md#216-delegate-invocation). Since `System.Delegate` is not a delegate type, operator + is not defined for it. *end note*

Lifted ([§12.4.9](expressions.md#1249-lifted-operators)) forms of the unlifted predefined addition operators defined above are also predefined.

### 12.13.6 Subtraction operator

For an operation of the form `x – y`, binary operator overload resolution ([§12.4.6](expressions.md#1246-binary-operator-overload-resolution)) is applied to select a specific operator implementation. The operands are converted to the parameter types of the selected operator, and the type of the result is the return type of the operator.

The predefined subtraction operators are listed below. The operators all subtract `y` from `x`.

- Integer subtraction:

  ```csharp
  int operator -(int x, int y);
  uint operator -(uint x, uint y);
  nint operator -(nint x, nint y);
  nuint operator -(nuint x, nuint y);
  long operator -(long x, long y);
  ulong operator -(ulong x, ulong y);
  ```

  In a `checked` context, if the difference is outside the range of the result type, a `System.OverflowException` is thrown. In an `unchecked` context, overflows are not reported and any significant high-order bits outside the range of the result type are discarded.
- Floating-point subtraction:

  ```csharp
  float operator -(float x, float y);
  double operator -(double x, double y);
  ```

  The difference is computed according to the rules of IEC 60559 arithmetic. The following table lists the results of all possible combinations of nonzero finite values, zeros, infinities, and NaNs. In the table, `x` and `y` are nonzero finite values, and `z` is the result of `x – y`. If `x` and `y` are equal, `z` is positive zero. If `x – y` is too large to represent in the destination type, `z` is an infinity with the same sign as `x – y`.

  |           | **`y`** | **`+0`** | **`-0`** | **`+∞`** | **`-∞`** | **`NaN`** |
  | :-------- | :-----: | :------: | :------: | :------: | :------: | :-------: |
  | **`x`**   |   `z`   |   `x`    |    `x`   |   `-∞`   |   `+∞`   |   `NaN`   |
  | **`+0`**  |  `-y`   |  `+0`    |   `+0`   |   `-∞`   |   `+∞`   |   `NaN`   |
  | **`-0`**  |  `-y`   |  `-0`    |   `+0`   |   `-∞`   |   `+∞`   |   `NaN`   |
  | **`+∞`**  |  `+∞`   |  `+∞`    |   `+∞`   |   `NaN`  |   `+∞`   |   `NaN`   |
  | **`-∞`**  |  `-∞`   |  `-∞`    |   `-∞`   |   `-∞`   |   `NaN`  |   `NaN`   |
  | **`NaN`** |  `NaN`  |  `NaN`   |   `NaN`  |   `NaN`  |   `NaN`  |   `NaN`   |

  (In the above table, the `-y` entries denote the *negation* of `y`, not that the value is negative.)
- Decimal subtraction:

  ```csharp
  decimal operator -(decimal x, decimal y);
  ```

  If the magnitude of the resulting value is too large to represent in the decimal format, a `System.OverflowException` is thrown. The scale of the result, before any rounding, is the larger of the scales of the two operands.

  Decimal subtraction is equivalent to using the subtraction operator of type `System.Decimal`.

- Enumeration subtraction. Every enumeration type implicitly provides the following predefined operator, where `E` is the enum type, and `U` is the underlying type of `E`:

  ```csharp
  U operator -(E x, E y);
  ```

  This operator is evaluated exactly as `(U)((U)x – (U)y)`. In other words, the operator computes the difference between the ordinal values of `x` and `y`, and the type of the result is the underlying type of the enumeration.

  ```csharp
  E operator -(E x, U y);
  ```

  This operator is evaluated exactly as `(E)((U)x – y)`. In other words, the operator subtracts a value from the underlying type of the enumeration, yielding a value of the enumeration.

- Delegate removal. Every delegate type implicitly provides the following predefined operator, where `D` is the delegate type:

  ```csharp
  D operator -(D x, D y);
  ```

  The semantics are as follows:
  - If the first operand is `null`, the result of the operation is `null`.
  - Otherwise, if the second operand is `null`, then the result of the operation is the value of the first operand.
  - Otherwise, both operands represent non-empty invocation lists ([§21.2](delegates.md#212-delegate-declarations)).
    - If the lists compare equal, as determined by the delegate equality operator ([§12.15.9](expressions.md#12159-delegate-equality-operators)), the result of the operation is `null`.
    - Otherwise, the result of the operation is a new invocation list consisting of the first operand’s list with the second operand’s entries removed from it, provided the second operand’s list is a sublist of the first’s. (To determine sublist equality, corresponding entries are compared as for the delegate equality operator.) If the second operand’s list matches multiple sublists of contiguous entries in the first operand’s list, the last matching sublist of contiguous entries is removed.
    - Otherwise, the result of the operation is the value of the left operand.

  Neither of the operands’ lists (if any) is changed in the process.

  > *Example*:
  >
  > <!-- Example: {template:"standalone-console-without-using", name:"DelegateRemoval", replaceEllipsis:true} -->
  > ```csharp
  > delegate void D(int x);
  >
  > class C
  > {
  >     public static void M1(int i) { ... }
  >     public static void M2(int i) { ... }
  > }
  >
  > class Test
  > {
  >     static void Main()
  >     {
  >         D cd1 = new D(C.M1);
  >         D cd2 = new D(C.M2);
  >         D list = null;
  > 
  >         list = null - cd1;                             // null
  >         list = (cd1 + cd2 + cd2 + cd1) - null;         // M1 + M2 + M2 + M1
  >         list = (cd1 + cd2 + cd2 + cd1) - cd1;          // M1 + M2 + M2
  >         list = (cd1 + cd2 + cd2 + cd1) - (cd1 + cd2);  // M2 + M1
  >         list = (cd1 + cd2 + cd2 + cd1) - (cd2 + cd2);  // M1 + M1
  >         list = (cd1 + cd2 + cd2 + cd1) - (cd2 + cd1);  // M1 + M2
  >         list = (cd1 + cd2 + cd2 + cd1) - (cd1 + cd1);  // M1 + M2 + M2 + M1
  >         list = (cd1 + cd2 + cd2 + cd1) - (cd1 + cd2 + cd2 + cd1);  // null
  >     }
  > }
  > ```
  >
  > *end example*

Lifted ([§12.4.9](expressions.md#1249-lifted-operators)) forms of the unlifted predefined subtraction operators defined above are also predefined.

## 12.14 Shift operators

The `<<`, `>>`, and `>>>` operators are used to perform bit-shifting operations.

```ANTLR
shift_expression
    : additive_expression
    | shift_expression '<<' additive_expression
    | shift_expression right_shift additive_expression
    | shift_expression unsigned_right_shift additive_expression
    ;
```

If an operand of a *shift_expression* has the compile-time type `dynamic`, then the expression is dynamically bound ([§12.3.3](expressions.md#1233-dynamic-binding)). In this case, the compile-time type of the expression is `dynamic`, and the resolution described below will take place at run-time using the run-time type of those operands that have the compile-time type `dynamic`.

Dynamic binding uses values of type `enum System.Linq.Expressions.ExpressionType` to communicate binary operator kind to the runtime binder. As there is no enum member specifically representing an unsigned right shift operator, dynamic binding for `>>>` is not supported.

For an operation of the form `x << count`, `x >> count`, or `x >>> count`, binary operator overload resolution ([§12.4.6](expressions.md#1246-binary-operator-overload-resolution)) is applied to select a specific operator implementation. The operands are converted to the parameter types of the selected operator, and the type of the result is the return type of the operator.

When declaring an overloaded shift operator, the type of the first operand shall always be the class or struct containing the operator declaration.

The *unsigned_right_shift* operator (`>>>`) shall not be present in an expression tree.

> *Note*: The semantics of the predefined `>>>` operator on signed types cannot be accurately represented without adding conversions to an unsigned type and back. *end note*

The predefined shift operators are listed below.

- Shift left:

  ```csharp
  int operator <<(int x, int count);
  uint operator <<(uint x, int count);
  nint operator <<(nint x, int count);
  nuint operator <<(nuint x, int count);
  long operator <<(long x, int count);
  ulong operator <<(ulong x, int count);
  ```

  The `<<` operator shifts `x` left by a number of bits computed as described below.

  The high-order bits outside the range of the result type of `x` are discarded, the remaining bits are shifted left, and the low-order empty bit positions are set to zero.
- Shift right:

  ```csharp
  int operator >>(int x, int count);
  uint operator >>(uint x, int count);
  nint operator >>(nint x, int count);
  nuint operator >>(nuint x, int count);
  long operator >>(long x, int count);
  ulong operator >>(ulong x, int count);
  int operator >>>(int x, int count);
  uint operator >>>(uint x, int count);
  nint operator >>>(nint x, int count);
  nuint operator >>>(nuint x, int count);
  long operator >>>(long x, int count);
  ulong operator >>>(ulong x, int count);
  ```

  The `>>` operator shifts `x` right by a number of bits computed as described below.

  When `x` is of type `int`, `nint`, or `long`, the low-order bits of `x` are discarded, the remaining bits are shifted right, and the high-order empty bit positions are set to zero if `x` is non-negative and set to one if `x` is negative.

  When `x` is of type `uint`, `nuint`, or `ulong`, the low-order bits of `x` are discarded, the remaining bits are shifted right, and the high-order empty bit positions are set to zero.

  The `>>>` operator shifts `x` right by a number of bits computed as follows: The low-order bits of `x` are discarded, the remaining bits are shifted right, and the high-order empty bit positions are set to zero.

For the predefined operators, the number of bits to shift is computed as follows:

- When the type of `x` is `int` or `uint`, the shift count is given by the low-order five bits of `count`. In other words, the shift count is computed from `count & 0x1F`. This also applies when the type of `x` is `nint` or `nuint`, and those types have the same size and representation as `int` and `uint`, respectively.
- When the type of `x` is `long` or `ulong`, the shift count is given by the low-order six bits of `count`. In other words, the shift count is computed from `count & 0x3F`. This also applies when the type of `x` is `nint` or `nuint`, and those types have the same size and representation as `long` and `ulong`, respectively.

If the resulting shift count is zero, the shift operators simply return the value of `x`.

Shift operations never cause overflows and produce the same results in checked and unchecked contexts.

When the left operand of the `>>` operator is of a signed integral type, the operator performs an *arithmetic* shift right wherein the value of the most significant bit (the sign bit) of the operand is propagated to the high-order empty bit positions. When the left operand of the `>>` operator is of an unsigned integral type, the operator performs a *logical* shift right wherein high-order empty bit positions are always set to zero. To perform the opposite operation of that inferred from the operand type, explicit casts can be used.

> *Example*: If `x` is a variable of type `int`, the operation `unchecked ((int)((uint)x >> y))` performs a logical shift right of `x`. *end example*

Lifted ([§12.4.9](expressions.md#1249-lifted-operators)) forms of the unlifted predefined shift operators defined above are also predefined.

## 12.15 Relational and type-testing operators

### 12.15.1 General

The `==`, `!=`, `<`, `>`, `<=`, `>=`, `is`, and `as` operators are called the relational and type-testing operators.

```ANTLR
relational_expression
    : shift_expression
    | relational_expression '<' shift_expression
    | relational_expression '>' shift_expression
    | relational_expression '<=' shift_expression
    | relational_expression '>=' shift_expression
    | relational_expression 'is' type
    | relational_expression 'is' pattern
    | relational_expression 'as' type
    ;

equality_expression
    : relational_expression
    | equality_expression '==' relational_expression
    | equality_expression '!=' relational_expression
    ;
```

<!--
[TODO] PR#1428 recommended changing *pattern* on the RHS of 'is' above to restrict constant_pattern to relational_pattern to
avoid precedence issues, this was not done. This might be required for a certain compiler but ANTLR grammar semantics does the
right thing, maybe not obviously for some, and so no change was made – making the change in the grammar is effectively harmless
as it does not effect the resulting parse at all, but the prose gets messier. For C#9 this decision should be checked to be
still valid after the new pattern changes.
-->
The recognition of the *type* following `is` is subject to the type-recognition restriction in [§11.2.1](patterns.md#1121-general). When the same token sequence can be recognised both as “*relational_expression* `is` *type*” and as “*relational_expression* `is` *pattern*”, and *type* resolves to an accessible type, the “*relational_expression* `is` *type*” alternative shall be chosen.

The `is` operator is described in [§12.15.12](expressions.md#121512-the-is-operator) and the `as` operator is described in [§12.15.13](expressions.md#121513-the-as-operator).

The `==`, `!=`, `<`, `>`, `<=` and `>=` operators are ***comparison operators***.

If a *default_literal* ([§12.8.22](expressions.md#12822-default-value-expressions)) is used as an operand of a `<`, `>`, `<=`, or `>=` operator, a compile-time error occurs.
If a *default_literal* is used as both operands of a `==` or `!=` operator, a compile-time error occurs. If a *default_literal* is used as the left operand of the `is` or `as` operator, a compile-time error occurs.

If an operand of a comparison operator has the compile-time type `dynamic`, then the expression is dynamically bound ([§12.3.3](expressions.md#1233-dynamic-binding)). In this case the compile-time type of the expression is `dynamic`, and the resolution described below will take place at run-time using the run-time type of those operands that have the compile-time type `dynamic`.

For an operation of the form `x «op» y`, where «op» is a comparison operator, overload resolution ([§12.4.6](expressions.md#1246-binary-operator-overload-resolution)) is applied to select a specific operator implementation. The operands are converted to the parameter types of the selected operator, and the type of the result is the return type of the operator. If both operands of an *equality_expression* are the `null` literal, then overload resolution is not performed and the expression evaluates to a constant value of `true` or `false` according to whether the operator is `==` or `!=`.

The predefined comparison operators are described in the following subclauses. All predefined comparison operators return a result of type bool, as described in the following table.

|**Operation** | **Result**                                                       |
|------------- | -----------------------------------------------------------------|
|`x == y`      | `true` if `x` is equal to `y`, `false` otherwise                 |
|`x != y`      | `true` if `x` is not equal to `y`, `false` otherwise             |
|`x < y`       | `true` if `x` is less than `y`, `false` otherwise                |
|`x > y`       | `true` if `x` is greater than `y`, `false` otherwise             |
|`x <= y`      | `true` if `x` is less than or equal to `y`, `false` otherwise    |
|`x >= y`      | `true` if `x` is greater than or equal to `y`, `false` otherwise |

### 12.15.2 Integer comparison operators

The predefined integer comparison operators are:

```csharp
bool operator ==(int x, int y);
bool operator ==(uint x, uint y);
bool operator ==(nint x, nint y);
bool operator ==(nuint x, nuint y);
bool operator ==(long x, long y);
bool operator ==(ulong x, ulong y);

bool operator !=(int x, int y);
bool operator !=(uint x, uint y);
bool operator !=(nint x, nint y);
bool operator !=(nuint x, nuint y);
bool operator !=(long x, long y);
bool operator !=(ulong x, ulong y);

bool operator <(int x, int y);
bool operator <(uint x, uint y);
bool operator <(nint x, nint y);
bool operator <(nuint x, nuint y);
bool operator <(long x, long y);
bool operator <(ulong x, ulong y);

bool operator >(int x, int y);
bool operator >(uint x, uint y);
bool operator >(nint x, nint y);
bool operator >(nuint x, nuint y);
bool operator >(long x, long y);
bool operator >(ulong x, ulong y);

bool operator <=(int x, int y);
bool operator <=(uint x, uint y);
bool operator <=(nint x, nint y);
bool operator <=(nuint x, nuint y);
bool operator <=(long x, long y);
bool operator <=(ulong x, ulong y);

bool operator >=(int x, int y);
bool operator >=(uint x, uint y);
bool operator >=(nint x, nint y);
bool operator >=(nuint x, nuint y);
bool operator >=(long x, long y);
bool operator >=(ulong x, ulong y);
```

Each of these operators compares the numeric values of the two integer operands and returns a `bool` value that indicates whether the particular relation is `true` or `false`.

Lifted ([§12.4.9](expressions.md#1249-lifted-operators)) forms of the unlifted predefined integer comparison operators defined above are also predefined.

### 12.15.3 Floating-point comparison operators

The predefined floating-point comparison operators are:

```csharp
bool operator ==(float x, float y);
bool operator ==(double x, double y);

bool operator !=(float x, float y);
bool operator !=(double x, double y);

bool operator <(float x, float y);
bool operator <(double x, double y);

bool operator >(float x, float y);
bool operator >(double x, double y);

bool operator <=(float x, float y);
bool operator <=(double x, double y);

bool operator >=(float x, float y);
bool operator >=(double x, double y);
```

The operators compare the operands according to the rules of the IEC 60559 standard:

If either operand is NaN, the result is `false` for all operators except `!=`, for which the result is `true`. For any two operands, `x != y` always produces the same result as `!(x == y)`. However, when one or both operands are NaN, the `<`, `>`, `<=`, and `>=` operators do *not* produce the same results as the logical negation of the opposite operator.

> *Example*: If either of `x` and `y` is NaN, then `x < y` is `false`, but `!(x >= y)` is `true`. *end example*

When neither operand is NaN, the operators compare the values of the two floating-point operands with respect to the ordering

```csharp
-∞ < -max < ... < -min < -0.0 == +0.0 < +min < ... < +max < +∞
```

where `min` and `max` are the smallest and largest positive finite values that can be represented in the given floating-point format. Notable effects of this ordering are:

- Negative and positive zeros are considered equal.
- A negative infinity is considered less than all other values, but equal to another negative infinity.
- A positive infinity is considered greater than all other values, but equal to another positive infinity.

Lifted ([§12.4.9](expressions.md#1249-lifted-operators)) forms of the unlifted predefined floating-point comparison operators defined above are also predefined.

### 12.15.4 Decimal comparison operators

The predefined decimal comparison operators are:

```csharp
bool operator ==(decimal x, decimal y);
bool operator !=(decimal x, decimal y);
bool operator <(decimal x, decimal y);
bool operator >(decimal x, decimal y);
bool operator <=(decimal x, decimal y);
bool operator >=(decimal x, decimal y);
```

Each of these operators compares the numeric values of the two decimal operands and returns a `bool` value that indicates whether the particular relation is `true` or `false`. Each decimal comparison is equivalent to using the corresponding relational or equality operator of type `System.Decimal`.

Lifted ([§12.4.9](expressions.md#1249-lifted-operators)) forms of the unlifted predefined decimal comparison operators defined above are also predefined.

### 12.15.5 Boolean equality operators

The predefined Boolean equality operators are:

```csharp
bool operator ==(bool x, bool y);
bool operator !=(bool x, bool y);
```

The result of `==` is `true` if both `x` and `y` are `true` or if both `x` and `y` are `false`. Otherwise, the result is `false`.

The result of `!=` is `false` if both `x` and `y` are `true` or if both `x` and `y` are `false`. Otherwise, the result is `true`. When the operands are of type `bool`, the `!=` operator produces the same result as the `^` operator.

Lifted ([§12.4.9](expressions.md#1249-lifted-operators)) forms of the unlifted predefined Boolean equality operators defined above are also predefined.

### 12.15.6 Enumeration comparison operators

Every enumeration type implicitly provides the following predefined comparison operators

```csharp
bool operator ==(E x, E y);
bool operator !=(E x, E y);

bool operator <(E x, E y);
bool operator >(E x, E y);
bool operator <=(E x, E y);
bool operator >=(E x, E y);
```

The result of evaluating `x «op» y`, where x and y are expressions of an enumeration type `E` with an underlying type `U`, and «op» is one of the comparison operators, is exactly the same as evaluating `((U)x) «op» ((U)y)`. In other words, the enumeration type comparison operators simply compare the underlying integral values of the two operands.

Lifted ([§12.4.9](expressions.md#1249-lifted-operators)) forms of the unlifted predefined enumeration comparison operators defined above are also predefined.

### 12.15.7 Reference type equality operators

Every class type `C` implicitly provides the following predefined reference type equality operators:

``` csharp
bool operator ==(C x, C y);
bool operator !=(C x, C y);
```

unless predefined equality operators otherwise exist for `C` (for example, when `C` is `string` or `System.Delegate`).

If either operand is a record class operand, the other shall also be a record class operand.

The operators return the result of comparing the two references for equality or non-equality.

Except for record class operands, `operator ==` returns `true` if and only if `x` and `y` refer to the same instance or are both `null`, while `operator !=` returns `true` if and only if `operator ==` with the same operands would return `false`.

In the case of record class operands, `operator ==` returns `true` if and only if the values of all the corresponding instance fields in the two record classes and their base record classes are equal, or both references are `null`, while `operator !=` returns `true` if and only if `operator ==` with the same operands would return `false`.

In addition to normal applicability rules ([§12.6.4.2](expressions.md#12642-applicable-function-member)), the predefined reference type equality operators require one of the following in order to be applicable:

- Both operands are a value of a type known to be a *reference_type* or the literal `null`. Furthermore, an identity or explicit reference conversion ([§10.3.5](conversions.md#1035-explicit-reference-conversions)) exists from either operand to the type of the other operand.
- One operand is the literal `null`, and the other operand is a value of type `T` where `T` is a *type_parameter* that is not known to be a value type, and does not have the value type constraint.
  - If at runtime `T` is a non-nullable value type, the result of `==` is `false` and the result of `!=` is `true`.
  - If at runtime `T` is a nullable value type, the result is computed from the `HasValue` property of the operand, as described in ([§12.15.10](expressions.md#121510-equality-operators-between-nullable-value-types-and-the-null-literal)).
  - If at runtime `T` is a reference type, the result is `true` if the operand is `null`, and `false` otherwise.

Unless one of these conditions is true, a binding-time error occurs.

> *Note*: Notable implications of these rules are:
>
> - It is a binding-time error to use the predefined reference type equality operators to compare two references that are known to be different at binding-time. For example, if the binding-time types of the operands are two class types, and if neither derives from the other, then it would be impossible for the two operands to reference the same object. Thus, the operation is considered a binding-time error.
> - The predefined reference type equality operators do not permit value type operands to be compared (except when type parameters are compared to `null`, which is handled specially).
> - Operands of predefined reference type equality operators are never boxed. It would be meaningless to perform such boxing operations, since references to the newly allocated boxed instances would necessarily differ from all other references.
>
> For an operation of the form `x == y` or `x != y`, if any applicable user-defined `operator ==` or `operator !=` exists, the operator overload resolution rules ([§12.4.6](expressions.md#1246-binary-operator-overload-resolution)) will select that operator instead of the predefined reference type equality operator. It is always possible to select the predefined reference type equality operator by explicitly casting one or both of the operands to type `object`.
>
> *end note*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Example*: The following example checks whether an argument of an unconstrained type parameter type is `null`.
>
> <!-- Example: {template:"standalone-lib", name:"ReferenceTypeEqualityOperators1", replaceEllipsis:true} -->
> ```csharp
> class C<T>
> {
>    void F(T x)
>    {
>       if (x == null)
>       {
>           throw new ArgumentNullException();
>       }
>       ...
>    }
> }
> ```
>
> The `x == null` construct is permitted even though `T` could represent a non-nullable value type, and the result is simply defined to be `false` when `T` is a non-nullable value type.
>
> *end example*

For an operation of the form `x == y` or `x != y`, if any applicable `operator ==` or `operator !=` exists, the operator overload resolution ([§12.4.6](expressions.md#1246-binary-operator-overload-resolution)) rules will select that operator instead of the predefined reference type equality operator.

> *Note*: It is always possible to select the predefined reference type equality operator by explicitly casting both of the operands to type `object`. *end note*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Example*: The example
>
> <!-- Example: {template:"standalone-console", name:"ReferenceTypeEqualityOperators2", ignoredWarnings:["CS0618"], inferOutput:true} -->
> ```csharp
> class Test
> {
>     static void Main()
>     {
>         string s = "Test";
>         string t = string.Copy(s);
>         Console.WriteLine(s == t);
>         Console.WriteLine((object)s == t);
>         Console.WriteLine(s == (object)t);
>         Console.WriteLine((object)s == (object)t);
>     }
> }
> ```
>
> produces the output
>
> ```console
> True
> False
> False
> False
> ```
>
> The `s` and `t` variables refer to two distinct string instances containing the same characters. The first comparison outputs `True` because the predefined string equality operator ([§12.15.8](expressions.md#12158-string-equality-operators)) is selected when both operands are of type `string`. The remaining comparisons all output `False` because the overload of `operator ==` in the `string` type is not applicable when either operand has a binding-time type of `object`.
>
> Note that the above technique is not meaningful for value types. The example
>
> <!-- Example: {template:"standalone-console", name:"ReferenceTypeEqualityOperators3", expectedOutput:["False"]} -->
> ```csharp
> class Test
> {
>     static void Main()
>     {
>         int i = 123;
>         int j = 123;
>         Console.WriteLine((object)i == (object)j);
>     }
> }
> ```
>
> outputs `False` because the casts create references to two separate instances of boxed `int` values.
>
> *end example*

### 12.15.8 String equality operators

The predefined string equality operators are:

```csharp
bool operator ==(string x, string y);
bool operator !=(string x, string y);
```

Two `string` values are considered equal when one of the following is true:

- Both values are `null`.
- Both values are non-`null` references to string instances that have identical lengths and identical characters in each character position.

The string equality operators compare string values rather than string references. When two separate string instances contain the exact same sequence of characters, the values of the strings are equal, but the references are different.

> *Note*: As described in [§12.15.7](expressions.md#12157-reference-type-equality-operators), the reference type equality operators can be used to compare string references instead of string values. *end note*

### 12.15.9 Delegate equality operators

The predefined delegate equality operators are:

```csharp
bool operator ==(System.Delegate x, System.Delegate y);
bool operator !=(System.Delegate x, System.Delegate y);
```

Two delegate instances are considered equal as follows:

- If either of the delegate instances is `null`, they are equal if and only if both are `null`.
- If the delegates have different run-time types, they are never equal.
- If both of the delegate instances have an invocation list ([§21.2](delegates.md#212-delegate-declarations)), those instances are equal if and only if their invocation lists are the same length, and each entry in one’s invocation list is equal (as defined below) to the corresponding entry, in order, in the other’s invocation list.

The following rules govern the equality of invocation list entries:

- If two invocation list entries both refer to the same static method then the entries are equal.
- If two invocation list entries both refer to the same non-static method on the same target object (as defined by the reference equality operators) then the entries are equal.
- Invocation list entries produced from evaluation of semantically identical anonymous functions ([§12.22](expressions.md#1222-anonymous-function-expressions)) with the same (possibly empty) set of captured outer variable instances are permitted (but not required) to be equal.

If operator overload resolution resolves to either delegate equality operator, and the binding-time types of both operands are delegate types as described in [§21](delegates.md#21-delegates) rather than `System.Delegate`, and there is no identity conversion between the binding-type operand types, a binding-time error occurs.

> *Note*: This rule prevents comparisons which can never consider non-`null` values as equal due to being references to instances of different types of delegates. *end note*

### 12.15.10 Equality operators between nullable value types and the null literal

The `==` and `!=` operators permit one operand to be a value of a nullable value type and the other to be the `null` literal, even if no predefined or user-defined operator (in unlifted or lifted form) exists for the operation.

For an operation of one of the forms

```csharp
x == null    null == x    x != null    null != x
```

where `x` is an expression of a nullable value type, if operator overload resolution ([§12.4.6](expressions.md#1246-binary-operator-overload-resolution)) fails to find an applicable operator, the result is instead computed from the `HasValue` property of `x`. Specifically, the first two forms are translated into `!x.HasValue`, and the last two forms are translated into `x.HasValue`.

### 12.15.11 Tuple equality operators

The tuple equality operators are applied pairwise to the elements of the tuple operands in lexical order.

If each operand `x` and `y` of a `==` or `!=` operator is classified either as a tuple or as a value with a tuple type ([§8.3.11](types.md#8311-tuple-types)), the operator is a *tuple equality operator*.

If an operand `e` is classified as a tuple, the elements `e₁...eₙ` shall be the results of evaluating the element expressions of the tuple literal. Otherwise if `e` is a value of a tuple type, the elements shall be `t.Item1...t.Itemn` where `t` is the result of evaluating `e`.

The operands `x` and `y` of a tuple equality operator shall have the same arity, or a compile time error occurs. For each pair of elements `xᵢ` and `yᵢ`, the same equality operator shall apply, and shall yield a result of type `bool`, `dynamic`, a type that has an implicit conversion to `bool`, or a type that defines the `true` and `false` operators.

The tuple equality operator `x == y` is evaluated as follows:

- The left side operand `x` is evaluated.
- The right side operand `y` is evaluated.
- For each pair of elements `xᵢ` and `yᵢ` in lexical order:
  - The operator `xᵢ == yᵢ` is evaluated, and a result of type `bool` is obtained in the following way:
    - If the comparison yielded a `bool` then that is the result.
    - Otherwise if the comparison yielded a `dynamic` then the operator `false` is dynamically invoked on it, and the resulting `bool` value is negated with the logical negation operator (`!`).
    - Otherwise, if the type of the comparison has an implicit conversion to `bool`, that conversion is applied.
    - Otherwise, if the type of the comparison has an operator `false`, that operator is invoked and the resulting `bool` value is negated with the logical negation operator (`!`).
  - If the resulting `bool` is `false`, then no further evaluation occurs, and the result of the tuple equality operator is `false`.
- If all element comparisons yielded `true`, the result of the tuple equality operator is `true`.

The tuple equality operator `x != y` is evaluated as follows:

- The left side operand `x` is evaluated.
- The right side operand `y` is evaluated.
- For each pair of elements `xᵢ` and `yᵢ` in lexical order:
  - The operator `xᵢ != yᵢ` is evaluated, and a result of type `bool` is obtained in the following way:
    - If the comparison yielded a `bool` then that is the result.
    - Otherwise if the comparison yielded a `dynamic` then the operator `true` is dynamically invoked on it, and the resulting `bool` value is the result.
    - Otherwise, if the type of the comparison has an implicit conversion to `bool`, that conversion is applied.
    - Otherwise, if the type of the comparison has an operator `true`, that operator is invoked and the resulting `bool` value is the result.
  - If the resulting `bool` is `true`, then no further evaluation occurs, and the result of the tuple equality operator is `true`.
- If all element comparisons yielded `false`, the result of the tuple equality operator is `false`.

### 12.15.12 The is operator

There are two forms of the `is` operator. One is the *is-type operator*, which has a type on the right-hand-side. The other is the *is-pattern operator*, which has a pattern on the right-hand-side.

#### 12.15.12.1 The is-type operator

The *is-type operator* is used to check if the run-time type of an object is compatible with a given type. The check is performed at runtime. The result of the operation `E is T`, where `E` is an expression and `T` is a type other than `dynamic`, is a Boolean value indicating whether `E` is non-null and can successfully be converted to type `T` by a reference conversion, a boxing conversion, an unboxing conversion, a wrapping conversion, or an unwrapping conversion.

The operation `E is T` is evaluated as follows:

1. If `E` is an anonymous function or method group, a compile-time error occurs.
1. If `T` is a nullable reference type ([§8.9.3](types.md#893-nullable-reference-types)), a compile-time error occurs.
1. If `E` is the `null` literal, or if the value of `E` is `null`, the result is `false`.
1. Otherwise:
   1. Let `R` be the runtime type of `E`.
   1. Determine the type `D`. If `R` is a nullable value type, `D` is its underlying type; otherwise, `D` is equal to `R`.
   1. The result depends on `D` and `T` as follows:
      1. If `T` is a reference type, the result is `true` if:
         - an identity conversion exists between `D` and `T`, or
         - `D` is a reference type and an implicit reference conversion from `D` to `T` exists, or
         - `D` is a value type and a boxing conversion from `D` to `T` exists.
      1. If `T` is a nullable value type, the result is `true` if `D` is the underlying type of `T`.
      1. If `T` is a non-nullable value type, the result is `true` if `D` and `T` are the same type.
      1. Otherwise, the result is `false`.

User defined conversions are not considered by the `is` operator.

> *Note*: As the `is` operator is evaluated at runtime, all type arguments have been substituted and there are no open types ([§8.4.3](types.md#843-open-and-closed-types)) to consider. *end note*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Note*: The `is` operator can be understood in terms of compile-time types and conversions as follows, where `C` is the compile-time type of `E`:
>
> - If the compile-time type of `e` is the same as `T`, or if an implicit reference conversion ([§10.2.8](conversions.md#1028-implicit-reference-conversions)), boxing conversion ([§10.2.9](conversions.md#1029-boxing-conversions)), wrapping conversion ([§10.6](conversions.md#106-conversions-involving-nullable-types)), or an explicit unwrapping conversion ([§10.6](conversions.md#106-conversions-involving-nullable-types)) exists from the compile-time type of `E` to `T`:
>   - If `C` is of a non-nullable value type, the result of the operation is `true`.
>   - Otherwise, the result of the operation is equivalent to evaluating `E != null`.
> - Otherwise, if an explicit reference conversion ([§10.3.5](conversions.md#1035-explicit-reference-conversions)) or unboxing conversion ([§10.3.7](conversions.md#1037-unboxing-conversions)) exists from `C` to `T`, or if `C` or `T` is an open type ([§8.4.3](types.md#843-open-and-closed-types)), then runtime checks as above shall be performed.
> - Otherwise, no reference, boxing, wrapping, or unwrapping conversion of `E` to type `T` is possible, and the result of the operation is `false`.
> A compiler may implement optimisations based on the compile-time type.
>
> *end note*

#### 12.15.12.2 The is-pattern operator

The *is-pattern operator* is used to check if the value computed by an expression *matches* a given pattern ([§11](patterns.md#11-patterns-and-pattern-matching)). The check is performed at runtime. The result of the is-pattern operator is true if the value matches the pattern; otherwise it is false.

For an expression of the form `E is P`, where `E` is a relational expression of type `T` and `P` is a pattern, it is a compile-time error if any of the following hold:

- `E` does not designate a value or does not have a type.
- The pattern `P` is not applicable ([§11.2](patterns.md#112-pattern-forms)) to the type `T`.

Every *single_variable_designation* of the pattern introduces a new local variable. Its definite-assignment state is determined as specified in [§9.4.4.34](variables.md#94434-is-pattern-expressions).

### 12.15.13 The as operator

The `as` operator is used to explicitly convert a value to a given reference type or nullable value type. Unlike a cast expression ([§12.9.8](expressions.md#1298-cast-expressions)), the `as` operator never throws an exception. Instead, if the indicated conversion is not possible, the resulting value is `null`.

In an operation of the form `E as T`, `E` shall be an expression and `T` shall be a reference type, a type parameter known to be a reference type, or a nullable value type. Furthermore, at least one of the following shall be true, or otherwise a compile-time error occurs:

- An identity ([§10.2.2](conversions.md#1022-identity-conversion)), implicit nullable ([§10.2.6](conversions.md#1026-implicit-nullable-conversions)), implicit reference ([§10.2.8](conversions.md#1028-implicit-reference-conversions)), boxing ([§10.2.9](conversions.md#1029-boxing-conversions)), explicit nullable ([§10.3.4](conversions.md#1034-explicit-nullable-conversions)), explicit reference ([§10.3.5](conversions.md#1035-explicit-reference-conversions)), or wrapping ([§8.3.12](types.md#8312-nullable-value-types)) conversion exists from `E` to `T`.
- The type of `E` or `T` is an open type.
- `E` is the `null` literal.

If the compile-time type of `E` is not `dynamic`, the operation `E as T` produces the same result as

```csharp
E is T ? (T)(E) : (T)null
```

except that `E` is only evaluated once. A compiler can be expected to optimize `E as T` to perform at most one runtime type check as opposed to the two runtime type checks implied by the expansion above.

If the compile-time type of `E` is `dynamic`, unlike the cast operator the `as` operator is not dynamically bound ([§12.3.3](expressions.md#1233-dynamic-binding)). Therefore the expansion in this case is:

```csharp
E is T ? (T)(object)(E) : (T)null
```

Note that some conversions, such as user defined conversions, are not possible with the `as` operator and should instead be performed using cast expressions.

> *Example*: In the example
>
> <!-- Example: {template:"standalone-lib", name:"AsOperator", expectedErrors:["CS0413"]} -->
> ```csharp
> class X
> {
>     public string F(object o)
>     {
>         return o as string;  // OK, string is a reference type
>     }
>
>     public T G<T>(object o)
>         where T : Attribute
>     {
>         return o as T;       // Ok, T has a class constraint
>     }
>
>     public U H<U>(object o)
>     {
>         return o as U;       // Error, U is unconstrained
>     }
> }
> ```
>
> the type parameter `T` of `G` is known to be a reference type, because it has the class constraint. The type parameter `U` of `H` is not however; hence the use of the `as` operator in `H` is disallowed.
>
> *end example*

## 12.16 Logical operators

### 12.16.1 General

The `&`, `^`, and `|` operators are called the logical operators.

```ANTLR
and_expression
    : equality_expression
    | and_expression '&' equality_expression
    ;

exclusive_or_expression
    : and_expression
    | exclusive_or_expression '^' and_expression
    ;

inclusive_or_expression
    : exclusive_or_expression
    | inclusive_or_expression '|' exclusive_or_expression
    ;
```

If an operand of a logical operator has the compile-time type `dynamic`, then the expression is dynamically bound ([§12.3.3](expressions.md#1233-dynamic-binding)). In this case the compile-time type of the expression is `dynamic`, and the resolution described below will take place at run-time using the run-time type of those operands that have the compile-time type `dynamic`.

For an operation of the form `x «op» y`, where «op» is one of the logical operators, overload resolution ([§12.4.6](expressions.md#1246-binary-operator-overload-resolution)) is applied to select a specific operator implementation. The operands are converted to the parameter types of the selected operator, and the type of the result is the return type of the operator.

The predefined logical operators are described in the following subclauses.

### 12.16.2 Integer logical operators

The predefined integer logical operators are:

```csharp
int operator &(int x, int y);
uint operator &(uint x, uint y);
nint operator &(nint x, nint y);
nuint operator &(nuint x, nuint y);
long operator &(long x, long y);
ulong operator &(ulong x, ulong y);

int operator |(int x, int y);
uint operator |(uint x, uint y);
nint operator |(nint x, nint y);
nuint operator |(nuint x, nuint y);
long operator |(long x, long y);
ulong operator |(ulong x, ulong y);

int operator ^(int x, int y);
uint operator ^(uint x, uint y);
nint operator ^(nint x, nint y);
nuint operator ^(nuint x, nuint y);
long operator ^(long x, long y);
ulong operator ^(ulong x, ulong y);
```

The `&` operator computes the bitwise logical AND of the two operands, the `|` operator computes the bitwise logical OR of the two operands, and the `^` operator computes the bitwise logical exclusive OR of the two operands. No overflows are possible from these operations.

Lifted ([§12.4.9](expressions.md#1249-lifted-operators)) forms of the unlifted predefined integer logical operators defined above are also predefined.

### 12.16.3 Enumeration logical operators

Every enumeration type `E` implicitly provides the following predefined logical operators:

```csharp
E operator &(E x, E y);
E operator |(E x, E y);
E operator ^(E x, E y);
```

The result of evaluating `x «op» y`, where `x` and `y` are expressions of an enumeration type `E` with an underlying type `U`, and «op» is one of the logical operators, is exactly the same as evaluating `(E)((U)x «op» (U)y)`. In other words, the enumeration type logical operators simply perform the logical operation on the underlying type of the two operands.

Lifted ([§12.4.9](expressions.md#1249-lifted-operators)) forms of the unlifted predefined enumeration logical operators defined above are also predefined.

### 12.16.4 Boolean logical operators

The predefined Boolean logical operators are:

```csharp
bool operator &(bool x, bool y);
bool operator |(bool x, bool y);
bool operator ^(bool x, bool y);
```

The result of `x & y` is `true` if both `x` and `y` are `true`. Otherwise, the result is `false`.

The result of `x | y` is `true` if either `x` or `y` is `true`. Otherwise, the result is `false`.

The result of `x ^ y` is `true` if `x` is `true` and `y` is `false`, or `x` is `false` and `y` is `true`. Otherwise, the result is `false`. When the operands are of type `bool`, the `^` operator computes the same result as the `!=` operator.

### 12.16.5 Nullable Boolean & and | operators

The nullable Boolean type `bool?` can represent three values, `true`, `false`, and `null`.

As with the other binary operators, lifted forms of the logical operators `&` and `|` ([§12.16.4](expressions.md#12164-boolean-logical-operators)) are also pre-defined:

```csharp
bool? operator &(bool? x, bool? y);
bool? operator |(bool? x, bool? y);
```

The semantics of the lifted `&` and `|` operators are defined by the following table:

|**`x`** | **`y`** | **`x & y`** | **`x \| y`** |
|------- | ------- | ------- | --------|
|`true`  | `true`  | `true`  | `true`  |
|`true`  | `false` | `false` | `true`  |
|`true`  | `null`  | `null`  | `true`  |
|`false` | `true`  | `false` | `true`  |
|`false` | `false` | `false` | `false` |
|`false` | `null`  | `false` | `null`  |
|`null`  | `true`  | `null`  | `true`  |
|`null`  | `false` | `false` | `null`  |
|`null`  | `null`  | `null`  | `null`  |

> *Note*: The `bool?` type is conceptually similar to the three-valued type used for Boolean expressions in SQL. The table above follows the same semantics as SQL, whereas applying the rules of [§12.4.9](expressions.md#1249-lifted-operators) to the `&` and `|` operators would not. The rules of [§12.4.9](expressions.md#1249-lifted-operators) already provide SQL-like semantics for the lifted `^` operator. *end note*

## 12.17 Conditional logical operators

### 12.17.1 General

The `&&` and `||` operators are called the conditional logical operators. They are also called the “short-circuiting” logical operators.

```ANTLR
conditional_and_expression
    : inclusive_or_expression
    | conditional_and_expression '&&' inclusive_or_expression
    ;

conditional_or_expression
    : conditional_and_expression
    | conditional_or_expression '||' conditional_and_expression
    ;
```

The `&&` and `||` operators are conditional versions of the `&` and `|` operators:

- The operation `x && y` corresponds to the operation `x & y`, except that `y` is evaluated only if `x` is not `false`.
- The operation `x || y` corresponds to the operation `x | y`, except that `y` is evaluated only if `x` is not `true`.

> *Note*: The reason that short circuiting uses the ‘not true’ and ‘not false’ conditions is to enable user-defined conditional operators to define when short circuiting applies. User-defined types could be in a state where `operator true` returns `false` and `operator false` returns `false`. In those cases, neither `&&` nor `||` would short circuit. *end note*

If an operand of a conditional logical operator has the compile-time type `dynamic`, then the expression is dynamically bound ([§12.3.3](expressions.md#1233-dynamic-binding)). In this case the compile-time type of the expression is `dynamic`, and the resolution described below will take place at run-time using the run-time type of those operands that have the compile-time type `dynamic`.

An operation of the form `x && y` or `x || y` is processed by applying overload resolution ([§12.4.6](expressions.md#1246-binary-operator-overload-resolution)) as if the operation was written `x & y` or `x | y`. Then,

- If overload resolution fails to find a single best operator, or if overload resolution selects one of the predefined integer logical operators or nullable Boolean logical operators ([§12.16.5](expressions.md#12165-nullable-boolean--and--operators)), a binding-time error occurs.
- Otherwise, if the selected operator is one of the predefined Boolean logical operators ([§12.16.4](expressions.md#12164-boolean-logical-operators)), the operation is processed as described in [§12.17.2](expressions.md#12172-boolean-conditional-logical-operators).
- Otherwise, the selected operator is a user-defined operator, and the operation is processed as described in [§12.17.3](expressions.md#12173-user-defined-conditional-logical-operators).

It is not possible to directly overload the conditional logical operators. However, because the conditional logical operators are evaluated in terms of the regular logical operators, overloads of the regular logical operators are, with certain restrictions, also considered overloads of the conditional logical operators. This is described further in [§12.17.3](expressions.md#12173-user-defined-conditional-logical-operators).

### 12.17.2 Boolean conditional logical operators

When the operands of `&&` or `||` are of type `bool`, or when the operands are of types that do not define an applicable `operator &` or `operator |`, but do define implicit conversions to `bool`, the operation is processed as follows:

- The operation `x && y` is evaluated as `x ? y : false`. In other words, `x` is first evaluated and converted to type `bool`. Then, if `x` is `true`, `y` is evaluated and converted to type `bool`, and this becomes the result of the operation. Otherwise, the result of the operation is `false`.
- The operation `x || y` is evaluated as `x ? true : y`. In other words, `x` is first evaluated and converted to type `bool`. Then, if `x` is `true`, the result of the operation is `true`. Otherwise, `y` is evaluated and converted to type `bool`, and this becomes the result of the operation.

### 12.17.3 User-defined conditional logical operators

When the selected `operator &` or `operator |` is an extension operator, the requirements in [§15.14.6](classes.md#15146-extension-operators) apply. The operation has the short-circuit evaluation described below, using the corresponding extension implementation methods for `false` or `true` and for `&` or `|`. Otherwise, the following requirements apply.

When the operands of `&&` or `||` are of types that declare an applicable user-defined `operator &` or `operator |`, both of the following shall be true, where `T` is the type in which the selected operator is declared:

- The return type and the type of each parameter of the selected operator shall be `T`. In other words, the operator shall compute the logical AND or the logical OR of two operands of type `T`, and shall return a result of type `T`.
- `T` shall contain declarations of `operator true` and `operator false`.

A binding-time error occurs if either of these requirements is not satisfied. Otherwise, the `&&` or `||` operation is evaluated by combining the user-defined `operator true` or `operator false` with the selected user-defined operator:

- The operation `x && y` is evaluated as `T.false(x) ? x : T.&(x, y)`, where `T.false(x)` is an invocation of the `operator false` declared in `T`, and `T.&(x, y)` is an invocation of the selected `operator &`. In other words, `x` is first evaluated and `operator false` is invoked on the result to determine if `x` is definitely false. Then, if `x` is definitely false, the result of the operation is the value previously computed for `x`. Otherwise, `y` is evaluated, and the selected `operator &` is invoked on the value previously computed for `x` and the value computed for `y` to produce the result of the operation.
- The operation `x || y` is evaluated as `T.true(x) ? x : T.|(x, y)`, where `T.true(x)` is an invocation of the `operator true` declared in `T`, and `T.|(x, y)` is an invocation of the selected `operator |`. In other words, `x` is first evaluated and `operator true` is invoked on the result to determine if `x` is definitely true. Then, if `x` is definitely true, the result of the operation is the value previously computed for `x`. Otherwise, `y` is evaluated, and the selected `operator |` is invoked on the value previously computed for `x` and the value computed for `y` to produce the result of the operation.

In either of these operations, the expression given by `x` is only evaluated once, and the expression given by `y` is either not evaluated or evaluated exactly once.

## 12.18 The null coalescing operator

The `??` operator is called the null coalescing operator.

```ANTLR
null_coalescing_expression
    : conditional_or_expression
    | conditional_or_expression '??' null_coalescing_expression
    | throw_expression
    ;
```

In a null coalescing expression of the form `a ?? b`, if `a` is non-`null`, the result is `a`; otherwise, the result is `b`. The operation evaluates `b` only if `a` is `null`.

The null coalescing operator is right-associative, meaning that operations are grouped from right to left.

> *Example*: An expression of the form `a ?? b ?? c` is evaluated as `a ?? (b ?? c)`. In general terms, an expression of the form `E1 ?? E2 ?? ... ?? EN` returns the first of the operands that is non-`null`, or `null` if all operands are `null`. *end example*

The type of the expression `a ?? b` depends on which implicit conversions are available on the operands. In order of preference, the type of `a ?? b` is `A₀`, `A`, or `B`, where `A` is the type of `a` (provided that `a` has a type), `B` is the type of `b`(provided that `b` has a type), and `A₀` is the underlying type of `A` if `A` is a nullable value type, or `A` otherwise. Specifically, `a ?? b` is processed as follows:

- If `A` exists and is a non-nullable value type or a pointer type in unsafe code, a compile-time error occurs.
- Otherwise, if `A` exists and `b` is a dynamic expression, the result type is `dynamic`. At run-time, `a` is first evaluated. If `a` is not `null`, `a` is converted to `dynamic`, and this becomes the result. Otherwise, `b` is evaluated, and this becomes the result.
- Otherwise, if `A` exists and is a nullable value type and an implicit conversion exists from `b` to `A₀`, the result type is `A₀`. At run-time, `a` is first evaluated. If `a` is not `null`, `a` is unwrapped to type `A₀`, and this becomes the result. Otherwise, `b` is evaluated and converted to type `A₀`, and this becomes the result.
- Otherwise, if `A` exists and an implicit conversion exists from `b` to `A`, the result type is `A`. At run-time, `a` is first evaluated. If `a` is not `null`, `a` becomes the result. Otherwise, `b` is evaluated and converted to type `A`, and this becomes the result.
- Otherwise, if `A` exists and is a nullable value type, `b` has a type `B` and an implicit conversion exists from `A₀` to `B`, the result type is `B`. At run-time, `a` is first evaluated. If `a` is not `null`, `a` is unwrapped to type `A₀` and converted to type `B`, and this becomes the result. Otherwise, `b` is evaluated and becomes the result.
- Otherwise, if `b` has a type `B` and an implicit conversion exists from `a` to `B`, the result type is `B`. At run-time, `a` is first evaluated. If `a` is not `null`, `a` is converted to type `B`, and this becomes the result. Otherwise, `b` is evaluated and becomes the result.
- Otherwise, `a` and `b` are incompatible, and a compile-time error occurs.

> *Example*:
>
> <!-- Example: {template:"standalone-console-without-using", name:"NullCoalescingGenerics"} -->
> ```csharp
> T M<T>(T a, T b) => a ?? b;
>
> string s = M(null, "text");
> int i = M(19, 23);
> ```
>
> The type parameter `T` for method `M` is unconstrained. Therefore, the type argument can be a reference type, or nullable value type, as shown in the first call to `M`. The type argument can also be a non-nullable value type, as shown in the second call to `M`. When the type argument is a non-nullable value type, the value of the expression `a ?? b` is `a`.
>
> *end example*

## 12.19 The throw expression operator

```ANTLR
throw_expression
    : 'throw' null_coalescing_expression
    ;
```

A *throw_expression* throws the value produced by evaluating the *null_coalescing_expression*. The expression shall be implicitly convertible to `System.Exception`, and the result of evaluating the expression is converted to `System.Exception` before being thrown. The behavior at runtime of the evaluation of a *throw expression* is the same as specified for a *throw statement* ([§13.10.6](statements.md#13106-the-throw-statement)).

A *throw_expression* has no type. A *throw_expression* is convertible to every type by an *implicit throw conversion*.

A *throw expression* shall only occur in the following syntactic contexts:

- As the second or third operand of a ternary conditional operator (`?:`).
- As the second operand of a null coalescing operator (`??`).
- As the body of an expression-bodied lambda or member.

## 12.20 Declaration expressions

A declaration expression declares a local variable.

```ANTLR
declaration_expression
    : 'scoped'? local_variable_type identifier
    ;

local_variable_type
    : type
    | 'var'
    ;
```

‘scoped’ shall only be permitted with *local_variable_type* if *local_variable_type* is ‘var’ or a potentially ref-like type ([§8.5](types.md#85-type-parameters)), and *identifer* is not a discard.

The *simple_name* `_` is also considered a declaration expression if simple name lookup did not find an associated declaration ([§12.8.4](expressions.md#1284-simple-names)). When used as a declaration expression, `_` is called a *simple discard*. It is semantically equivalent to `var _`, but is permitted in more places.

A declaration expression only occurs in the following syntactic contexts:

- As an `out` *argument_value* in an *argument_list*.
- As a simple discard `_` comprising the left side of a simple assignment ([§12.24.2](expressions.md#12242-simple-assignment)).
- As a *deconstructor_element* ([§12.24.3](expressions.md#12243-deconstructing-assignment)), or in shorthand as an *abridged_deconstructor_element* ([§12.24.3](expressions.md#12243-deconstructing-assignment)).

> *Note*: This means that a declaration expression cannot be parenthesized. *end note*

It is an error for an implicitly typed variable declared with a *declaration_expression* to be referenced within the *argument_list* where it is declared.

It is an error for a variable declared with a *declaration_expression* to be referenced within the deconstructing assignment where it occurs.

A declaration expression that is a simple discard or where the *local_variable_type* is the identifier `var` is classified as an *implicitly typed* variable. The expression has no type, and the type of the local variable is inferred based on the syntactic context as follows:

- In an *argument_list* the inferred type of the variable is the declared type of the corresponding parameter.
- As the left side of a simple assignment, the inferred type of the variable is the type of the right side of the assignment.
- In a *deconstructor* ([§12.24.3](expressions.md#12243-deconstructing-assignment)) the inferred type of the variable is the type of the corresponding tuple element on the right side (after deconstruction) of the assignment.

Otherwise, the declaration expression is classified as an *explicitly typed* variable, and the type of the expression as well as the declared variable shall be that given by the *local_variable_type*.

A declaration expression with the identifier `_` is a discard ([§9.2.9.2](variables.md#9292-discards)), and does not introduce a name for the variable. A declaration expression with an identifier other than `_` introduces that name into the nearest enclosing local variable declaration space ([§7.2](basic-concepts.md#72-declarations)).

> *Example*:
>
> <!-- Example: {template:"standalone-console-without-using", name:"DeclarationExpressions1", replaceEllipsis:true, customEllipsisReplacements:["i = 10; b = true; return \"abc\";"], expectedErrors:["CS8196"], ignoredWarnings:["CS0219"]} -->
> ```csharp
> string M(out int i, string s, out bool b) { ... }
>
> var s1 = M(out int i1, "One", out var b1);
> Console.WriteLine($"{i1}, {b1}, {s1}");
> // Error: i2 referenced within declaring argument list
> var s2 = M(out var i2, M(out i2, "Two", out bool b2), out b2);
> var s3 = M(out int _, "Three", out var _);
> ```
>
> The declaration of `s1` shows both explicitly and implicitly typed declaration expressions. The inferred type of `b1` is `bool` because that is the type of the corresponding output parameter in `M1`. The subsequent `WriteLine` is able to access `i1` and `b1`, which have been introduced to the enclosing scope.
>
> The declaration of `s2` shows an attempt to use `i2` in the nested call to `M`, which is disallowed, because the reference occurs within the argument list where `i2` was declared. On the other hand the reference to `b2` in the final argument is allowed, because it occurs after the end of the nested argument list where `b2` was declared.
>
> The declaration of `s3` shows the use of both implicitly and explicitly typed declaration expressions that are discards. Because discards do not declare a named variable, the multiple occurrences of the identifier `_` are allowed.
>
> <!-- Example: {template:"standalone-console-without-using", name:"DeclarationExpressions2"} -->
> ```csharp
> (int i1, int _, (var i2, var _), _) = (1, 2, (3, 4), 5);
> ```
>
> This example shows the use of implicitly and explicitly typed declaration expressions for both variables and discards in a deconstructing assignment. The *simple_name* `_` is equivalent to `var _` when no declaration of `_` is found.
>
> <!-- Example: {template:"standalone-console-without-using", name:"DeclarationExpressions3", replaceEllipsis:true, customEllipsisReplacements:["i = 10;"], expectedErrors:["CS1503"], ignoredWarnings:["CS8321"]} -->
> ```csharp
> void M1(out int i) { ... }
>
> void M2(string _)
> {
>     M1(out _);      // Error: `_` is a string
>     M1(out var _);
> }
> ```
>
> This examples shows the use of `var _` to provide an implicitly typed discard when `_` is not available, because it designates a variable in the enclosing scope.
>
> *end example*

## 12.21 Conditional operator

The `?:` operator is called the conditional operator. It is at times also called the ternary operator.

```ANTLR
conditional_expression
    : null_coalescing_expression
    | null_coalescing_expression '?' expression ':' expression
    | null_coalescing_expression '?' 'ref' variable_reference ':'
      'ref' variable_reference
    ;
```

A throw expression ([§12.19](expressions.md#1219-the-throw-expression-operator)) is not allowed in a conditional operator if `ref` is present.

A conditional expression of the form `b ? x : y` first evaluates the condition `b`. Then, if `b` is `true`, `x` is evaluated and becomes the result of the operation. Otherwise, `y` is evaluated and becomes the result of the operation. A conditional expression never evaluates both `x` and `y`.

The conditional operator is right-associative, meaning that operations are grouped from right to left.

> *Example*: An expression of the form `a ? b : c ? d : e` is evaluated as `a ? b : (c ? d : e)`. *end example*

The first operand of the `?:` operator shall be an expression that can be implicitly converted to `bool`, or an expression of a type that implements `operator true`. If neither of these requirements is satisfied, a compile-time error occurs.

If `ref` is present:

- An identity conversion shall exist between the types of the two *variable_reference*s, and type of the result can be either type. If either type is `dynamic`, type inference prefers `dynamic` ([§8.7](types.md#87-the-dynamic-type)). If either type is a tuple type ([§8.3.11](types.md#8311-tuple-types)), type inference includes the element names when the element names in the same ordinal position match in both tuples.
- The result is a variable reference, which is writeable if both *variable_reference*s are writeable.

> *Note*: When `ref` is present, the *conditional_expression* returns a variable reference, which can be assigned to a reference variable using the `= ref` operator or passed as a reference/input/output parameter. *end note*

If `ref` is not present, the second and third operands, `x` and `y`, of the `?:` operator control the type of the conditional expression:

- If `x` has type `X` and `y` has type `Y` then,
  - If an identity conversion exists between `X` and `Y`, then the result is the best common type of a set of expressions ([§12.6.3.17](expressions.md#126317-finding-the-best-common-type-of-a-set-of-expressions)). ***placeholder for words somehow referring to “12.6.4.5 Better conversion from expression.”*** If either type is `dynamic`, type inference prefers `dynamic` ([§8.7](types.md#87-the-dynamic-type)). If either type is a tuple type ([§8.3.11](types.md#8311-tuple-types)), type inference includes the element names when the element names in the same ordinal position match in both tuples.
  - Otherwise, if an implicit conversion ([§10.2](conversions.md#102-implicit-conversions)) exists from `X` to `Y`, but not from `Y` to `X`, then `Y` is the type of the conditional expression.
  - Otherwise, if an implicit enumeration conversion ([§10.2.4](conversions.md#1024-implicit-enumeration-conversions)) exists from `X` to `Y`, then `Y` is the type of the conditional expression.
  - Otherwise, if an implicit enumeration conversion ([§10.2.4](conversions.md#1024-implicit-enumeration-conversions)) exists from `Y` to `X`, then `X` is the type of the conditional expression.
  - Otherwise, if an implicit conversion ([§10.2](conversions.md#102-implicit-conversions)) exists from `Y` to `X`, but not from `X` to `Y`, then `X` is the type of the conditional expression.
  - Otherwise, no expression type can be determined, and a compile-time error occurs.
- If only one of `x` and `y` has a type, and both `x` and `y` are implicitly convertible to that type, then that is the type of the conditional expression.
- Otherwise, no expression type can be determined, and a compile-time error occurs.

The run-time processing of a ref conditional expression of the form `b ? ref x : ref y` consists of the following steps:

- First, `b` is evaluated, and the `bool` value of `b` is determined:
  - If an implicit conversion from the type of `b` to `bool` exists, then this implicit conversion is performed to produce a `bool` value.
  - Otherwise, the `operator true` defined by the type of `b` is invoked to produce a `bool` value.
- If the `bool` value produced by the step above is `true`, then `x` is evaluated and the resulting variable reference becomes the result of the conditional expression.
- Otherwise, `y` is evaluated and the resulting variable reference becomes the result of the conditional expression.

The run-time processing of a conditional expression of the form `b ? x : y` consists of the following steps:

- First, `b` is evaluated, and the `bool` value of `b` is determined:
  - If an implicit conversion from the type of `b` to `bool` exists, then this implicit conversion is performed to produce a `bool` value.
  - Otherwise, the `operator true` defined by the type of `b` is invoked to produce a `bool` value.
- If the `bool` value produced by the step above is `true`, then `x` is evaluated and converted to the type of the conditional expression, and this becomes the result of the conditional expression.
- Otherwise, `y` is evaluated and converted to the type of the conditional expression, and this becomes the result of the conditional expression.

## 12.22 Anonymous function expressions

### 12.22.1 General

An ***anonymous function*** is an expression that represents an “in-line” method definition. An anonymous function does not have a value or type in and of itself, but is convertible to a compatible delegate or expression-tree type. The evaluation of an anonymous-function conversion depends on the target type of the conversion: If it is a delegate type, the conversion evaluates to a delegate value referencing the method that the anonymous function defines. If it is an expression-tree type, the conversion evaluates to an expression tree that represents the structure of the method as an object structure.

> *Note*: For historical reasons, there are two syntactic flavors of anonymous functions, namely *lambda_expression* and *anonymous_method_expression*. For almost all purposes, *lambda_expression* is more concise and expressive than *anonymous_method_expression*s, which remain in the language for backwards compatibility. *end note*

```ANTLR
lambda_expression
    : attributes? anonymous_function_modifier?
      (return_type | ref_kind ref_return_type)?
      anonymous_function_signature '=>' anonymous_function_body
    ;

anonymous_method_expression
    : anonymous_function_modifier? 'delegate' explicit_anonymous_function_signature? block
    ;

anonymous_function_modifier
    : 'async' 'static'?
    | 'static' 'async'?
    ;

anonymous_function_signature
    : explicit_anonymous_function_signature
    | implicit_anonymous_function_signature
    ;

explicit_anonymous_function_signature
    : '(' parameter_list? ')'
    ;

implicit_anonymous_function_signature
    : '(' implicit_anonymous_function_parameter_list? ')'
    | identifier
    ;

implicit_anonymous_function_parameter_list
    : implicit_anonymous_function_parameter
      (',' implicit_anonymous_function_parameter)*
    ;

implicit_anonymous_function_parameter
    : attributes? parameter_modifier? identifier
    ;

anonymous_function_body
    : null_conditional_invocation_expression
    | expression
    | 'ref' variable_reference
    | block
    ;
```

If the modifier `static` is present, the anonymous function cannot capture state from the enclosing scope. A `static` anonymous function may reference `static` members, type parameters, and constant definitions from the enclosing scope.

For a discussion of `scoped`, see [§9.7.3](variables.md#973-the-scoped-modifier).

A non-`static` local function or non-`static` anonymous function can capture state from an enclosing `static` anonymous function, but cannot capture state outside the enclosing `static` anonymous function.

<!-- markdownlint-disable MD028 -->
> *Note*: Removing the `static` modifier from an anonymous function in a valid program does not change the meaning of the program, other than possibly affecting delegate instance identity ([§10.7.2](conversions.md#1072-evaluation-of-anonymous-function-conversions-to-delegate-types)). *end note*

> *Note*: A `static` anonymous function is not required to produce the same delegate instance on each evaluation. See [§10.7.2](conversions.md#1072-evaluation-of-anonymous-function-conversions-to-delegate-types). *end note*
<!-- markdownlint-enable MD028 -->

An anonymous function shall not contain any *parameter_modifier*s with the `this` modifier.

An *anonymous_method_expression* shall not contain any *default_argument*s or *parameter_collection*s.

When recognising an *anonymous_function_body* if both the *null_conditional_invocation_expression* and *expression* alternatives are applicable then the former shall be chosen.

> *Note*: The overlapping of, and priority between, alternatives here is solely for descriptive convenience; the grammar rules could be elaborated to remove the overlap. ANTLR, and other grammar systems, adopt the same convenience and so *anonymous_function_body* has the specified semantics automatically. *end note*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Note*: When treated as an *expression*, a syntactic form such as `x?.M()` would be an error if the result type of `M` is `void` ([§12.8.8](expressions.md#1288-null-conditional-member-access)). But when treated as a *null_conditional_invocation_expression*, the result type is permitted to be `void`. *end note*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Example*: The result type of `List<T>.Reverse` is `void`. In the following code, the body of the anonymous expression is a *null_conditional_invocation_expression*, so it is not an error.
>
> <!-- Example: {template:"standalone-console", name:"AnonFunctExpressions"} -->
> ```csharp
> Action<List<int>> a = x => x?.Reverse();
> ```
>
> *end example*
<!-- markdownlint-enable MD028 -->

The `=>` operator has the same precedence as assignment (`=`) and is right-associative.

> *Note*: It can be deduced from [§23.5.3.2](attributes.md#23532-conditional-methods) that *attributes* in a *lambda_expression* cannot designate that expression as a conditional method. *end note*

An anonymous function with the `async` modifier is an async function and follows the rules described in [§15.15](classes.md#1515-async-functions).

The parameters of an anonymous function in the form of a *lambda_expression* can be explicitly or implicitly typed. In an explicitly typed parameter list, the type of each parameter is explicitly stated. In an implicitly typed parameter list, the types of the parameters are inferred from the context in which the anonymous function occurs—specifically, when the anonymous function is converted to a compatible delegate type or expression tree type, that type provides the parameter types ([§10.7](conversions.md#107-anonymous-function-conversions)).

In a *lambda_expression* with a single, implicitly typed parameter, the parentheses may be omitted from the parameter list provided that the parameter has no *attributes* or *parameter_modifier*, and the *lambda_expression* has no *attributes* or explicit return type. In other words, an anonymous function of the form

```csharp
( «param» ) => «expr»
```

can be abbreviated to

```csharp
«param» => «expr»
```

The parameter list of an anonymous function in the form of an *anonymous_method_expression* is optional. If given, the parameters shall be explicitly typed. If not, the anonymous function is convertible to a delegate with any parameter list not containing output parameters.

It is a compile-time error for any *fixed_parameter* of an *anonymous_method_expression* to have *attributes*.

A *block* body of an anonymous function is always reachable ([§13.2](statements.md#132-end-points-and-reachability)).

> *Example*: Some examples of anonymous functions follow below:
>
> ```csharp
> x => x + 1                             // Implicitly typed, expression body
> x => { return x + 1; }                 // Implicitly typed, block body
> (int x) => x + 1                       // Explicitly typed, expression body
> (int x) => { return x + 1; }           // Explicitly typed, block body
> static (int x) => x + 1                // Static anonymous function, explicitly typed, expression body
> static (int x) => { return x + 1; }    // Static anonymous function, explicitly typed, block body
> (x, y) => x * y                        // Multiple parameters
> () => Console.WriteLine()              // No parameters
> async (t1,t2) => await t1 + await t2   // Async
> delegate (int x) { return x + 1; } // Anonymous method expression
> static delegate (int x) { return x + 1; } // Static anonymous method expression
> delegate { return 1 + 1; }             // Parameter list omitted
> var addWithDefault = (int addTo = 2) => addTo + 1;
> var counter = (params int[] xs) => xs.Length;
> var concat = string ([DisallowNull] string a, [DisallowNull] string b) => a + b;
> Func<string, int?> parse = [X][return: Y] ([Z] s)
>   => (s is not null) ? int.Parse(s) : null;
> var lambda = (in int p1, out bool p2, scoped ref float p3,
>   scoped Span<int> p4) => Mlam(in p1, out p2, ref p3, p4);
> ```
>
> *end example*

The behavior of *lambda_expression*s and *anonymous_method_expression*s is the same except for the following points:

- *anonymous_method_expression*s permit the parameter list to be omitted entirely, yielding convertibility to delegate types of any list of value parameters.
- *lambda_expression*s permit parameter types to be omitted and inferred whereas *anonymous_method_expression*s require parameter types to be explicitly stated.
- The body of a *lambda_expression* can be an expression or a block whereas the body of an *anonymous_method_expression* shall be a block.
- Only *lambda_expression*s have conversions to compatible expression tree types ([§8.6](types.md#86-expression-tree-types)).
- Only *lambda_expression*s may have *attributes* and explicit return types.
- An *anonymous_method_expression* may not contain any *default_argument*s or *parameter_collection*s.

The contextual keyword `var` shall not be used as an explicit return type in a *lambda_expression*.

### 12.22.2 Anonymous function signatures

In an anonymous function parameter list, if two or more of the *identifier*s occurring directly in its *fixed_parameter*s, *parameter_array*s or *implicit_anonymous_function_parameter*s are *discard_token*s, each corresponding parameter is a ***discard parameter*** ([§9.2.9.2](variables.md#9292-discards)). A single *discard_token* occurring directly in its *fixed_parameter*, *parameter_array*, or *implicit_anonymous_function_parameter* is an *identifier*. All other parameters are non-discard parameters, whose names are specified by their *identifier*s.

The *anonymous_function_signature* of an anonymous function defines the names of the non-discard parameters and optionally the types and *attributes* of all the parameters for the anonymous function. The scope of the non-discard parameters of the anonymous function is the *anonymous_function_body* ([§7.6](basic-concepts.md#76-scopes)) and `nameof` expressions in attributes placed on the anonymous function or its parameters. Together with the parameter list (if given) the anonymous-method-body constitutes a declaration space ([§7.2](basic-concepts.md#72-declarations)). It is thus a compile-time error for the name of a non-discard parameter of the anonymous function to match the name of a local variable, local constant or parameter whose scope includes the *anonymous_method_expression* or *lambda_expression*.

> *Note*: Because discard parameters do not introduce a name into any scope, they do not conflict with other parameters, local variables, local constants, or other discard parameters. *end note*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Example*: In the following code, the local variable `_` is in scope inside the lambda body. Because the lambda has multiple `_` parameters, both are discard parameters and introduce no name. The reference to `_` inside the body therefore resolves to the enclosing local variable, not to any lambda parameter.
>
> <!-- Example: {template:"standalone-console", name:"DiscardParametersVsLocal", inferOutput:true} -->
> ```csharp
> int _ = 42;
> Func<int, int, int> f = (_, _) => _;
> int result = f(1, 2);
> Console.WriteLine(result); // => 42
> ```
>
> The output is:
>
> ```console
> 42
> ```
>
> *end example*

If an anonymous function has an *explicit_anonymous_function_signature*, then the set of compatible delegate types and expression tree types is restricted to those that have the same parameter types in the same order and compatible parameter modifiers as specified in [§10.7](conversions.md#107-anonymous-function-conversions). In contrast to method group conversions ([§10.8](conversions.md#108-method-group-conversions)), contra-variance of anonymous function parameter types is not supported. If an anonymous function does not have an *anonymous_function_signature*, then the set of compatible delegate types and expression tree types is restricted to those that have no output parameters.

Note that conversion to an expression tree type, even if compatible, may still fail at compile-time ([§8.6](types.md#86-expression-tree-types)).

### 12.22.3 Anonymous function bodies

The body (*expression* or *block*) of an anonymous function is subject to the following rules:

- If the anonymous function includes a signature, the non-discard parameters specified in the signature are available in the body. If the anonymous function has no signature it can be converted to a delegate type or expression type having parameters ([§10.7](conversions.md#107-anonymous-function-conversions)), but the parameters cannot be accessed in the body.
- Except for by-reference parameters specified in the signature (if any) of the nearest enclosing anonymous function, it is a compile-time error for the body to access a by-reference parameter.
- Except for parameters specified in the signature (if any) of the nearest enclosing anonymous function, it is a compile-time error for the body to access a parameter of a potentially ref-like type ([§8.5](types.md#85-type-parameters)).
- If the modifier `static` is present, it is a compile-time error for the body to reference `this`, `base`, or any outer variable, except as an operand of a `nameof` expression.
- If the modifier `static` is absent, when the type of `this` is a struct type, it is a compile-time error for the body to access `this`. This is true whether the access is explicit (as in `this.x`) or implicit (as in `x` where `x` is an instance member of the struct). This rule only prohibits such access and does not affect whether member lookup results in a member of the struct.
- If the modifier `static` is absent, the body has access to the outer variables ([§12.22.6](expressions.md#12226-outer-variables)) of the anonymous function. Access of an outer variable will reference the instance of the variable that is active at the time the *lambda_expression* or *anonymous_method_expression* is evaluated ([§12.22.7](expressions.md#12227-evaluation-of-anonymous-function-expressions)).
- It is a compile-time error for the body to contain a `goto` statement, a `break` statement, or a `continue` statement whose target is outside the body or within the body of a contained anonymous function.
- A `return` statement in the body returns control from an invocation of the nearest enclosing anonymous function, not from the enclosing function member.

> *Note*: The `static` modifier on an anonymous function does not change accessibility rules. Private members of the enclosing scope remain accessible. *end note*

It is explicitly unspecified whether there is any way to execute the block of an anonymous function other than through evaluation and invocation of the *lambda_expression* or *anonymous_method_expression*. In particular, a compiler may choose to implement an anonymous function by synthesizing one or more named methods or types. The names of any such synthesized elements shall be of a form reserved for compiler use ([§6.4.3](lexical-structure.md#643-identifiers)).

### 12.22.4 Overload resolution

Anonymous functions in an argument list participate in type inference and overload resolution. Refer to [§12.6.3](expressions.md#1263-type-inference) and [§12.6.4](expressions.md#1264-overload-resolution) for the exact rules.

> *Example*: The following example illustrates the effect of anonymous functions on overload resolution.
>
> <!-- Example: {template:"standalone-lib", name:"OverloadResolution1"} -->
> <!-- Maintenance Note: A version of this type exists in additional-files as "ItemListT .cs". As such, certain changes to this type definition might need to be reflected in that file, in which case, *all* examples using that file should be tested. -->
> ```csharp
> class ItemList<T> : List<T>
> {
>     public int Sum(Func<T, int> selector)
>     {
>         int sum = 0;
>         foreach (T item in this)
>         {
>             sum += selector(item);
>         }
>         return sum;
>     }
>
>     public double Sum(Func<T, double> selector)
>     {
>         double sum = 0;
>         foreach (T item in this)
>         {
>             sum += selector(item);
>         }
>         return sum;
>     }
> }
> ```
>
> The `ItemList<T>` class has two `Sum` methods. Each takes a `selector` argument, which extracts the value to sum over from a list item. The extracted value can be either an `int` or a `double` and the resulting sum is likewise either an `int` or a `double`.
>
> The `Sum` methods could for example be used to compute sums from a list of detail lines in an order.
>
> <!-- Example: {template:"standalone-lib-without-using", name:"OverloadResolution2", replaceEllipsis:true, customEllipsisReplacements:["","","","","return default;"], ignoredWarnings:["CS0649"], additionalFiles:["ItemListT.cs"]} -->
> ```csharp
> class Detail
> {
>     public int UnitCount;
>     public double UnitPrice;
>     ...
> }
>
> class A
> {
>     void ComputeSums()
>     {
>         ItemList<Detail> orderDetails = GetOrderDetails( ... );
>         int totalUnits = orderDetails.Sum(d => d.UnitCount);
>         double orderTotal = orderDetails.Sum(d => d.UnitPrice * d.UnitCount);
>         ...
>     }
>
>     ItemList<Detail> GetOrderDetails( ... )
>     {
>         ...
>     }
> }
> ```
>
> In the first invocation of `orderDetails.Sum`, both `Sum` methods are applicable because the anonymous function `d => d.UnitCount` is compatible with both `Func<Detail,int>` and `Func<Detail,double>`. However, overload resolution picks the first `Sum` method because the conversion to `Func<Detail,int>` is better than the conversion to `Func<Detail,double>`.
>
> In the second invocation of `orderDetails.Sum`, only the second `Sum` method is applicable because the anonymous function `d => d.UnitPrice * d.UnitCount` produces a value of type `double`. Thus, overload resolution picks the second `Sum` method for that invocation.
>
> *end example*

### 12.22.5 Anonymous functions and dynamic binding

An anonymous function cannot be a receiver, argument, or operand of a dynamically bound operation.

### 12.22.6 Outer variables

#### 12.22.6.1 General

Any local variable, value parameter, or parameter collection whose scope includes the *lambda_expression* or *anonymous_method_expression* is called an ***outer variable*** of the anonymous function. In an instance function member of a class, the `this` value is considered a value parameter and is an outer variable of any anonymous function contained within the function member.

If the modifier `static` is present, the anonymous function cannot capture state from the enclosing scope. As a result, locals, parameters, and `this` from the enclosing scope are not available to that anonymous function.

#### 12.22.6.2 Captured outer variables

When an outer variable is referenced by an anonymous function, the outer variable is said to have been ***captured*** by the anonymous function. Ordinarily, the lifetime of a local variable is limited to execution of the block or statement with which it is associated ([§9.2.9.1](variables.md#9291-general)). However, the lifetime of a captured outer variable is extended at least until the delegate or expression tree created from the anonymous function becomes eligible for garbage collection.

> *Example*: In the example
>
> <!-- Example: {template:"standalone-console", name:"CapturedOuterVariables", inferOutput:true} -->
> ```csharp
> delegate int D();
>
> class Test
> {
>     static D F()
>     {
>         int x = 0;
>         D result = () => ++x;
>         return result;
>     }
>
>     static void Main()
>     {
>         D d = F();
>         Console.WriteLine(d());
>         Console.WriteLine(d());
>         Console.WriteLine(d());
>     }
> }
> ```
>
> the local variable `x` is captured by the anonymous function, and the lifetime of `x` is extended at least until the delegate returned from `F` becomes eligible for garbage collection. Since each invocation of the anonymous function operates on the same instance of `x`, the output of the example is:
>
> ```console
> 1
> 2
> 3
> ```
>
> *end example*

When a local variable or a value parameter is captured by a non-`static` anonymous function, the local variable or parameter is no longer considered to be a fixed variable ([§24.4](unsafe-code.md#244-fixed-and-moveable-variables)), but is instead considered to be a moveable variable. However, captured outer variables cannot be used in a `fixed` statement ([§24.7](unsafe-code.md#247-the-fixed-statement)), so the address of a captured outer variable cannot be taken.

> *Note*: Unlike an uncaptured variable, a captured local variable can be simultaneously exposed to multiple threads of execution. *end note*

#### 12.22.6.3 Instantiation of local variables

A local variable is considered to be ***instantiated*** when execution enters the scope of the variable.

> *Example*: For example, when the following method is invoked, the local variable `x` is instantiated and initialized three times—once for each iteration of the loop.
>
> <!-- Example: {template:"standalone-console-without-using", name:"InstantiationOfLocalVariables1", replaceEllipsis:true, expectedWarnings:["CS8321"]} -->
> ```csharp
> static void F()
> {
>     for (int i = 0; i < 3; i++)
>     {
>         int x = i * 2 + 1;
>         ...
>     }
> }
> ```
>
> However, moving the declaration of `x` outside the loop results in a single instantiation of `x`:
>
> <!-- Example: {template:"standalone-console-without-using", name:"InstantiationOfLocalVariables2", replaceEllipsis:true, expectedWarnings:["CS8321"]} -->
> ```csharp
> static void F()
> {
>     int x;
>     for (int i = 0; i < 3; i++)
>     {
>         x = i * 2 + 1;
>         ...
>     }
> }
> ```
>
> *end example*

When not captured, there is no way to observe exactly how often a local variable is instantiated—because the lifetimes of the instantiations are disjoint, it is possible for each instantiation to simply use the same storage location. However, when a non-`static` anonymous function captures a local variable, the effects of instantiation become apparent.

> *Example*: The example
>
> <!-- Example: {template:"standalone-console", name:"InstantiationOfLocalVariables3", inferOutput:true} -->
> ```csharp
> delegate void D();
> class Test
> {
>     static D[] F()
>     {
>         D[] result = new D[3];
>         for (int i = 0; i < 3; i++)
>         {
>             int x = i * 2 + 1;
>             result[i] = () => Console.WriteLine(x);
>         }
>         return result;
>     }
>
>     static void Main()
>     {
>         foreach (D d in F())
>         {
>             d();
>         }
>     }
> }
> ```
>
> produces the output:
>
> ```console
> 1
> 3
> 5
> ```
>
> However, when the declaration of `x` is moved outside the loop:
>
> <!-- Example: {template:"standalone-console", name:"InstantiationOfLocalVariables4", inferOutput:true} -->
> ```csharp
> delegate void D();
>
> class Test
> {
>     static D[] F()
>     {
>         D[] result = new D[3];
>         int x;
>         for (int i = 0; i < 3; i++)
>         {
>             x = i * 2 + 1;
>             result[i] = () => Console.WriteLine(x);
>         }
>         return result;
>    }
>
>    static void Main()
>    {
>        foreach (D d in F())
>        {
>            d();
>        }
>    }
> }
> ```
>
> the output is:
>
> ```console
> 5
> 5
> 5
> ```
>
> Note that a compiler is permitted (but not required) to optimize the three instantiations into a single delegate instance ([§10.7.2](conversions.md#1072-evaluation-of-anonymous-function-conversions-to-delegate-types)).
>
> *end example*

If a for-loop declares an iteration variable, that variable itself is considered to be declared outside of the loop.

> *Example*: Thus, if the example is changed to capture the iteration variable itself:
>
> <!-- Example: {template:"standalone-console", name:"InstantiationOfLocalVariables5", inferOutput:true} -->
> ```csharp
> delegate void D();
>
> class Test
> {
>     static D[] F()
>     {
>         D[] result = new D[3];
>         for (int i = 0; i < 3; i++)
>         {
>             result[i] = () => Console.WriteLine(i);
>         }
>         return result;
>    }
>
>    static void Main()
>    {
>        foreach (D d in F())
>        {
>            d();
>        }
>    }
> }
> ```
>
> only one instance of the iteration variable is captured, which produces the output:
>
> ```console
> 3
> 3
> 3
> ```
>
> *end example*

It is possible for non-`static` anonymous function delegates to share some captured variables yet have separate instances of others.

> *Example*: For example, if `F` is changed to
>
> <!-- Example: {template:"code-in-partial-class", name:"InstantiationOfLocalVariables6", ignoredWarnings:["CS8321"], inferOutput:true, additionalFiles:["Caller.cs"]} -->
> ```csharp
> static D[] F()
> {
>     D[] result = new D[3];
>     int x = 0;
>     for (int i = 0; i < 3; i++)
>     {
>         int y = 0;
>         result[i] = () => Console.WriteLine($"{++x} {++y}");
>     }
>     return result;
> }
> ```
>
> the three delegates capture the same instance of `x` but separate instances of `y`, and the output is:
>
> ```console
> 1 1
> 2 1
> 3 1
> ```
>
> *end example*

Separate non-`static` anonymous functions can capture the same instance of an outer variable.

> *Example*: In the example:
>
> <!-- Example: {template:"standalone-console", name:"InstantiationOfLocalVariables7", inferOutput:true} -->
> ```csharp
> delegate void Setter(int value);
> delegate int Getter();
>
> class Test
> {
>     static void Main()
>     {
>         int x = 0;
>         Setter s = (int value) => x = value;
>         Getter g = () => x;
>         s(5);
>         Console.WriteLine(g());
>         s(10);
>         Console.WriteLine(g());
>     }
> }
> ```
>
> the two anonymous functions capture the same instance of the local variable `x`, and they can thus “communicate” through that variable. The output of the example is:
>
> ```console
> 5
> 10
> ```
>
> *end example*

### 12.22.7 Evaluation of anonymous function expressions

An anonymous function `F` shall always be converted to a delegate type `D` or an expression-tree type `E`, either directly or through the execution of a delegate creation expression `new D(F)`. This conversion determines the result of the anonymous function, as described in [§10.7](conversions.md#107-anonymous-function-conversions).

### 12.22.8 Anonymous function type

The natural type of an anonymous function expression or method group is called an ***anonymous function type***. An anonymous function type represents a signature consisting of the parameter types and ref kinds, whether each parameter is required or optional, default values, `params` modifiers, and the return type and ref kind. An anonymous function type exists only at compile time and does not appear in source or metadata. Anonymous function expressions or method groups with the same signature have the same anonymous function type.

An anonymous function expression has a ***natural type*** if its parameter list is present, its parameter types are explicit, and its return type is either explicit or can be inferred ([§12.6.3.14](expressions.md#126314-inferred-return-type)). For this purpose, a non-async anonymous function whose body is an expression classified as nothing, or a block with no `return` statements specifying expressions, has inferred return type `void`.

A method group's natural type is determined by the scope-by-scope process below. Signature comparisons in that process include default values and `params` modifiers.

An anonymous function type is determined independently of a conversion. When a delegate type is needed, the corresponding delegate type is determined from this signature as specified below. In particular, that delegate type, not the anonymous function type, is used as the type of an implicitly typed local variable ([§13.6.2.2](statements.md#13622-implicitly-typed-local-variable-declarations)).

Consider the following:

```csharp
var parse1 = (string s) => int.Parse(s);
var parse2 = delegate (string s) { return int.Parse(s); };
```

In both cases, the corresponding delegate type is `Func<string, int>`, allowing `var` to be used.

Not all anonymous function expressions have a natural type, however. Consider the following:

```csharp
var parse3 = s => int.Parse(s); // error: type could not be inferred
```

An anonymous function expression having a natural type may be used in the context of a less-explicit type:

```csharp
object parse4 = (string s) => int.Parse(s);
Delegate parse5 = (string s) => int.Parse(s);
```

Method groups may also initialize implicitly typed local variables:

The following steps are taken to determine if a method group has a natural type; they involve going scope-by-scope and eliminating candidates that cannot succeed as early as possible (just as with overload resolution):

1. For each scope:
   1. Construct the set of all candidate methods:
      - For the initial scope, methods on the relevant type with arity matching the provided type arguments and satisfying constraints with the provided type arguments are in the set if they are static and the receiver is a type, or if they are non-static and the receiver is a value.
      - For subsequent scopes, extension methods in that scope that can be substituted with the provided type arguments and reduced using the value of the receiver while satisfying constraints are in the set.
   1. If there are no candidates in the given scope, proceed to the next scope.
   1. If the signatures of all the candidates do not match, then the method group doesn't have a natural type, and the process ends.
   1. Otherwise, the method group has the natural type corresponding to the common signature, and the process ends.
1. If the scopes are exhausted, then the method group doesn't have a natural type.

```csharp
var read = Console.Read;   // Just one overload; Func<int> inferred
var write = Console.Write; // error: multiple overloads, can't choose
```

An anonymous function type conversion to `LambdaExpression` or `Expression` ([§10.2.21](conversions.md#10221-anonymous-function-type-conversion)), when successfully realized, produces an expression tree of type `Expression<D>`, where `D` is the corresponding delegate type. Such realization requires an eligible lambda expression ([§10.7.3](conversions.md#1073-evaluation-of-lambda-expression-conversions-to-expression-tree-types)):

```csharp
LambdaExpression parseLambda = (string s) => int.Parse(s);
    // Expression<Func<string, int>>
Expression parseExpression = (string s) => int.Parse(s);
    // Expression<Func<string, int>>
```

Anonymous function types are used in a few specific contexts only:

- Implicit and explicit conversions.
- Method type inference ([§12.6.3](expressions.md#1263-type-inference)) and best common type ([§12.6.3.17](expressions.md#126317-finding-the-best-common-type-of-a-set-of-expressions)).
- The initializer *expression* in an *implicitly_typed_local_variable_declarator* ([§13.6.2.2](statements.md#13622-implicitly-typed-local-variable-declarations)).

The delegate type for the anonymous function or method group with parameter types `P1, ..., Pn` and return type `R` is, as follows:

- If any parameter or return value is not by value, or any parameter is optional or `params`, or there are more than 16 parameters, or any of the parameter types or return type are not valid type arguments (e.g., `(int* p) => { }`), then the delegate is a synthesized `internal` anonymous delegate type with a signature that matches the anonymous function or method group, and with parameter names `arg1, ..., argn`, or `arg` if a single parameter;
- If `R` is `void`, then the delegate type is `System.Action<P1, ..., Pn>`;
- Otherwise, the delegate type is `System.Func<P1, ..., Pn, R>`.

> *Note*: A future version of this specification might allow more signatures to bind to `System.Action<>` and `System.Func<>` types (e.g., if `ref struct` types are allowed type arguments). *end note*

If two anonymous functions or method groups in the same compilation require synthesized delegate types with the same parameter types and modifiers (including `params`), corresponding parameters that are either both required or both optional with the same default values, and the same return type and modifiers, the compiler shall use the same synthesized delegate type. Parameter names do not affect this comparison.

> *Example*: Explicit return types can provide bounds even when parameter types have not yet been inferred. Anonymous function types can also provide bounds when there is no target delegate type:
>
> <!-- Example: {template:"standalone-console", name:"NaturalFunctionTypeInference", expectedOutput:["0", "3", "4", "3", "5", "Lambda", "7"]} -->
> ```csharp
> class Program
> {
>     static T Apply<T>(Func<T, T> transform) => transform(default(T));
>     static T Identity<T>(T value) => value;
>     static T AsTree<T>(T value) where T : Expression => value;
>     static T Choose<T>(T first, T second) => first;
>     static int GetValue() => 4;
>
>     static void Main()
>     {
>         Console.WriteLine(Apply(int (value) => value));
>         Console.WriteLine(Identity(() => 3)());
>         Console.WriteLine(Identity(GetValue)());
>
>         var functions = new[]
>         {
>             (string text) => text.Length,
>             (string text) => int.Parse(text)
>         };
>         Console.WriteLine(functions[0]("abc"));
>         Console.WriteLine(functions[1]("5"));
>
>         Console.WriteLine(AsTree(() => 1).NodeType);
>         Func<object> first = () => 7;
>         Console.WriteLine(Choose(first, () => 8)());
>     }
> }
> ```
>
> The first invocation infers `T` as `int` from the explicit return type. The unconstrained `Identity` invocations infer `Func<int>`, and the array has element type `Func<string, int>`. The constraint on `AsTree` causes inference of `Expression<Func<int>>` instead of `Func<int>`. The ordinary delegate bound in `Choose` takes precedence over the anonymous function type bound.
>
> *end example*

### 12.22.9 Implementation Example

**This subclause is informative.**

This subclause describes a possible implementation of anonymous function conversions in terms of other C# constructs. The implementation described here is based on the same principles used by a commercial C# compiler, but it is by no means a mandated implementation, nor is it the only one possible. It only briefly mentions conversions to expression trees, as their exact semantics are outside the scope of this specification.

The remainder of this subclause gives several examples of code that contains anonymous functions with different characteristics. For each example, a corresponding translation to code that uses only other C# constructs is provided. In the examples, the identifier `D` is assumed by represent the following delegate type:

```csharp
public delegate void D();
```

The simplest form of an anonymous function is one that captures no outer variables:

<!-- Example: {template:"standalone-lib", name:"AnonFunctionImplementationExample1"} -->
```csharp
delegate void D();

class Test
{
    static void F()
    {
        D d = () => Console.WriteLine("test");
    }
}
```

This can be translated to a delegate instantiation that references a compiler-generated static method in which the code of the anonymous function is placed:

<!-- Example: {template:"standalone-lib", name:"AnonFunctionImplementationExample2"} -->
```csharp
delegate void D();

class Test
{
    static void F()
    {
        D d = new D(__Method1);
    }

    static void __Method1()
    {
        Console.WriteLine("test");
    }
}
```

In the following example, the anonymous function references instance members of `this`:

<!-- Example: {template:"standalone-lib", name:"AnonFunctionImplementationExample3", ignoredWarnings:["CS0649"]} -->
```csharp
delegate void D();

class Test
{
    int x;

    void F()
    {
        D d = () => Console.WriteLine(x);
    }
}
```

This can be translated to a compiler-generated instance method containing the code of the anonymous function:

<!-- Example: {template:"standalone-lib", name:"AnonFunctionImplementationExample4", ignoredWarnings:["CS0649"]} -->
```csharp
delegate void D();

class Test
{
   int x;

   void F()
   {
       D d = new D(__Method1);
   }

   void __Method1()
   {
       Console.WriteLine(x);
   }
}
```

In this example, the anonymous function captures a local variable:

<!-- Example: {template:"standalone-lib", name:"AnonFunctionImplementationExample5"} -->
```csharp
delegate void D();

class Test
{
    void F()
    {
        int y = 123;
        D d = () => Console.WriteLine(y);
    }
}
```

The lifetime of the local variable must now be extended to at least the lifetime of the anonymous function delegate. This can be achieved by “hoisting” the local variable into a field of a compiler-generated class. Instantiation of the local variable ([§12.22.6.3](expressions.md#122263-instantiation-of-local-variables)) then corresponds to creating an instance of the compiler-generated class, and accessing the local variable corresponds to accessing a field in the instance of the compiler-generated class. Furthermore, the anonymous function becomes an instance method of the compiler-generated class:

<!-- Example: {template:"standalone-lib", name:"AnonFunctionImplementationExample6"} -->
```csharp
delegate void D();

class Test
{
    void F()
    {
        __Locals1 __locals1 = new __Locals1();
        __locals1.y = 123;
        D d = new D(__locals1.__Method1);
    }

    class __Locals1
    {
        public int y;

        public void __Method1()
        {
            Console.WriteLine(y);
        }
    }
}
```

Finally, the following anonymous function captures `this` as well as two local variables with different lifetimes:

<!-- Example: {template:"standalone-lib", name:"AnonFunctionImplementationExample7", ignoredWarnings:["CS0649"]} -->
```csharp
delegate void D();

class Test
{
   int x;

   void F()
   {
       int y = 123;
       for (int i = 0; i < 10; i++)
       {
           int z = i * 2;
           D d = () => Console.WriteLine(x + y + z);
       }
   }
}
```

Here, a compiler-generated class is created for each block in which locals are captured such that the locals in the different blocks can have independent lifetimes. An instance of `__Locals2`, the compiler-generated class for the inner block, contains the local variable `z` and a field that references an instance of `__Locals1`. An instance of `__Locals1`, the compiler-generated class for the outer block, contains the local variable `y` and a field that references `this` of the enclosing function member. With these data structures, it is possible to reach all captured outer variables through an instance of `__Local2`, and the code of the anonymous function can thus be implemented as an instance method of that class.

<!-- Example: {template:"standalone-lib", name:"AnonFunctionImplementationExample8", ignoredWarnings:["CS0649"]} -->
```csharp
delegate void D();

class Test
{
    int x;

    void F()
    {
        __Locals1 __locals1 = new __Locals1();
        __locals1.__this = this;
        __locals1.y = 123;
        for (int i = 0; i < 10; i++)
        {
            __Locals2 __locals2 = new __Locals2();
            __locals2.__locals1 = __locals1;
            __locals2.z = i * 2;
            D d = new D(__locals2.__Method1);
        }
    }

    class __Locals1
    {
        public Test __this;
        public int y;
    }

    class __Locals2
    {
        public __Locals1 __locals1;
        public int z;

        public void __Method1()
        {
            Console.WriteLine(__locals1.__this.x + __locals1.y + z);
        }
    }
}
```

The same technique applied here to capture local variables can also be used when converting anonymous functions to expression trees: references to the compiler-generated objects can be stored in the expression tree, and access to the local variables can be represented as field accesses on these objects. The advantage of this approach is that it allows the “lifted” local variables to be shared between delegates and expression trees.

**End of informative text.**

## 12.23 Query expressions

### 12.23.1 General

***Query expressions*** provide a language-integrated syntax for queries that is similar to relational and hierarchical query languages such as SQL and XQuery.

A type parameter shall not be used as the source expression of a query expression.

```ANTLR
query_expression
    : from_clause query_body
    ;

from_clause
    : 'from' type? identifier 'in' expression
    ;

query_body
    : query_body_clause* select_or_group_clause query_continuation?
    ;

query_body_clause
    : from_clause
    | let_clause
    | where_clause
    | join_clause
    | join_into_clause
    | orderby_clause
    ;

let_clause
    : 'let' identifier '=' expression
    ;

where_clause
    : 'where' boolean_expression
    ;

join_clause
    : 'join' type? identifier 'in' expression 'on' expression
      'equals' expression
    ;

join_into_clause
    : 'join' type? identifier 'in' expression 'on' expression
      'equals' expression 'into' identifier
    ;

orderby_clause
    : 'orderby' orderings
    ;

orderings
    : ordering (',' ordering)*
    ;

ordering
    : expression ordering_direction?
    ;

ordering_direction
    : 'ascending'
    | 'descending'
    ;

select_or_group_clause
    : select_clause
    | group_clause
    ;

select_clause
    : 'select' expression
    ;

group_clause
    : 'group' expression 'by' expression
    ;

query_continuation
    : 'into' identifier query_body
    ;
```

A query expression begins with a `from` clause and ends with either a `select` or `group` clause. The initial `from` clause may be followed by zero or more `from`, `let`, `where`, `join` or `orderby` clauses. Each `from` clause is a generator introducing a ***range variable*** that ranges over the elements of a ***sequence***. Each `let` clause introduces a range variable representing a value computed by means of previous range variables. Each `where` clause is a filter that excludes items from the result. Each `join` clause compares specified keys of the source sequence with keys of another sequence, yielding matching pairs. Each `orderby` clause reorders items according to specified criteria.The final `select` or `group` clause specifies the shape of the result in terms of the range variables. Finally, an `into` clause can be used to “splice” queries by treating the results of one query as a generator in a subsequent query.

### 12.23.2 Ambiguities in query expressions

Query expressions use a number of contextual keywords ([§6.4.4](lexical-structure.md#644-keywords)): `ascending`, `by`, `descending`, `equals`, `from`, `group`, `into`, `join`, `let`, `on`, `orderby`, `select` and `where`.

To avoid ambiguities that could arise from the use of these identifiers both as keywords and simple names these identifiers are considered keywords anywhere within a query expression, unless they are prefixed with “`@`” ([§6.4.4](lexical-structure.md#644-keywords)) in which case they are considered identifiers. For this purpose, a query expression is any expression that starts with “`from` *identifier*” followed by any token except “`;`”, “`=`” or “`,`”.

### 12.23.3 Query expression translation

#### 12.23.3.1 General

The C# language does not specify the execution semantics of query expressions. Rather, query expressions are translated into invocations of methods that adhere to the query-expression pattern ([§12.23.4](expressions.md#12234-the-query-expression-pattern)). Specifically, query expressions are translated into invocations of methods named `Where`, `Select`, `SelectMany`, `Join`, `GroupJoin`, `OrderBy`, `OrderByDescending`, `ThenBy`, `ThenByDescending`, `GroupBy`, and `Cast`. These methods are expected to have particular signatures and return types, as described in [§12.23.4](expressions.md#12234-the-query-expression-pattern). These methods may be instance methods of the object being queried or extension methods that are external to the object. These methods implement the actual execution of the query.

The translation from query expressions to method invocations is a syntactic mapping that occurs before any type binding or overload resolution has been performed. Following translation of query expressions, the resulting method invocations are processed as regular method invocations, and this may in turn uncover compile time errors. These error conditions include, but are not limited to, methods that do not exist, arguments of the wrong types, and generic methods where type inference fails.

A query expression is processed by repeatedly applying the following translations until no further reductions are possible. The translations are listed in order of application: each section assumes that the translations in the preceding sections have been performed exhaustively, and once exhausted, a section will not later be revisited in the processing of the same query expression.

It is a compile time error for a query expression to include an assignment to a range variable, or the use of a range variable as an argument for a reference or output parameter.

Certain translations inject range variables with *transparent identifiers* denoted by \*. These are described further in [§12.23.3.8](expressions.md#122338-transparent-identifiers).

#### 12.23.3.2 Query expressions with continuations

A query expression with a continuation following its query body

```csharp
from «x1» in «e1» «b1» into «x2» «b2»
```

is translated into

```csharp
from «x2» in ( from «x1» in «e1» «b1» ) «b2»
```

The translations in the following sections assume that queries have no continuations.

> *Example*: The example:
>
> ```csharp
> from c in customers
> group c by c.Country into g
> select new { Country = g.Key, CustCount = g.Count() }
> ```
>
> is translated into:
>
> ```csharp
> from g in
>    (from c in customers
>    group c by c.Country)
> select new { Country = g.Key, CustCount = g.Count() }
> ```
>
> the final translation of which is:
>
> ```csharp
> customers.
> GroupBy(c => c.Country).
> Select(g => new { Country = g.Key, CustCount = g.Count() })
> ```
>
> *end example*

#### 12.23.3.3 Explicit range variable types

A `from` clause that explicitly specifies a range variable type

```csharp
from «T» «x» in «e»
```

is translated into

```csharp
from «x» in ( «e» ) . Cast < «T» > ( )
```

A `join` clause that explicitly specifies a range variable type

```csharp
join «T» «x» in «e» on «k1» equals «k2»
```

is translated into

```csharp
join «x» in ( «e» ) . Cast < «T» > ( ) on «k1» equals «k2»
```

The translations in the following sections assume that queries have no explicit range variable types.

> *Example*: The example
>
> ```csharp
> from Customer c in customers
> where c.City == "London"
> select c
> ```
>
> is translated into
>
> ```csharp
> from c in (customers).Cast<Customer>()
> where c.City == "London"
> select c
> ```
>
> the final translation of which is
>
> ```csharp
> customers.
> Cast<Customer>().
> Where(c => c.City == "London")
> ```
>
> *end example*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Note*: Explicit range variable types are useful for querying collections that implement the non-generic `IEnumerable` interface, but not the generic `IEnumerable<T>` interface. In the example above, this would be the case if customers were of type `ArrayList`. *end note*

#### 12.23.3.4 Degenerate query expressions

A query expression of the form

```csharp
from «x» in «e» select «x»
```

is translated into

```csharp
( «e» ) . Select ( «x» => «x» )
```

> *Example*: The example
>
> ```csharp
> from c in customers
> select c
> ```
>
> is translated into
>
> ```csharp
> (customers).Select(c => c)
> ```
>
> *end example*

A degenerate query expression is one that trivially selects the elements of the source.

> *Note*: Later phases of the translation ([§12.23.3.6](expressions.md#122336-select-clauses) and [§12.23.3.7](expressions.md#122337-group-clauses)) remove degenerate queries introduced by other translation steps by replacing them with their source. It is important, however, to ensure that the result of a query expression is never the source object itself. Otherwise, returning the result of such a query might inadvertently expose private data (e.g., an element array) to a caller. Therefore this step protects degenerate queries written directly in source code by explicitly calling `Select` on the source. It is then up to the implementers of `Select` and other query operators to ensure that these methods never return the source object itself. *end note*

#### 12.23.3.5 From, let, where, join and orderby clauses

A query expression with a second `from` clause followed by a `select` clause

```csharp
from «x1» in «e1»  
from «x2» in «e2»  
select «v»
```

is translated into

```csharp
( «e1» ) . SelectMany( «x1» => «e2» , ( «x1» , «x2» ) => «v» )
```

> *Example*: The example
>
> ```csharp
> from c in customers
> from o in c.Orders
> select new { c.Name, o.OrderID, o.Total }
> ```
>
> is translated into
>
> ```csharp
> (customers).
> SelectMany(c => c.Orders,
> (c,o) => new { c.Name, o.OrderID, o.Total }
> )
> ```
>
> *end example*

A query expression with a second `from` clause followed by a query body `Q` containing a non-empty set of query body clauses:

```csharp
from «x1» in «e1»
from «x2» in «e2»
Q
```

is translated into

```csharp
from * in («e1») . SelectMany( «x1» => «e2» ,
                              ( «x1» , «x2» ) => new { «x1» , «x2» } )
Q
```

> *Example*: The example
>
> ```csharp
> from c in customers
> from o in c.Orders
> orderby o.Total descending
> select new { c.Name, o.OrderID, o.Total }
> ```
>
> is translated into
>
> ```csharp
> from * in (customers).
>    SelectMany(c => c.Orders, (c,o) => new { c, o })
> orderby o.Total descending
> select new { c.Name, o.OrderID, o.Total }
> ```
>
> the final translation of which is
>
> ```csharp
> customers.
> SelectMany(c => c.Orders, (c,o) => new { c, o }).
> OrderByDescending(x => x.o.Total).
> Select(x => new { x.c.Name, x.o.OrderID, x.o.Total })
> ```
>
> where `x` is a compiler-generated identifier that is otherwise invisible and inaccessible.
>
> *end example*

A `let` expression along with its preceding `from` clause:

```csharp
from «x» in «e»  
let «y» = «f»  
...
```

is translated into

```csharp
from * in ( «e» ) . Select ( «x» => new { «x» , «y» = «f» } )  
...
```

> *Example*: The example
>
> ```csharp
> from o in orders
> let t = o.Details.Sum(d => d.UnitPrice * d.Quantity)
> where t >= 1000
> select new { o.OrderID, Total = t }
> ```
>
> is translated into
>
> ```csharp
> from * in (orders).Select(
>     o => new { o, t = o.Details.Sum(d => d.UnitPrice * d.Quantity) })
> where t >= 1000
> select new { o.OrderID, Total = t }
> ```
>
> the final translation of which is
>
> ```csharp
> orders
>     .Select(o => new { o, t = o.Details.Sum(d => d.UnitPrice * d.Quantity) })
>     .Where(x => x.t >= 1000)
>     .Select(x => new { x.o.OrderID, Total = x.t })
> ```
>
> where `x` is a compiler-generated identifier that is otherwise invisible and inaccessible.
>
> *end example*

A `where` expression along with its preceding `from` clause:

```csharp
from «x» in «e»  
where «f»  
...
```

is translated into

```csharp
from «x» in ( «e» ) . Where ( «x» => «f» )  
...
```

A `join` clause immediately followed by a `select` clause

```csharp
from «x1» in «e1»  
join «x2» in «e2» on «k1» equals «k2»  
select «v»
```

is translated into

```csharp
( «e1» ) . Join( «e2» , «x1» => «k1» , «x2» => «k2» , ( «x1» , «x2» ) => «v» )
```

> *Example*: The example
>
> ```csharp
> from c in customers
> join o in orders on c.CustomerID equals o.CustomerID
> select new { c.Name, o.OrderDate, o.Total }
> ```
>
> is translated into
>
> ```csharp
> (customers).Join(
>    orders,
>    c => c.CustomerID, o => o.CustomerID,
>    (c, o) => new { c.Name, o.OrderDate, o.Total })
> ```
>
> *end example*

A `join` clause followed by a query body clause:

```csharp
from «x1» in «e1»  
join «x2» in «e2» on «k1» equals «k2»  
...
```

is translated into

```csharp
from * in ( «e1» ) . Join(  
«e2» , «x1» => «k1» , «x2» => «k2» ,
( «x1» , «x2» ) => new { «x1» , «x2» })  
...
```

A `join`-`into` clause immediately followed by a `select` clause

```csharp
from «x1» in «e1»  
join «x2» in «e2» on «k1» equals «k2» into «g»  
select «v»
```

is translated into

```csharp
( «e1» ) . GroupJoin( «e2» , «x1» => «k1» , «x2» => «k2» ,
                     ( «x1» , «g» ) => «v» )
```

A `join into` clause followed by a query body clause

```csharp
from «x1» in «e1»  
join «x2» in «e2» on «k1» equals «k2» into *g»  
...
```

is translated into

```csharp
from * in ( «e1» ) . GroupJoin(  
   «e2» , «x1» => «k1» , «x2» => «k2» , ( «x1» , «g» ) => new { «x1» , «g» })
...
```

> *Example*: The example
>
> ```csharp
> from c in customers
> join o in orders on c.CustomerID equals o.CustomerID into co
> let n = co.Count()
> where n >= 10
> select new { c.Name, OrderCount = n }
> ```
>
> is translated into
>
> ```csharp
> from * in (customers).GroupJoin(
>     orders,
>     c => c.CustomerID,
>     o => o.CustomerID,
>     (c, co) => new { c, co })
> let n = co.Count()
> where n >= 10
> select new { c.Name, OrderCount = n }
> ```
>
> the final translation of which is
>
> ```csharp
> customers
>     .GroupJoin(
>         orders,
>         c => c.CustomerID,
>         o => o.CustomerID,
>         (c, co) => new { c, co })
>     .Select(x => new { x, n = x.co.Count() })
>     .Where(y => y.n >= 10)
>     .Select(y => new { y.x.c.Name, OrderCount = y.n })
> ```
>
> where `x` and `y` are compiler-generated identifiers that are otherwise invisible and inaccessible.
>
> *end example*

An `orderby` clause and its preceding `from` clause:

```csharp
from «x» in «e»  
orderby «k1» , «k2» , ... , «kn»  
...
```

is translated into

```csharp
from «x» in ( «e» ) .
OrderBy ( «x» => «k1» ) .
ThenBy ( «x» => «k2» ) .
... .
ThenBy ( «x» => «kn» )
...
```

If an `ordering` clause specifies a descending direction indicator, an invocation of `OrderByDescending` or `ThenByDescending` is produced instead.

> *Example*: The example
>
> ```csharp
> from o in orders
> orderby o.Customer.Name, o.Total descending
> select o
> ```
>
> has the final translation
>
> ```csharp
> (orders)
>     .OrderBy(o => o.Customer.Name)
>     .ThenByDescending(o => o.Total)
> ```
>
> *end example*

The following translations assume that there are no `let`, `where`, `join` or `orderby` clauses, and no more than the one initial `from` clause in each query expression.

#### 12.23.3.6 Select clauses

A query expression of the form

```csharp
from «x» in «e» select «v»
```

is translated into

```csharp
( «e» ) . Select ( «x» => «v» )
```

except when `«v»` is the identifier `«x»`, the translation is simply

```csharp
( «e» )
```

> *Example*: The example
>
> ```csharp
> from c in customers.Where(c => c.City == "London")
> select c
> ```
>
> is simply translated into
>
> ```csharp
> (customers).Where(c => c.City == "London")
> ```
>
> *end example*

#### 12.23.3.7 Group clauses

A `group` clause

```csharp
from «x» in «e» group «v» by «k»
```

is translated into

```csharp
( «e» ) . GroupBy ( «x» => «k» , «x» => «v» )
```

except when `«v»` is the identifier `«x»`, the translation is

```csharp
( «e» ) . GroupBy ( «x» => «k» )
```

> *Example*: The example
>
> ```csharp
> from c in customers
> group c.Name by c.Country
> ```
>
> is translated into
>
> ```csharp
> (customers).GroupBy(c => c.Country, c => c.Name)
> ```
>
> *end example*

#### 12.23.3.8 Transparent identifiers

Certain translations inject range variables with ***transparent identifier***s denoted by `*`. Transparent identifiers exist only as an intermediate step in the query-expression translation process.

When a query translation injects a transparent identifier, further translation steps propagate the transparent identifier into anonymous functions and anonymous object initializers. In those contexts, transparent identifiers have the following behavior:

- When a transparent identifier occurs as a parameter in an anonymous function, the members of the associated anonymous type are automatically in scope in the body of the anonymous function.
- When a member with a transparent identifier is in scope, the members of that member are in scope as well.
- When a transparent identifier occurs as a member declarator in an anonymous object initializer, it introduces a member with a transparent identifier.

In the translation steps described above, transparent identifiers are always introduced together with anonymous types, with the intent of capturing multiple range variables as members of a single object. An implementation of C# is permitted to use a different mechanism than anonymous types to group together multiple range variables. The following translation examples assume that anonymous types are used, and shows one possible translation of transparent identifiers.

> *Example*: The example
>
> ```csharp
> from c in customers
> from o in c.Orders
> orderby o.Total descending
> select new { c.Name, o.Total }
> ```
>
> is translated into
>
> ```csharp
> from * in (customers).SelectMany(c => c.Orders, (c,o) => new { c, o })
> orderby o.Total descending
> select new { c.Name, o.Total }
> ```
>
> which is further translated into
>
> ```csharp
> customers
>     .SelectMany(c => c.Orders, (c,o) => new { c, o })
>     .OrderByDescending(* => o.Total)
>     .Select(\* => new { c.Name, o.Total })
> ```
>
> which, when transparent identifiers are erased, is equivalent to
>
> ```csharp
> customers
>     .SelectMany(c => c.Orders, (c,o) => new { c, o })
>     .OrderByDescending(x => x.o.Total)
>     .Select(x => new { x.c.Name, x.o.Total })
> ```
>
> where `x` is a compiler-generated identifier that is otherwise invisible and inaccessible.
>
> The example
>
> ```csharp
> from c in customers
> join o in orders on c.CustomerID equals o.CustomerID
> join d in details on o.OrderID equals d.OrderID
> join p in products on d.ProductID equals p.ProductID
> select new { c.Name, o.OrderDate, p.ProductName }
> ```
>
> is translated into
>
> ```csharp
> from * in (customers).Join(
>     orders,
>     c => c.CustomerID,
>     o => o.CustomerID,
>     (c, o) => new { c, o })
> join d in details on o.OrderID equals d.OrderID
> join p in products on d.ProductID equals p.ProductID
> select new { c.Name, o.OrderDate, p.ProductName }
> ```
>
> which is further reduced to
>
> ```csharp
> customers
>     .Join(orders, c => c.CustomerID,
>         o => o.CustomerID, (c, o) => new { c, o })
>     .Join(details, * => o.OrderID, d => d.OrderID, (*, d) => new { *, d })
>     .Join(products, * => d.ProductID, p => p.ProductID,
>         (*, p) => new { c.Name, o.OrderDate, p.ProductName })
> ```
>
> the final translation of which is
>
> ```csharp
> customers
>     .Join(orders, c => c.CustomerID,
>         o => o.CustomerID, (c, o) => new { c, o })
>     .Join(details, x => x.o.OrderID, d => d.OrderID, (x, d) => new { x, d })
>     .Join(products, y => y.d.ProductID, p => p.ProductID,
>         (y, p) => new { y.x.c.Name, y.x.o.OrderDate, p.ProductName })
> ```
>
> where `x` and `y` are compiler-generated identifiers that are otherwise invisible and inaccessible.
> *end example*

### 12.23.4 The query-expression pattern

The ***Query-expression pattern*** establishes a pattern of methods that types can implement to support query expressions.

A generic type `C<T>` supports the query-expression-pattern if its public member methods and the publicly accessible extension methods could be replaced by the following class definition. The members and accessible extension methods is referred to as the “shape” of a generic type `C<T>`. A generic type is used in order to illustrate the proper relationships between parameter and return types, but it is possible to implement the pattern for non-generic types as well.

<!-- Example: {template:"standalone-lib-without-using", name:"Query-expressionPattern", replaceEllipsis:true, customEllipsisReplacements:["return default;","return default;","return default;","return default;","return default;","return default;","return default;","return default;","return default;","return default;","return default;","return default;"]} -->
```csharp
delegate R Func<T1,R>(T1 arg1);
delegate R Func<T1,T2,R>(T1 arg1, T2 arg2);

class C
{
    public C<T> Cast<T>() { ... }
}

class C<T> : C
{
    public C<T> Where(Func<T,bool> predicate) { ... }
    public C<U> Select<U>(Func<T,U> selector) { ... }
    public C<V> SelectMany<U,V>(Func<T,C<U>> selector,
        Func<T,U,V> resultSelector) { ... }
    public C<V> Join<U,K,V>(C<U> inner, Func<T,K> outerKeySelector,
        Func<U,K> innerKeySelector, Func<T,U,V> resultSelector) { ... }
    public C<V> GroupJoin<U,K,V>(C<U> inner, Func<T,K> outerKeySelector,
        Func<U,K> innerKeySelector, Func<T,C<U>,V> resultSelector) { ... }
    public O<T> OrderBy<K>(Func<T,K> keySelector) { ... }
    public O<T> OrderByDescending<K>(Func<T,K> keySelector) { ... }
    public C<G<K,T>> GroupBy<K>(Func<T,K> keySelector) { ... }
    public C<G<K,E>> GroupBy<K,E>(Func<T,K> keySelector,
        Func<T,E> elementSelector) { ... }
}

class O<T> : C<T>
{
    public O<T> ThenBy<K>(Func<T,K> keySelector) { ... }
    public O<T> ThenByDescending<K>(Func<T,K> keySelector) { ... }
}

class G<K,T> : C<T>
{
    public K Key { get; }
}
```

The methods above use the generic delegate types `Func<T1, R>` and `Func<T1, T2, R>`, but they could equally well have used other delegate or expression-tree types with the same relationships in parameter and return types.

> *Note*: The recommended relationship between `C<T>` and `O<T>` that ensures that the `ThenBy` and `ThenByDescending` methods are available only on the result of an `OrderBy` or `OrderByDescending`. *end note*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Note*: The recommended shape of the result of `GroupBy`—a sequence of sequences, where each inner sequence has an additional `Key` property. *end note*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Note*: Because query expressions are translated to method invocations by means of a syntactic mapping, types have considerable flexibility in how they implement any or all of the query-expression pattern. For example, the methods of the pattern can be implemented as instance methods or as extension methods because the two have the same invocation syntax, and the methods can request delegates or expression trees because anonymous functions are convertible to both. Types implementing only some of the query expression pattern support only query expression translations that map to the methods that type supports. *end note*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Note*: The `System.Linq` namespace provides an implementation of the query-expression pattern for any type that implements the `System.Collections.Generic.IEnumerable<T>` interface. *end note*

## 12.24 Assignment operators

### 12.24.1 General

```ANTLR
assignment
    : deconstructing_assignment
    | simple_assignment
    | compound_assignment
    | ref_assignment
    | null_conditional_assignment
    ;
```

If the input can be syntactically recognised as both a *deconstructing_assignment* and any of the other alternatives then the *deconstructing_assignment* shall be chosen.

> *Note*: ANTLR grammar semantics enforce this requirement due to the ordering of the alternatives. *Semantically* there is no overlap between the alternatives; this is a syntactic disambiguation.

The *simple_assignment* and *compound_assignment* expressions assign a new value to a variable, a property, or an indexer element. Event assignment ([§12.24.6](expressions.md#12246-event-assignment)), a subset of *compound_assignment*, assigns a new value to an event. The *ref_assignment* expression assigns a variable reference ([§9.5](variables.md#95-variable-references)) to a reference variable ([§9.7](variables.md#97-reference-variables-and-returns)). The *deconstructing_assignment* assigns values to the non-discard targets of a *deconstructor*. A *null_conditional_assignment* performs simple, compound, or null-coalescing assignment within a null-conditional access.

The target of a *simple_assignment*, *ref_assignment*, or any target of a *deconstructing_assignment* may be a discard ([§9.2.9.2](variables.md#9292-discards)). The left operand of a *compound_assignment* shall not be a discard. When the left operand of an assignment is a discard, the corresponding right-side expression is evaluated but no value is stored.

Each of the alternatives takes the same general form of `l <op> r`, where `<op>` is an ***assignment operator***.
The assignment operators are right-associative, meaning that operations are grouped from right to left.

> *Example*: An expression of the form `a = b = c` is evaluated as `a = (b = c)`. *end example*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Note*: As specified in event assignment [§12.24.6](expressions.md#12246-event-assignment) when the left operand of the `+=` and `-=` operators is classified as an event access the *compound_assignment* does not yield a value and so an expression of the form `e1 += e2 += f` where `e1` and `e2` are event accesses is invalid and not right-associative.

### 12.24.2 Simple assignment

```ANTLR
simple_assignment
    : unary_expression '=' expression
    ;
```

In a simple assignment the `=` operator is called the ***simple assignment operator***. When the left operand is not a discard, the expression assigns the value of the right operand to the variable, property, or indexer element given by the left operand. When the left operand is a discard, the right operand is evaluated but no value is stored. The left operand of the simple assignment operator can also be an event access as described in [§15.8.2](classes.md#1582-field-like-events).

If the left operand of a simple assignment is of the form `E.P` or `E[Eᵢ]` where `E` has the compile-time type `dynamic`, then the assignment is dynamically bound ([§12.3.3](expressions.md#1233-dynamic-binding)). In this case, the compile-time type of the assignment expression is `dynamic`, and the resolution described below will take place at run-time based on the run-time type of `E`. If the left operand is of the form `E[Eᵢ]` where at least one element of `Eᵢ` has the compile-time type `dynamic`, and the compile-time type of `E` is not an array, the resulting indexer access is dynamically bound, but with limited compile-time checking ([§12.6.5](expressions.md#1265-compile-time-checking-of-dynamic-member-invocation)).

The type of a simple assignment `x = y` is the type of an assignment to `x` of `y`, which is recursively determined as follows:

- If `x` is classified as a variable, the variable is not `readonly`, `x` has a type `T`, and `y` has an implicit conversion to `T`, then the assignment has the type `T`.
- Otherwise, if `x` is classified as an implicitly typed variable (i.e. an implicitly typed declaration expression) and `y` has a type `T`, then the inferred type of the variable is `T`, and the assignment has the type `T`.
- Otherwise, if `x` is classified as a property or indexer access, the property or indexer has an accessible set or init accessor, `x` has a type `T`, and `y` has an implicit conversion to `T`, then the assignment has the type `T`.
- Otherwise the assignment is not valid and a binding-time error occurs.

The run-time processing of a simple assignment of the form `x = y` with type `T` is performed as an assignment to `x` of `y` with type `T`, which consists of the following recursive steps:

- `x` is evaluated if it was not already.
- If `x` is classified as a variable, `y` is evaluated and, if required, converted to `T` through an implicit conversion ([§10.2](conversions.md#102-implicit-conversions)).
  - If the variable given by `x` is an array element of a *reference_type*, a run-time check is performed to ensure that the value computed for `y` is compatible with the array instance of which `x` is an element. The check succeeds if `y` is `null`, or if an implicit reference conversion ([§10.2.8](conversions.md#1028-implicit-reference-conversions)) exists from the type of the instance referenced by `y` to the actual element type of the array instance containing `x`. Otherwise, a `System.ArrayTypeMismatchException` is thrown.
  - The value resulting from the evaluation and conversion of `y` is stored into the location given by the evaluation of `x`, and is yielded as a result of the assignment.
- If `x` is classified as a property or indexer access:
  - `y` is evaluated and, if required, converted to `T` through an implicit conversion ([§10.2](conversions.md#102-implicit-conversions)).
  - The set or init accessor of `x` is invoked with the value resulting from the evaluation and conversion of `y` as its value argument.
  - The value resulting from the evaluation and conversion of `y` is yielded as the result of the simple assignment expression.

> *Note*: if the compile time type of `x` is `dynamic` and there is an implicit conversion from the compile time type of `y` to `dynamic`, no runtime resolution is required. *end note*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Note*: The array co-variance rules ([§17.6](arrays.md#176-array-covariance)) permit a value of an array type `A[]` to be a reference to an instance of an array type `B[]`, provided an implicit reference conversion exists from `B` to `A`. Because of these rules, assignment to an array element of a *reference_type* requires a run-time check to ensure that the value being assigned is compatible with the array instance. In the example
>
> <!-- Example: {template:"standalone-console", name:"SimpleAssignment1", expectedException:"ArrayTypeMismatchException"} -->
> ```csharp
> string[] sa = new string[10];
> object[] oa = sa;
> oa[0] = null;              // OK
> oa[1] = "Hello";           // OK
> oa[2] = new ArrayList();   // ArrayTypeMismatchException
> ```
>
> the last assignment causes a `System.ArrayTypeMismatchException` to be thrown because a reference to an `ArrayList` cannot be stored in an element of a `string[]`.
>
> *end note*

When a property or indexer declared in a *struct_type* is the target of an assignment, the instance expression associated with the property or indexer access shall be classified as a variable. If the instance expression is classified as a value, a binding-time error occurs.

> *Note*: Because of [§12.8.7](expressions.md#1287-member-access), the same rule also applies to fields. *end note*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Example*: Given the declarations:
>
> <!-- Example: {template:"standalone-lib", name:"SimpleAssignment2"} -->
> <!-- Maintenance Note: A version of these types exists in additional-files as "PointStruct.cs" and "RectangleStruct.cs". As such, certain changes to this type definition might need to be reflected in that file, in which case, *all* examples using that file should be tested. -->
> ```csharp
> struct Point
> {
>     int x, y;
>
>     public Point(int x, int y)
>     {
>         this.x = x;
>         this.y = y;
>     }
>
>     public int X
>     {
>         get { return x; }
>         set { x = value; }
>     }
>
>     public int Y
>     {
>         get { return y; }
>         set { y = value; }
>     }
> }
>
> struct Rectangle
> {
>     Point a, b;
>
>     public Rectangle(Point a, Point b)
>     {
>         this.a = a;
>         this.b = b;
>     }
>
>     public Point A
>     {
>         get { return a; }
>         set { a = value; }
>     }
>
>     public Point B
>     {
>         get { return b; }
>         set { b = value; }
>     }
> }
> ```
>
> in the example
>
> <!-- Example: {template:"standalone-console", name:"SimpleAssignment3", additionalFiles:["PointStruct.cs","RectangleStruct.cs"]} -->
> ```csharp
> Point p = new Point();
> p.X = 100;
> p.Y = 100;
> Rectangle r = new Rectangle();
> r.A = new Point(10, 10);
> r.B = p;
> ```
>
> the assignments to `p.X`, `p.Y`, `r.A`, and `r.B` are permitted because `p` and `r` are variables. However, in the example
>
> <!-- Example: {template:"standalone-console", name:"SimpleAssignment4", expectedErrors:["CS1612","CS1612","CS1612","CS1612"], additionalFiles:["PointStruct.cs","RectangleStruct.cs"]} -->
> ```csharp
> Rectangle r = new Rectangle();
> r.A.X = 10;
> r.A.Y = 10;
> r.B.X = 100;
> r.B.Y = 100;
> ```
>
> the assignments are all invalid, since `r.A` and `r.B` are not variables.
>
> *end example*

### 12.24.3 Deconstructing assignment

#### 12.24.3.1 General

```ANTLR
deconstructing_assignment
    : deconstructor '=' expression
    ;

deconstructor
    : '(' deconstructor_element (',' deconstructor_element)+ ')'
    | abridged_deconstructor
    ;

deconstructor_element
    : deconstructor
    | declaration_expression
    | discard_token
    | variable_reference
    ;
```

> *Note*: an *abridged_deconstructor* is a shorthand notation for a *deconstructor* and is described below ([§12.24.3.2](expressions.md#122432-abridged-deconstructors)).

In a deconstructing assignment the `=` operator is called the ***deconstructing assignment operator***.

When recognizing a *deconstructor_element* if the input can be syntatically recognized:

- as a *deconstructor* and as a *variable_reference*; or
- as a *discard_token* and as a *variable_reference*;

then in each case the former shall be chosen.

> *Note:* Based on the order in which the alternatives are listed the ANTLR grammar semantics enforce these priorities. *end note*

For backward compatibility if any *deconstructor_element* is a *discard_token* then:

- If name lookup ([§12.8.4](expressions.md#1284-simple-names)) for “`_`” finds an associated declaration then the *discard_token* is reclassified as a *simple_name*, which is syntactically a *variable_reference*.
- Otherwise the *discard_token* is a simple discard ([§12.20](expressions.md#1220-declaration-expressions)).

It is a compile time error if any *variable_reference*, including any reclassified *discard_token*s, occurring as a *deconstructor_element* is not writeable.

There are restrictions on which *deconstructor_element*s are valid in a given context which are not expressed in the grammar:

- a simple discard (a *discard_token* that is *not* reclassified as a *variable_reference*, see above) is treated as neither a *declaration_expression* nor a *variable_reference*; it may occur as a *deconstructor_element* in any context and does not affect the restrictions applied to the other elements;
- a *declaration_expression* can only occur if the containing *deconstructor* is at the start of a *statement* or a member of a *for_initializer*.

For these restrictions:

- any *deconstructor*s appearing nested as *deconstructor_element*s in another *deconstructor* are “contained” by the outmost *deconstructor*;
- any *abridged_deconstructor* ([§12.24.3.2](expressions.md#122432-abridged-deconstructors)) shorthands are treated as their expanded form as collections of *declaration_expression*s;
- “at the start of a *statement*” means the *deconstructor* is recognised as part of the derivation *statement* ➜ *embedded_statement* ➜ *expression_statement* ➜ *statement_expression* ➜ *assignment* ➜ *deconstructing_assignment* ➜ *deconstructor* and not in other places where *deconstructing_assignment* can occur; and
- “a member of a *for_initializer*” means the *deconstructor* is recognised as part of the derivation *for_initializer* ➜ *statement_expression_list* ➜ *statement_expression* ➜ *assignment* ➜ *deconstructing_assignment* ➜ *deconstructor* and not in other places where *deconstructing_assignment* can occur.

The compile-time processing of a deconstructing assignment of the form `d = y`, where `d` is a *deconstructor* of the form `(d₁, ..., dₙ)` with arity `n`, proceeds as follows:

- The right operand of the assignment, `y`, is deconstructed ([§12.7](expressions.md#127-deconstruction)) to produce a *tuple_literal* `e` of the form `(e₁, ..., eₘ)`, it is a compile-time error if `m ≠ n`.
- The type `T` of the assignment is determined, where `T` is the tuple type `(T₁, ..., Tₙ)` and each `Tᵢ` is calculated as follows based on the corresponding `dᵢ` and `eᵢ`:
  - if `dᵢ` is a discard and `eᵢ` has a type `Eᵢ`, then `Tᵢ` is `Eᵢ`;
  - otherwise if `dᵢ` is a *deconstructor* then `Tᵢ` is the type of `dᵢ = eᵢ` determined by applying this compile-time algorithm recursively.
  - otherwise if `dᵢ` has a type `Dᵢ` and there is an implicit conversion from `eᵢ` to `Dᵢ`, then `Tᵢ` is `Dᵢ`;
  - otherwise `dᵢ` and `eᵢ` are incompatible, and a compile-time error results.

The run-time processing of a deconstructing assignment, now `d = e`, proceeds as follows:

1. In the following steps each and every `dᵢ` and `eᵢ` must be evaluated exactly once in order left to right. For the avoidance any confusion this means all `dᵢ` are evaluated before any `eᵢ`; and if any nested *deconstructor*s or *tuple_literal*s are present the order is depth-first.
2. The tuple value `t`, of the form `(t₁, ..., tₙ)`, is created by converting `e` to `T` using an implicit tuple conversion ([§10.2.13](conversions.md#10213-implicit-tuple-conversions)).
3. For each non-discard `dᵢ` in order from left to right:
   - if `dᵢ` is a variable reference the simple assignment `dᵢ = tᵢ` is performed;
   - otherwise `dᵢ` is a nested *deconstructor* and this step (3) is recursively applied to the elements of `dᵢ` and `tᵢ`.
4. The type and value of the whole *deconstructing_assignment* expression are respectively `T` and `t`.

> *Note*: The requirement that each and every `dᵢ` and `eᵢ` is evaluated exactly once in order left to right ensures that any and all side-effects of evaluating them are performed exactly once and any dependencies between the `dᵢ`/`eᵢ` evaluate correctly. *end note*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Note*: The construction of intermediate tuples produced by this algorithm might be elided by an implementation as specified by [§8.3.11.2](types.md#83112-eliding-intermediate-tuple-creation). *end note*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Example*: A discard is a placeholder rather than a *variable_reference*, so it can be combined with an existing variable on the left side of a deconstructing assignment:
>
> <!-- Example: {template:"standalone-console", name:"DeconstructingAssignmentDiscard1", expectedOutput:["1"]} -->
> ```csharp
> int x = 0;
> (x, _) = (1, 2); // assigns 1 to the existing variable x; the discard ignores 2
> Console.WriteLine(x);
> ```
>
> *end example*

<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Example*: A deconstructing assignment can combine an existing variable with a declaration:
>
> <!-- Example: {template:"standalone-console", name:"DeconstructingAssignmentMixed1", expectedOutput:["1","2"]} -->
> ```csharp
> int x = 0;
> (x, int y) = (1, 2);
> Console.WriteLine(x);
> Console.WriteLine(y);
> ```
>
> *end example*

#### 12.24.3.2 Abridged deconstructors

An *abridged_deconstructor* is a shorthand syntax for a *deconstructor* containing implicitly typed declaration expressions.

```ANTLR
abridged_deconstructor
    : 'var' abridged_deconstructor_elements
    ;

abridged_deconstructor_elements
    : '(' abridged_deconstructor_element (',' abridged_deconstructor_element)+ ')'
    ;

abridged_deconstructor_element
    : identifier
    | abridged_deconstructor_elements
    ;
```

An *abridged_deconstructor* `var (e1, ..., en)` is shorthand for the *deconstructor* `(var e1, ..., var en)` and has the same behavior as its standard (unbridged) expansion ([§12.24.3.1](expressions.md#122431-general)). This applies recursively to any nested *abridged_deconstructor_element*s in the *abridged_deconstructor*. Each identifier nested within a *abridged_deconstructor* thus introduces a declaration expression ([§12.20](expressions.md#1220-declaration-expressions)).

> *Example*:
> The following two examples both declare two variables: a and b. The first uses a standard *deconstructor* introducing explicitly typed variables, second an *abridged_deconstructor* declaring the same variables but implicitly type – in this case the second constant requires to the `L` suffix so that `b` is `long`.
>
> <!-- Example: {template:"standalone-console-without-using", name:"DiscardExpressions1"} -->
> ```csharp
> // standard deconstructor
> (int a, long b) = (1, 2); // a is 1, b is 2
>
> // equivalent abridged_deconstructor
> var (c, d) = (1, 2L);     // note the L suffix so d is inferred as long
> ```
>
> Any of the individual elements of the assignment can itself be a deconstruction expression. For example, the following deconstruction expression assigns six variables, `a` through `f`.
>
> <!-- Example: {template:"standalone-console-without-using", name:"DiscardExpressions2"} -->
> ```csharp
> var (a, b, (c, d, (e, f))) = (1, 2, (3, 4, (5, 6)));
> ```
>
> In this example, notice that the structure of nested tuples must match on both sides of the assignment.
>
> If any variable(s) on the left side are implicitly typed, the corresponding expression(s) must have a type:
>
> <!-- Example: {template:"standalone-console-without-using", name:"DiscardExpressions3",expectedErrors:["CS8130","CS8130", "CS8130"]} -->
> ```csharp
> (int a, string? b) = (42, null); // OK, LHS typed
> var (c, d) = (42, null);         // Invalid as type of d cannot be inferred
> (int e, var f) = (42, null);     // Invalid as type of f cannot be inferred
> var (g, h) = (10, "text");       // OK, RHS typed
> (var i, var j) = (10, "text");   // OK, RHS typed
> (var k, string l) = (42, null);  // OK, for each LHS/RHS element pair one is typed
> ```
>
> *end example*

### 12.24.4 Ref assignment

```ANTLR
ref_assignment
    : unary_expression '=' 'ref' expression
    ;
```

The operator `= ref`  is called the ***ref assignment operator***. The expression makes the right operand the referent of the reference variable designated by the left operand.

The left operand shall be an expression that binds to a reference variable ([§9.7](variables.md#97-reference-variables-and-returns)), a reference parameter (other than `this`), an output parameter, an input parameter, or a discard. When the left operand is a discard, the right operand is evaluated but no variable reference is stored. Otherwise, the right operand shall be an expression that yields a *variable_reference* ([§9.5](variables.md#95-variable-references)) designating a value of the same type as the left operand.

When the left operand designates a ref field, ref assignment is subject to the readonly-field restrictions in [§16.8.8.2](structs.md#16882-ref-fields). An identity conversion ([§10.2.2](conversions.md#1022-identity-conversion)) shall exist from the type of the right operand to the field type.

The ref-safe-context of the right operand shall be at least as wide as the ref-safe-context of the left operand, and the left operand shall have the same safe-context as the right operand ([§9.7.2](variables.md#972-ref-safe-contexts)).

> *Note*: This requirement exists because the lifetime of the value pointed to by a ref location is invariant. The indirection prevents one from allowing any kind of variance here, even to narrower lifetimes. *end note*

The right operand shall be definitely assigned at the point of the ref assignment.

When the left operand binds to an output parameter, it is an error if that output parameter has not been definitely assigned at the beginning of the ref assignment operator.

If the left operand designates a writable referent (rather than a `ref readonly` local, a `ref readonly` field, or an input parameter), then the right operand shall be a writeable *variable_reference*. If the right operand variable is writeable, the left operand may designate a writable or read-only referent.

The operation makes the left operand an alias of the right operand variable. The alias may be made read-only even if the right operand variable is writeable.

The ref assignment operator yields a *variable_reference* of the assigned type. It is writeable if the left operand is writeable.

The ref assignment operator shall not read the storage location referenced by the right operand.

> *Example*: Here are some examples of using `= ref`:
>
> <!-- Example: {template:"code-in-class-lib-without-using", name:"RefAssignment", replaceEllipsis:true, customEllipsisReplacements: ["return 0;","int[] vals = new int[2]; return ref vals[0];","uint[] vals = new uint[2]; return ref vals[0];","int[] vals = new int[2]; return ref vals[0];"], expectedErrors:["CS1510","CS8173","CS8331"]} -->
> ```csharp
> public static int M1() { ... }
> public static ref int M2() { ... }
> public static ref uint M2u() { ... }
> public static ref readonly int M3() { ... }
> public static void Test()
> {
>     int v = 42;
>     ref int r1 = ref v; // OK, r1 refers to v, which has value 42
>     r1 = ref M1();      // Error; M1 returns a value, not a reference
>     r1 = ref M2();      // OK; makes an alias
>     r1 = ref M2u();     // Error; lhs and rhs have different types
>     r1 = ref M3();      // Error; M3 returns a ref readonly, which r1 cannot honor
>     ref readonly int r2 = ref v; // OK; make readonly alias to ref
>     r2 = ref M2();      // OK; makes an alias, adding read-only protection
>     r2 = ref M3();      // OK; makes an alias and honors the read-only
>     r2 = ref (r1 = ref M2());  // OK; r1 is an alias to a writable variable,
>                                //     r2 is an alias (with read-only access)
>                                //     to the same variable
> }
> ```
>
> *end example*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Note*: When reading code using an `= ref` operator, it can be tempting to read the `ref` part as being part of the operand. This is particularly confusing when the operand is a conditional `?:` expression. For example, when reading `ref int a = ref b ? ref x : ref y;` it is important to read this as `= ref` being the operator, and `b ? ref x : ref y` being the right operand: `ref int a = ref (b ? ref x : ref y);`. Importantly, the expression `ref b` is *not* part of that statement, even though it might appear so at first glance. *end note*

### 12.24.5 Compound assignment

#### 12.24.5.1 General

Compound assignment operator overload resolution is specified in [§12.24.5.2](expressions.md#122452-compound-assignment-operator-overload-resolution).

```ANTLR
compound_assignment
    : unary_expression compound_assignment_operator expression
    ;

compound_assignment_operator
    : '+=' | '-=' | '*=' | '/=' | '%=' | '&=' | '|=' | '^=' | '<<=' | '??='
    | right_shift_assignment
    | unsigned_right_shift_assignment
    ;
```

The operators in *compound_assignment_operator* are called the ***compound assignment operator***s.

The left operand of a compound assignment operator shall not be a discard ([§9.2.9.2](variables.md#9292-discards)).

The `+=` and `-=` operators with an event access expression as the left operand are called the ***event assignment operator***s. No other compound assignment operator is valid with an event access as the left operand. The event assignment operators are described in [§12.24.6](expressions.md#12246-event-assignment).

For an operation other than `??=`, if either operand has compile-time type `dynamic`, the operation is dynamically bound ([§12.3.3](expressions.md#1233-dynamic-binding)).

If the left operand of a compound assignment is of the form `E.P` or `E[Eᵢ]` where `E` has the compile-time type `dynamic`, then the assignment is dynamically bound ([§12.3.3](expressions.md#1233-dynamic-binding)). In this case, the compile-time type of the assignment expression is `dynamic`, and the resolution described below will take place at run-time based on the run-time type of `E`. If the left operand is of the form `E[Eᵢ]` where at least one element of `Eᵢ` has the compile-time type `dynamic`, and the compile-time type of `E` is not an array, the resulting indexer access is dynamically bound, but with limited compile-time checking ([§12.6.5](expressions.md#1265-compile-time-checking-of-dynamic-member-invocation)).

The expression `a ??= b` is equivalent to `(T) (a ?? (a = b))`, except that `a` is evaluated only once, where `T` is the type of `a` when the type of `b` is dynamic and otherwise `T` is the type of `a ?? b`.

> *Note*: From the definition of `??` ([§12.18](expressions.md#1218-the-null-coalescing-operator)) `b` is only evaluated if the value of `a` is `null`.

Otherwise, for a statically bound operation `x «op»= y`, compound assignment operator overload resolution ([§12.24.5.2](expressions.md#122452-compound-assignment-operator-overload-resolution)) is attempted when `x` is classified as a variable. If an instance operator is selected, the operation is evaluated as specified in [§12.4.5](expressions.md#1245-evaluation-of-instance-increment-and-compound-assignment-operators).

The following binary-operator processing applies when instance resolution was not attempted or yielded no result without a binding-time error. Binary operator overload resolution ([§12.4.6](expressions.md#1246-binary-operator-overload-resolution)) is applied as if the operation was written `x «op» y`. When this requires extension operator lookup, that lookup considers the compound assignment as a whole ([§15.14.6](classes.md#15146-extension-operators)). A selected instance extension operator uses the binding and evaluation rules for the corresponding ordinary instance operator, invoking its implementation method instead. When a binary operator is selected, the following rules apply:

- If the return type of the selected operator is implicitly convertible to the type of `x`, the operation is evaluated as `x = x «op» y`, except that `x` is evaluated only once.
- Otherwise, if the selected operator is a predefined operator, if the return type of the selected operator is explicitly convertible to the type of `x` , and if `y` is implicitly convertible to the type of `x`  or the operator is a shift operator, then the operation is evaluated as `x = (T)(x «op» y)`, where `T` is the type of `x`, except that `x` is evaluated only once.
- Otherwise, the compound assignment is invalid, and a binding-time error occurs.

The term “evaluated only once” means that in the evaluation of `x «op» y`, the results of any constituent expressions of `x` are temporarily saved and then reused when performing the assignment to `x`. For an indexer access in expanded form, a constructed non-array parameter collection is also saved and reused as specified in [§12.6.2.3](expressions.md#12623-run-time-evaluation-of-argument-lists).

> *Example*: In the assignment `A()[B()] += C()`, where `A` is a method returning `int[]`, and `B` and `C` are methods returning `int`, the methods are invoked only once, in the order `A`, `B`, `C`. *end example*

For the binary-operator form of compound assignment, when the left operand is a property access or indexer access, the property or indexer shall have both a get accessor and a set or init accessor. If this is not the case, a binding-time error occurs.

The second rule above permits `x «op»= y` to be evaluated as `x = (T)(x «op» y)` in certain contexts. The rule exists such that the predefined operators can be used as compound operators when the left operand is of type `sbyte`, `byte`, `short`, `ushort`, or `char`. Even when both arguments are of one of those types, the predefined operators produce a result of type `int`, as described in [§12.4.8.3](expressions.md#12483-binary-numeric-promotions). Thus, without a cast it would not be possible to assign the result to the left operand.

The intuitive effect of the rule for predefined operators is simply that `x «op»= y` is permitted if both of `x «op» y` and `x = y` are permitted.

> *Example*: In the following code
>
> <!-- Example: {template:"standalone-console-without-using", name:"CompoundAssignment", expectedErrors:["CS0031","CS0266","CS0266"]} -->
> ```csharp
> byte b = 0;
> char ch = '\0';
> int i = 0;
> b += 1;           // OK
> b += 1000;        // Error, b = 1000 not permitted
> b += i;           // Error, b = i not permitted
> b += (byte)i;     // OK
> ch += 1;          // Error, ch = 1 not permitted
> ch += (char)1;    // OK
> ```
>
> the intuitive reason for each error is that a corresponding simple assignment would also have been an error.
>
> *end example*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Note*: Compound assignment operations using the binary-operator processing above support lifted operators. Since such an operation `x «op»= y` is evaluated as either `x = x «op» y` or `x = (T)(x «op» y)`, the rules of evaluation implicitly cover lifted operators. *end note*

#### 12.24.5.2 Compound assignment operator overload resolution

An operation of the form `x «op»= y`, where `«op»=` is an overloadable compound assignment operator, `x` is an expression of type `X` is processed as follows:

- The set of candidate user-defined operators provided by `X` for the operation `operator «op»=(y)` is determined using the rules of candidate compound assignment operators ([§12.24.5.3](expressions.md#122453-candidate-compound-assignment-operators)).
- If at least one candidate user-defined operator in the set is applicable to the argument list `(y)`, then this becomes the set of candidate operators for the operation. Otherwise, overload resolution yields no result and the process stops.
- The overload resolution rules ([§12.6.4](expressions.md#1264-overload-resolution)) are applied to the set of candidate operators to select the best operator with respect to the argument list `(y)`, and this operator becomes the result of the overload resolution process. If overload resolution fails to select a single best operator, a binding-time error occurs.

#### 12.24.5.3 Candidate compound assignment operators

Given a type `T` and an operation `«op»=`, where `«op»=` is an overloadable compound assignment operator, the set of candidate user-defined operators provided by `T` is determined as follows:

- In an unchecked evaluation context, it is a group of operators that would be produced
  by the member lookup process ([§12.5.1](expressions.md#1251-general)) when only instance `operator «op»=(Y)` operators were considered matching the target name `N`.
- In a checked evaluation context, it is a group of operators that would be produced
  by the member lookup process when only instance `operator «op»=(Y)` and instance `operator checked «op»=(Y)` operators were considered matching the target name `N`. The `operator «op»=(Y)` operators that have pair-wise matching `operator checked «op»=(Y)`
  declarations are excluded from the group.

### 12.24.6 Event assignment

An event assignment is a subset of *compound_assignment* where the left operand of a `+=` or `-=` operator is classified as an event access. An event assignment is evaluated as follows:

- The instance expression, if any, of the event access is evaluated.
- The right operand of the `+=` or `-=` operator is evaluated, and, if required, converted to the type of the left operand through an implicit conversion ([§10.2](conversions.md#102-implicit-conversions)).
- An event accessor of the event is invoked, with an argument list consisting of the value computed in the previous step. If the operator was `+=`, the add accessor is invoked; if the operator was `-=`, the remove accessor is invoked.

An event assignment expression does not yield a value. Thus, an event assignment expression is valid only in the context of a *statement_expression* ([§13.7](statements.md#137-expression-statements)).

### 12.24.7 Null-conditional assignment

A *null_conditional_assignment* performs an assignment in the non-null continuation of a null-conditional member access ([§12.8.8](expressions.md#1288-null-conditional-member-access)) or element access ([§12.8.13](expressions.md#12813-null-conditional-element-access)).

```ANTLR
null_conditional_assignment
    : null_conditional_member_access
      ('=' | compound_assignment_operator) expression
    | null_conditional_element_access
      ('=' | compound_assignment_operator) expression
    ;
```

A null-conditional assignment is of the form `P?A «op» B`, where `A` is the remainder of the conditional access, starting with `.` or `[` and including its *dependent_access*es, and `«op»` is one of the assignment operators admitted by the grammar above. Let `X` denote the concatenation of `P` and `A`, or of `P.Value` and `A` when `P` has a nullable value type.

The receiver and dependent accesses are processed according to the corresponding conditional-access rules, with the entire ordinary assignment `X «op» B` forming the final non-null operation:

- The receiver `P` is evaluated once. Its null test and any nullable-value unwrapping are those of the corresponding conditional access.
- When the receiver is null, the remaining target expressions and `B` are not evaluated, and no assignment is performed.
- When the receiver is non-null, the entire ordinary assignment is processed, including target classification, operator selection, conversions, accessor invocations, and evaluation order, as specified for simple assignment ([§12.24.2](expressions.md#12242-simple-assignment)), compound assignment ([§12.24.5](expressions.md#12245-compound-assignment)), or event assignment ([§12.24.6](expressions.md#12246-event-assignment)). References to `P` in `X` denote the already evaluated receiver. The target's index and invocation arguments and `B` are evaluated only as required by that ordinary operation. In particular, `??=` evaluates `B` only when the non-null branch's target value is null.

For a sequence of conditional accesses, this processing applies to each non-null continuation, so that the entire assignment occurs only within the final non-null continuation. Assignment operators retain their right associativity ([§12.24.1](expressions.md#12241-general)).

The target shall satisfy the requirements of the ordinary assignment before conditional result lifting is applied. This includes targets supplied by ref-returning invocations among the *dependent_access*es. Conditional accesses retain their existing expression classification ([§12.2](expressions.md#122-expression-classifications)).

If the ordinary operation yields no value, the null-conditional assignment is classified as nothing and has the same permitted statement-expression contexts as that operation. In particular, an event assignment yields no value.

Otherwise, when the result is used, the null-conditional assignment is classified as a value. Let `T` be the type of the ordinary assignment in the non-null continuation. The result type shall be permitted by, and is determined from `T` using, the conditional-access result-type rules ([§12.8.8](expressions.md#1288-null-conditional-member-access), [§12.8.13](expressions.md#12813-null-conditional-element-access)). In the null branch the result is null of that type. In the non-null branch the result is the ordinary assignment's value, converted to the conditional result type.

## 12.25 Expression

An *expression* is either a *non_assignment_expression* or an *assignment*.

```ANTLR
expression
    : non_assignment_expression
    | assignment
    ;

non_assignment_expression
    : conditional_expression
    | lambda_expression
    | query_expression
    ;
```

## 12.26 Constant expressions

A constant expression is an expression that shall be fully evaluated at compile-time.

```ANTLR
constant_expression
    : conditional_expression
    ;
```

A constant expression shall either have the value `null` or have one of the following types: `sbyte`, `byte`, `short`, `ushort`, `int`, `uint`, `nint`, `nuint`, `long`, `ulong`, `char`, `float`, `double`, `decimal`, `bool`, `string`, or any enumeration type.

> *Example*: The `null` literal is a constant expression and can be used as the default argument for a nullable value type parameter:
>
> <!-- Example: {template:"standalone-lib-without-using", name:"NullConstantDefaultArguments"} -->
> ```csharp
> class C
> {
>     public static void M(int? x = null, nint? y = null) { }
> }
> ```
>
> *end example*

A *constant_expression* of type `nint` shall have a value in the range `[int.MinValue, int.MaxValue]`. A *constant_expression* of type `nuint` shall have a value in the range `[uint.MinValue, uint.MaxValue]`.

Only the following constructs are permitted in constant expressions:

- Literals (including the `null` literal, but excluding UTF-8 string literals).
- Constant interpolated strings.
- References to `const` members of class, struct, and interface types.
- References to members of enumeration types.
- References to local constants.
- Parenthesized subexpressions, which are themselves constant expressions.
- Cast expressions.
- `checked` and `unchecked` expressions.
- `nameof` expressions.
- The predefined `+`, `-`, `!` (logical negation) and `~` unary operators.
- The predefined `+`, `-`, `*`, `/`, `%`, `<<`, `>>`, `>>>`, `&`, `|`, `^`, `&&`, `||`, `==`, `!=`, `<`, `>`, `<=`, and `>=` binary operators.
- The `?:` conditional operator.
- The `!` null-forgiving operator ([§12.8.9](expressions.md#1289-null-forgiving-expressions)).
- `sizeof` expressions, provided the unmanaged-type is one of the types specified in [§24.6.9](unsafe-code.md#2469-the-sizeof-operator) for which `sizeof` returns a constant value.
- Default value expressions, provided the type is one of the types listed above, a reference type, or a type parameter that is known to be a reference type ([§12.8.22](expressions.md#12822-default-value-expressions)).

The following conversions are permitted in constant expressions:

- Identity conversions
- Numeric conversions
- Enumeration conversions
- Constant expression conversions
- Implicit and explicit reference conversions, provided the source of the conversions is a constant expression that evaluates to the `null` value.

> *Note*: Other conversions including boxing, unboxing, and implicit reference conversions of non-`null` values are not permitted in constant expressions. *end note*
<!-- markdownlint-disable MD028 -->

<!-- markdownlint-enable MD028 -->
> *Example*: In the following code
>
> <!-- Example: {template:"standalone-lib-without-using", name:"ConstantExpressions", expectedErrors:["CS0134","CS0134"]} -->
> ```csharp
> class C
> {
>     const object i = 5;         // error: boxing conversion not permitted
>     const object str = "hello"; // error: implicit reference conversion
> }
> ```
>
> the initialization of `i` is an error because a boxing conversion is required. The initialization of `str` is an error because an implicit reference conversion from a non-`null` value is required.
>
> *end example*

Whenever an expression fulfills the requirements listed above, the expression is evaluated at compile-time. This is true even if the expression is a subexpression of a larger expression that contains non-constant constructs.

The compile-time evaluation of a *constant_expression* shall:

- treat all values of type `nint` as `System.Int32`;
- treat all values of type `nuint` as `System.UInt32`;
- and otherwise use the same evaluation rules as for run-time non-constant expressions.

If the run-time evaluation of a constant expression would throw an exception, a compile-time error shall be produced.

> *Note*: These rules mean that an expression involving native integers which is superficially valid as a *constant_expression* may only be valid as an *expression* evaluated at runtime using the full implementation-defined native integer precision.

Unless a constant expression is explicitly placed in an `unchecked` context, overflows that occur in integral-type arithmetic operations and conversions during the compile-time evaluation of the expression always cause compile-time errors ([§12.8.21](expressions.md#12821-the-checked-and-unchecked-operators)).

Constant expressions are required in the contexts listed below and this is indicated in the grammar by using *constant_expression*. In these contexts, a compile-time error occurs if an expression cannot be fully evaluated at compile-time.

- Constant declarations ([§15.4](classes.md#154-constants))
- Enumeration member declarations ([§20.4](enums.md#204-enum-members))
- Default arguments of parameter lists ([§15.6.2](classes.md#1562-method-parameters))
- `case` labels of a `switch` statement ([§13.8.3](statements.md#1383-the-switch-statement)).
- `goto case` statements ([§13.10.4](statements.md#13104-the-goto-statement))
- Dimension lengths in an array creation expression ([§12.8.18.4](expressions.md#128184-array-creation-expressions)) that includes an initializer.
- Attributes ([§23](attributes.md#23-attributes))
- In a *constant_pattern* ([§11.2.3](patterns.md#1123-constant-pattern))

An implicit constant expression conversion ([§10.2.11](conversions.md#10211-implicit-constant-expression-conversions)) permits a constant expression of type `int` to be converted to `sbyte`, `byte`, `short`, `ushort`, `uint`, `nuint`, or `ulong`, provided the value of the constant expression is within the range of the destination type.

## 12.27 Boolean expressions

A *boolean_expression* is an expression that yields a result of type `bool`; either directly or through application of `operator true` in certain contexts as specified in the following:

```ANTLR
boolean_expression
    : expression
    ;
```

The controlling conditional expression of an *if_statement* ([§13.8.2](statements.md#1382-the-if-statement)), *while_statement* ([§13.9.2](statements.md#1392-the-while-statement)), *do_statement* ([§13.9.3](statements.md#1393-the-do-statement)), or *for_statement* ([§13.9.4](statements.md#1394-the-for-statement)) is a *boolean_expression*. The controlling conditional expression of the `?:` operator ([§12.21](expressions.md#1221-conditional-operator)) follows the same rules as a *boolean_expression*, but for reasons of operator precedence is classified as a *null_coalescing_expression*.

A *boolean_expression* `E` is required to be able to produce a value of type `bool`, as follows:

- If E is implicitly convertible to `bool` then at run-time that implicit conversion is applied.
- Otherwise, unary operator overload resolution ([§12.4.4](expressions.md#1244-unary-operator-overload-resolution)) is used to find a unique best implementation of `operator true` on `E`, and that implementation is applied at run-time.
- If no such operator is found, a binding-time error occurs.
