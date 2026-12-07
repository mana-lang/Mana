##### Axioms
This page defines the **axioms** of Mana: the fundamental rules of the language. 

Any rule that is not itself an axiom, *must* be derived from, or a refinement of, these axioms.

Should there be conflict between a rule and an axiom, the axiom will take precedence.

Each axiom applies *homogeneously*; to *everything* it describes, *without* exception.

Each axiom states **invariants**: conditions that every execution of a Mana program upholds.

A Mana compiler *rejects* a program if it can determine that executing any part of it *breaches* an invariant. 

**Undefined behaviour** is behaviour on which neither the axioms nor their derivative rules place *any* requirement, even on code emitted by a conforming compiler for a supported system.

In a program the compiler accepts, the behaviour of an execution that breaches an invariant is *undefined*, from the point of the breach.

Unless stated otherwise, *all* axioms describe a Mana program running on a *single* thread of execution.

##### Memory
**Memory** is a set of **bytes**: logical units comprising eight **bits** (binary digits) and identified by a unique integer **address**. 

**Data** is the *state* of an arbitrary set of bytes.

An **operation** is a single step in the execution of a Mana program.

A memory **read** makes the data at a given address available to an operation.

A memory **write** replaces the data at the given address with new data.

The **behaviour** of a Mana program is the data it reads and writes, in the order it reads and writes it.

A **host system** is the system responsible for executing the Mana program.

Memory is **mapped** to a Mana program when a host system grants control of said memory to the program, until the program relinquishes said control back to the host system, or the host system forcibly shuts down the program.

A Mana program reads and writes *only* the memory mapped to it.

##### Types
A **type** describes the *shape* of data to a Mana compiler or runtime: its *size* in bytes, its *alignment*, and what each state of its bytes represents.

A type's **alignment** is the number of bytes that the address of its data is a multiple of.

A read or write of data of a given type will occur in accordance with that type's given size and alignment.

##### Instances
An **instance** is data of *one* type, which is accessible throughout its lifetime.

An instance is **initialized** once it has been populated with bytes that are a valid representation of its type.

The **lifetime** of an instance is the span of time from its initialization to the operation that **invalidates** it.

A **constant** is a read-only instance whose lifetime is the duration of a Mana program's execution.

Every instance has *exactly one* lifetime; therefore, it is initialized and invalidated exactly once.

A Mana program reads *only* the bytes of instances with an active lifetime, in a state that the type being read represents.

##### Bindings
A **binding** is a name for *one* instance of data at *one* address.

The data of a binding is written *only* by its initialization and invalidation, unless the binding is declared **mutable**.

An **address-value** is an arbitrary address stored as data.

A **dereference** is an operation that reads or writes the instance at the address an address-value stores.

A **pointer** is a binding whose data is an *address-value*. 
An initialized pointer is described as "*pointing to*" said address.

An instance **moves** when an operation *relocates* its data to another address.

Invalidating or moving an instance renders all address-values pointing to it **stale**.

An address-value obtained from a stale address-value is *stale*.

A Mana program *never* dereferences a stale address-value.

An **owner** is a *binding* that is responsible for the lifetime(s) of an arbitrary number of instances. 

When an instance is named by a *binding*, its data is considered **bound**.

When an owner is responsible for an instance's lifetime, its data is considered **owned**.

*Mapped* data that is *neither bound nor owned* is considered **free**.

The **bounds** of an address-value are its **source**: the binding or owner it was obtained from.

A Mana program *never* dereferences an address-value outside its bounds.

An address-value may be declared *mutable*, which permits *writes* to the instance at its address via a dereference. This is a *mutable address-value*.

A pointer whose address-value is *mutable* is a *write pointer*.

A **view** is a non-owning *read pointer*.

A **temporary** is an instance of *free* data that emerges as the result of an operation.

Binding a temporary does *not* copy it: it becomes bound by whatever it initializes. 

If a temporary is not bound, its lifetime ends with the statement that produces it.

Data that is *not* a temporary is *copied* when it initializes, or is assigned to, a binding.

A **constant binding** names an alias to a *constant* in the source code, and exists *only* within a Mana compiler.

##### Operators
Operators are responsible for data transformation.

Every *data transformation* is the invocation of an *operator*.


Invariants:
- An operator is invoked through its own syntax, by the language, or through a pointer to its specialization.
- *Every* operator may be [specialized](Procedures.md#Operators). 
- A **specialization** defines what an operator does to *data*. What it does to *bindings* is fixed by the language.

##### Fidelity
The program will always reflect *exactly* what is in the source code.

Invariants:
- [Assignment](Syntax%20%26%20Features/Data.md#Assignment%20Semantics) copies by default
- Optimizations *never* affect behaviour in an observable way, other than allowing the same behaviour to execute faster
- Addresses are obtained explicitly, through the address-of punctuator `&x`
- Moves are done explicitly, via the move operator `$x`
- Should a copy be written explicitly (`#x`), this is treated as a *forced* copy, preventing copy-elision
- Floating-point operations are performed *exactly* as written, without fast-float optimizations, and will behave the *same* way in *hot-reload* and *native* modes
- When a default is subverted, this is stated *explicitly* via [Attributes](Attributes.md)

##### Access
Data is written *only* through **write access**. Write access originates from a mutable binding, and is carried by `mut *T` pointers.

Every operation on a pointer preserves or drops its access.

##### Expected Types
Wherever data of type `T` is expected, *any* expression producing a `T` is accepted.

Data of *another* type is accepted *only* through an *implicit conversion*, and the language invokes at most *one* conversion to reach an expected type.
