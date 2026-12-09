---
title: "Interfaces in Golang: Best Practices, Common Mistakes, and Examples"
description:
  Learn how Go interfaces work, how they compare to TypeScript and Python, and
  how to use them effectively. Explore best practices, common mistakes, typed
  nil pitfalls, and performance considerations.
timestamps:
  publishedOn: 2026-12-09T13:10:03+05:30
status: draft
coverImage:
  url: https://ik.imagekit.io/jarmos/interfaces-in-go.png
  alt: How Go Interfaces Work Under the Hood
sitemap:
  loc: /drafts/how-go-interfaces-work-under-the-hood
  lastmod: 2026-12-09T13:10:03+05:30
  changefreq: yearly
  priority: 1
---

Interfaces are one of the fundamental building blocks of [Go](https://go.dev)'s
type system. They allow developers to define behaviour without tying it to a
particular implementation. Unlike languages such as Java or C#, Go does not
require types to explicitly declare that they implement an interface. A type
satisfies an interface simply by implementing its required methods. This
approach has similarities to
[TypeScript's structural typing](https://www.typescriptlang.org/docs/handbook/type-compatibility.html)
and
[Python's duck typing](https://docs.python.org/3/library/typing.html#nominal-vs-structural-subtyping),
although Go checks interface satisfaction at compile time.

Despite their seemingly simple syntax, interfaces come with some nuances that
are easy to overlook. From returning interfaces unnecessarily and creating
overly large interfaces to misunderstanding typed nil values, seemingly harmless
design decisions can lead to unexpected behaviour and unnecessary complexity.
Interface usage can also have performance implications, particularly around
dynamic dispatch, compiler optimizations, and memory allocations.

In this article, we'll explore how to use interfaces effectively in Go,
understand how they differ from similar constructs in other programming
languages, and examine some common mistakes developers should avoid. We'll also
look at their underlying runtime representation where it helps explain their
behaviour and performance characteristics.

## Understanding Interfaces in Go

An interface in Go is a type that defines a set of method signatures. It
describes what a type can do rather than what a type is. This allows different
concrete types to satisfy the same interface, even when they have entirely
different implementations.

Interfaces are particularly useful when you want to write code that depends on
behaviour rather than a specific concrete type. For example, instead of writing
a function that accepts a particular file or network connection implementation,
you can make it accept an interface that exposes the operations your function
actually needs.

Declaring an interface in Go is straightforward. You use the `interface` keyword
followed by a set of method signatures.

Consider the following example:

```go
type Writer interface {
    Write([]byte) (int, error)
}
```

Here, `Writer` is an interface that defines a single method named `Write`. Any
type that implements a method with the same name, parameters, and return values
satisfies this interface.

Notice that an interface declaration does not contain method implementations. It
only describes the behaviour expected from a type. This is one of the
distinguishing features of Go's interface system which is an implicit interface
satisfaction. Unlike languages such as Java, where a type explicitly declares
that it implements an interface using the `implements` keyword, Go does not
require such a declaration.

A type satisfies an interface simply by implementing all its required methods.

For example:

```go
type Writer interface {
    Write([]byte) (int, error)
}

type FileWriter struct{}

func (f *FileWriter) Write(data []byte) (int, error) {
    return len(data), nil
}
```

The `FileWriter` type satisfies the `Writer` interface because it implements the
required `Write` method. There is no additional declaration connecting the two
types.

This also means that you can define an interface independently of the types that
eventually satisfy it. You don't need to modify an existing type or its original
package to make it implement an interface.

Let's extend the previous example to see how interfaces can help decouple
implementations from their consumers.

```go
type Writer interface {
    Write([]byte) (int, error)
}

type FileWriter struct{}

func (f *FileWriter) Write(data []byte) (int, error) {
    return len(data), nil
}

func WriteMessage(w Writer, message string) error {
    _, err := w.Write([]byte(message))
    return err
}
```

The `WriteMessage` function doesn't care whether the supplied implementation
writes to a file, a network connection, or an in-memory buffer. It only depends
on the behaviour described by the `Writer` interface.

Any value whose type satisfies `Writer` can be passed to this function. This
makes it easier to introduce new implementations without changing the function
itself.

An important detail when working with interfaces is understanding the difference
between pointer and value receivers.

Consider the following example:

```go
type Greeter interface {
    Greet()
}

type Person struct{}

func (p *Person) Greet() {
    fmt.Println("Hello!")
}
```

Here, `Greet` has a pointer receiver. Consequently, `*Person` implements
`Greeter`, but `Person` does not.

You can verify this with compile-time interface assertions:

```go
var _ Greeter = (*Person)(nil) // Compiles.
var _ Greeter = Person{}       // Does not compile.
```

The reason is that Go maintains different method sets for a type and its
corresponding pointer type.

- The method set of `Person` contains methods declared with receiver `Person`.
- The method set of `*Person` contains methods declared with receiver `Person`
  and `*Person`.

If we change the receiver to a value receiver, both `Person` and `*Person`
satisfy the interface.

```go
func (p Person) Greet() {
    fmt.Println("Hello!")
}
```

This distinction is important because interface satisfaction is determined by
method sets, not simply by whether the compiler can automatically take the
address of a value in a particular expression.

Go also provides an interface with no method requirements, commonly known as the
empty interface - `interface{}`.

Since an empty interface has no required methods, every type satisfies it. This
makes it possible to write functions that accept values of any type.

Starting with Go 1.18, `any` is available as an alias for `interface{}`.

```go
func PrintValue(value any) {
    fmt.Println(value)
}
```

You can pass values of different types to this function:

```go
PrintValue("Hello, Go!")
PrintValue(42)
PrintValue(true)
PrintValue(struct{}{})
```

However, accepting `any` also means giving up some compile-time type guarantees.
If you need to perform type-specific operations on the supplied value, you'll
have to use type assertions, type switches, or reflection.

For this reason, `any` should not be treated as a replacement for properly
designed interfaces. When you know which behaviour your code requires, prefer
defining an interface that describes that behaviour instead of accepting
arbitrary values.

## How Go Interfaces Compare to Other Languages

- Go vs. TypeScript: Implicit interface satisfaction vs. structural typing.
- Go vs. Python: Compile-time interface satisfaction vs. runtime duck typing.
- Go vs. Java: Implicit implementation vs. explicit implements declarations.
- Compile-time checking and runtime behaviour.
- When Go's approach is particularly useful.

## Designing Good Interfaces

- Keep interfaces small and focused.
- The Go proverb: "The bigger the interface, the weaker the abstraction."
- Accept interfaces, return concrete types.
- Define interfaces where they are consumed rather than where they are
  implemented.
- Prefer behaviour-based interfaces over interfaces that simply group related
  methods.
- Avoid creating interfaces for every struct.
- Use standard library interfaces as design references (io.Reader, io.Writer,
  fmt.Stringer).

## Common Interface Mistakes to Avoid

- Returning interfaces unnecessarily: Hiding useful concrete-type behaviour and
  introducing unnecessary abstractions.
- Creating overly large interfaces: Making implementations harder to reuse and
  test.
- Understanding typed nil values: Why an interface containing a nil pointer is
  not itself nil.
- Unnecessary interface abstractions: Introducing interfaces when a concrete
  type would suffice.
- Confusing pointer and value receivers: Understanding which types implement an
  interface.
- Overusing any: Losing compile-time type safety and introducing unnecessary
  type assertions.
- Assuming interfaces guarantee behaviour: An interface specifies method
  signatures, not semantic correctness.
- Using type assertions without checking: Avoiding panics with the comma-ok
  idiom.

## Type Assertions and Type Switches

- What are type assertions?
- Using value.(T) and the comma-ok idiom.
- Type switches with switch value := x.(type).
- When type assertions are appropriate.
- Why excessive type assertions can indicate a poorly designed interface.

## Understanding Interface Performance

- How interfaces are represented at runtime (eface and iface).
- What an interface table (itab) does.
- Dynamic dispatch and indirect method calls.
- Interface devirtualization and compiler optimizations.
- Escape analysis and potential heap allocations.
- When interface usage actually affects performance.
- Benchmarking concrete method calls against interface method calls.

## Testing and Mocking with Interfaces

- Using interfaces to isolate dependencies.
- Writing lightweight test doubles.
- Fakes vs. mocks.
- Avoiding unnecessary mocking frameworks.
- Designing interfaces that make unit testing easier.
- Example: Testing a service that depends on an io.Reader or a custom repository
  interface.

## Practical Engineering Guidelines

- Start with concrete types and introduce interfaces when necessary.
- Keep interfaces small, preferably with only a few methods.
- Define interfaces at the consumer side.
- Accept interfaces and return concrete types.
- Avoid premature abstractions.
- Prefer compile-time interface assertions when useful:

  ```go
  var _ io.Reader = (*MyReader)(nil)
  ```

- Profile before optimizing interface-heavy code.
- Prefer standard library interfaces where they fit.
