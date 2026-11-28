##### Pointers
A *pointer* is data holding an *address*.

The type of a pointer is written `*X`, where `X`, its *target-type*, describes what its address resolves to: a *data type*, or a [specialization type](Procedures.md#Specialization%20Addresses). `X` determines which operations are supported through the pointer. 

A pointer has the size and alignment of `usize`. 

At runtime, a pointer is *only* an address; its target-type exists only at compile time.

Like any data, a pointer may only be *re-pointed* if it is mutable.

##### Access
The type of a pointer includes its *access* to the data it points to. `*T` may only *read* that data, while `mut *T` may also *write* it.

The *address-of* punctuator `&` yields an *address-value* whose type is the pointer type of its operand. 

`&x` where `x` is of type `T` yields an *address-value* of type `*T` with *read* access to `x`. 
`mut &x` conversely yields an *address-value* of type `mut *T` with *write* access, and *requires* `x` to also be mutable.
```kotlin
mut data health = 100
mut data armour = 50
data level = 3

data reader = &health     // *i32
data writer = mut &health // mut *i32
data invalid = mut &level // error: 'level' is immutable

mut data target = &health
target = &armour          // 'target' is mutable, so it may be re-pointed
```

A pointer to a pointer is written `**T`. Each `*` carries its own access, as in `mut *mut *T`.

A pointer-to-data with *write* access may be copied into a pointer-to-data with *read* access. At deeper levels of indirection, write access may *only* be dropped if none of the higher levels have write access.
```kotlin
mut data writer: mut *i32 = mut &health

data a: *i32 = writer           // ok
data b: **i32 = &writer         // ok: 'b' cannot re-point 'writer'

data c: mut **i32 = mut &writer // error: 'c' could re-point 'writer' 
                                // to read-only data
```

##### Dereferencing
The *dereference* operator `*` yields the data a pointer points to. 

For a pointer `p`, the data `*p` yields is *only* mutable when `p` has *write access*.
In other words, its type *must* be `mut *T`
```kotlin
mut data health = 100
data writer = mut &health
data reader = &health

*writer = 5              // writes 'health'
data total = *writer + 1 // reads 'health'
*reader = 5              // error: 'reader' only has read access
```

When dereferencing a pointer to an address not mapped to the running program, or to data that is in an [invalid state](../Axioms.md#Bindings), the behaviour is *undefined*. Where the compiler can see it, this raises a compile error.
```kotlin
fn Dangling() -> *i32 {
	data local = 5
	return &local
}

data value = *Dangling() // error: 'local' was destroyed
```

A [specialization](Procedures.md#Operators) of unary `operator*` allows any type to be dereferenced like a pointer.

If the left side of a member access through `.` has no field or method of that name, `.` dereferences it *once*. A pointer has no members, so `.` *always* dereferences it. A prefix `*` applies *after* member access, so `*a.b` dereferences `a.b`
```kotlin
data head: *Node = &first
data v = head.next.v           // dereferences 'head' and 'head.next'
data next = *head.next         // a copy of the Node 'head.next' points to
data invalid = mut &head.v     // error: 'head' only has read access
```

Indexing through `[]` follows the same rule: if its left side has no `operator[]`, it is dereferenced *once*. Invocation through `()` *never* dereferences.
```kotlin
data scores_ptr: mut *[i32, 8] = mut &scores
data double_ptr: *operator() as (i32) -> i32 = &type(Double)::operator() as (i32)

scores_ptr[2] = 5               // dereferences 'scores_ptr'
data doubled = (*double_ptr)(4) // ok
data invalid = double_ptr(4)    // error: a pointer cannot be invoked
```

Member access, indexing and invocation through `->` *always* dereference the left side first: `a->b` is `(*a).b`, `a->[i]` is `(*a)[i]`, and `a->(x)` is `(*a)(x)`.
```kotlin
type Player {
	address: string
}

type PlayerBox {
	address: mut *Player
}

interface for type PlayerBox {
	operator* as (*This) -> *Player {
		return .address
	}
}

data box = PlayerBox {...}
box.address  // PlayerBox's 'address'
box->address // the Player's 'address'
```

##### Pointer Arithmetic
A pointer `p` of type `*T` may be offset by a `usize` `n`: `p + n` and `p - n` yield a pointer of the same type and access, `n` elements of `T` after or before `p`. The address is computed with [integer arithmetic](Types.md#Integer%20Overflow), and overflows like it.
```kotlin
type F {
	a: i32
	b: i32
}

mut data scores: [i32, 8]
data f = F {}

data first = mut &scores[0]
data end = first + 8        // ok: only holds an address
*(first + 3) = 7            // writes 'scores[3]'

data b = *(&f.a + 1)        // 'f.b'
```

##### Null Address
`null_addr` is the *only* pointer literal: an address to nothing. *Only* a *nullable* type may hold it. A nullable pointer, written as `?*T`, carries access like any other, as in `mut ?*T`.

A `*T` may be used wherever a `?*T` is expected. 

`?&x` may be used to obtain an *address-value* of type `?*T`.

The default value of `?*T` is `null_addr`, while `*T` has *no* default value, so it must always be provided, just as with [@[NoDefault]](Attributes.md) annotated fields.

Dereferencing `null_addr` is an error that can *optionally* be [checked at runtime](Build%20Modes.md#Runtime-Checked%20Errors).

The *null-test* operator `?` yields `true` if its operand does *not* hold `null_addr`. It may be [specialized](Procedures.md#Operators), which allows any type to be tested like a nullable pointer.
```kotlin
mut data health = 100

data target: mut ?*i32 = mut &health
data inferred = ?&health  // ?*i32

data defaulted: ?*i32  // 'null_addr'

if target? {
	*target += 1 // only runs if 'target' holds an address
}

data invalid: *i32 = null_addr  // error: '*i32' cannot hold 'null_addr'
data unknown: *i32              // error: '*i32' has no default value
```

A `?*T` may be used wherever a `*T` is expected *only* where the compiler can see that its address is not `null_addr`.
```kotlin
fn Heal(target: mut *i32) {
	*target += 10
}

mut data found: mut ?*i32 = Find()

Heal(found)     // error: 'found' may hold 'null_addr'

if found? {
	Heal(found)    // ok: 'found' is not 'null_addr'
	found = Find()
	Heal(found)    // error: 'found' was written after its test
}

if not found? {
	return
}
Heal(found)     // ok: 'found' is not 'null_addr'

Heal(null_addr) // error: '*i32' cannot hold 'null_addr'
```

##### Opaque Pointers
A pointer written as `*` alone is *opaque*. Nothing is known about what its address resolves to, so it supports *no* operations through it. Like any pointer, it carries access, as in `mut *`, and may be nullable, as in `?*`.

Any pointer may be used wherever an opaque pointer of the same or lesser access is expected.

An opaque pointer is converted to another pointer type *only* through a [conversion](Types.md#Conversions), as in `(*i32)(opaque)`. The conversion target's access may not exceed the opaque pointer's own; otherwise the conversion is a compile error. Converting it to any type other than the one it was made from, or one that type may be [copied into](#Access), is *undefined behaviour*, unless the conversion is a [reinterpretation](#Reinterpreting%20Pointers). **Sceptre** warns wherever it can detect such a conversion.
```kotlin
mut data health = 100

data opaque: * = &health                // an address, with read access
data opaque_writer: mut * = mut &health // with write access
data nullable: ?* = null_addr           // nullable

data value = *opaque                    // error: nothing is known about 
                                        // what 'opaque' resolves to
										
data reader = (*i32)(opaque_writer)     // ok: drops write access
data writer = (mut *i32)(opaque)        // error: 'opaque' only has read access
```

##### Reinterpreting Pointers
A pointer to one type is converted to a pointer to another type *only* through a [reinterpretation](Types.md#Reinterpretation):

`@[Reinterpret] (*u32)(some_pointer)`

The result holds the *same* address, but assumes a different *target-type*.

A valid reinterpretation either preserves or narrows access; the access of each pointer it yields, including pointers inside composite data, is compared with:
- the access of the source pointer, or
- the binding at the source's address, if 
	- no source pointer is available, and
	- the target binding is known to the compiler 

A reinterpretation that widens access is a compile error wherever the compiler can see it. Where it cannot, if an invalid form of access is attempted, the behaviour is *undefined*. 

A read or write through a reinterpreted pointer treats the bytes at its address as data of its *target-type*. Those bytes *must* be at least the size of that type, aligned for it, and, when read, a value that type can hold; otherwise the behaviour is *undefined*.
```kotlin
mut data health: i32 = 100
data level: i32 = 3

data bits = @[Reinterpret] (*u32)(&health)         // the same address
                                                   // read as a 'u32'
												   
data address = @[Reinterpret] usize(&health)       // the address
                                                   // as an integer
												   
data reader = @[Reinterpret] (*i32)(address)       // the same address
                                                   // with read access
												   
data restored = @[Reinterpret] (mut *i32)(address) // ok: 'health' is mutable

data writer = @[Reinterpret] (mut *u32)(&health)   // error: '&health'
                                                   // only has read access

data hidden = @[Reinterpret] usize(&level)         // the address of 'level'
                                                   // as an integer
											
// error: 'level' is immutable	   
data forged = @[Reinterpret] (mut *i32)(hidden)    


fn Forge(raw: usize) {
	data target = @[Reinterpret] (mut *i32)(raw) // ok: the binding is unknown
	*target = 5                                  // undefined behaviour if
	                                             // the binding is immutable
}

Forge(address)                                   // ok: 'health' is mutable
Forge(hidden)                                    // undefined behaviour:
                                                 // 'level' is immutable
```
```kotlin
type Reader {
	target: *i32
}

type Writer {
	target: mut *i32
}

data view = Reader {&health}
data widened = @[Reinterpret] Writer(view) // error: 'view.target' 
                                           // has no write access
```

##### Strict Aliasing
A type annotated with `@[StrictAliasing]` is *strict*:
- Data of a strict type is *only* written as that type, or as the types of its fields.
- A pointer to a strict type *only* points to data of that type.

The compiler may therefore assume that a write through a pointer to any other type leaves strict data unchanged.

A [reinterpretation](#Reinterpreting%20Pointers) is a compile error if:
- it yields a pointer to a strict type from a pointer to another type, or
- it yields a pointer with *write* access from a pointer to a strict type, or to data containing one.

Breaking these rules by a route the compiler cannot see, such as through an opaque pointer or an integer, is *undefined behaviour*. **Sceptre** warns wherever it can detect it.
```kotlin
@[StrictAliasing]
type Particle {
	position: Vec2
	life: f32
}

mut data particle = Particle {}

// ok: a read-only view
data view = @[Reinterpret] (*[byte, 12])(&particle)      

// error: 'Particle' is strict
data writer = @[Reinterpret] (mut *[byte, 12])(mut &particle) 

// error: 'Particle' is strict
data fake = @[Reinterpret] (*Particle)(view)                  
```
> [!note]
> `@[StrictAliasing]` is provisional.

##### Aliases
An *alias* is a binding to existing data, declared with the `alias` keyword. It is initialized with the address-of punctuator: `&x` aliases `x` with *read* access, and `mut &x` with *write* access.

An alias is used *exactly* like the data it aliases. It holds *no* data of its own, so it can *never* be re-pointed, and `mut alias` does not exist.

Pointers *cannot* be aliased.

Aliases *cannot* be dereferenced. Attempting to do so is a compile error.
```kotlin
mut data player = Player {}

alias health = &player.health
alias position = mut &player.position

position.x += 1 // writes 'player.position.x'
health = 5      // error: 'health' only has read access
```
An alias may *only* be declared in *local-scope*. To hold an address in a [parameter](Procedures.md#Parameters) or [field](Types.md#Composite%20Types), you must use a pointer.