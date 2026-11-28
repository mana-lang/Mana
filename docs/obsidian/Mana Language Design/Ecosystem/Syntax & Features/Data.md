
##### Expressions
```kotlin
import std.fmt
    
fn Main() {
    fmt.PrintLine(5 + 2)
    fmt.Print("Hello" + " world!\n")
    fmt.Print("I have {} oranges", 3)
}
```
>[!tip] Output
>7
> Hello world!
> I have 3 oranges

##### Declarations
Mana allows you to store data in *bindings*, which are *immutable* by default. This requires them to be initialized as soon as they're declared.

Bindings may be declared with the `data` keyword, which is *contextual*; it is only a keyword when it introduces a declaration, and may be used as an identifier anywhere else.
```kotlin  
fn Main() {
    data two = 2
    data four = two + two 
    four += 1 // won't compile
}
```
>[!error] Error
>Attempt to assign to immutable data bound by `four`

##### Bound and Unbound Data
Data held by a binding is considered *bound*. This applies to primitives, array elements, composite fields, and the data of a resolved *address-value*.

All other data is *unbound*, such as literals, the results of invocations, moved data (`$x`) and *address-value* expressions (`&x`).

Unbound data is *never* copied. It becomes bound by whatever it initializes.

Unbound data is *immutable*.
```kotlin
data health = 100      // '100' is unbound, and becomes bound by 'health'
data copy = health     // 'health' is bound, so this is a copy
data spawned = Spawn() // the result of 'Spawn()' becomes bound by 'spawned'
```

##### Mutability
To be able to modify bound data in Mana, you must qualify a `data` declaration with the `mut` keyword. This creates a *mutable binding*.

A binding is the name for exactly one address, and its mutability is a property of the binding. When you modify a mutable binding, you are altering the data stored at that binding's address, rather than re-binding to new data.

In other words: altering a mutable binding has *no* intrinsic effect on storage size or location.
```kotlin
import std.fmt
    
fn Main() {
	mut data number = 4320
	number = 15 // '15' is unbound, and replaces '4320'
	number += 7
	fmt.Print("Catch-{number}")
}
```
>[!tip] Output
>Catch-22

Immutable data is mutable while it is being initialized, and while it is being destroyed.

##### Default Initialization
In the absence of an initializer, data will still be initialized with a default value.
```kotlin
data x: i32

fmt.Print("{x}")
```
>[!tip] Output
> 0
- For *primitive* types, the default value is the result of conversion from `0` to the given type.
- For *enumerated* types, the default value is the *first* enumeration.
- *Composite* types will default each of their individual fields.

You may only omit an initializer for a declaration including a type annotation.
```kotlin
data x
```
>[!error] Error
> Binding `x` has neither an initializer nor an annotation.

##### Initialization Blocks
A data declaration may *target* a block with the *target operator* `=>`. 
This is an *initialization block*:
```kotlin
data x: i32 => {
	// 'x' has already been default-initialized here
	// within this block, 'x' is mutable
	RunSomeFunc()
	DoSomeTest()
	x = FetchResult()
}
// 'x' is immutable from here on
```
Within an initialization block, initialization happens in three steps:
1. The data is *default-initialized*.
2. The block runs. Within it, the data is *mutable*. Assignments within the block are regular assignments to the default-initialized data, and because it has a default value, you may read it before your first assignment.
3. When the block ends, initialization is complete. Unless it was declared `mut`, the data is *immutable* from then on.

Initialization blocks allow you to build up data step by step, without having to make it mutable.
```kotlin
data player: Player => {
	player.name = LoadName()
	player.health = PlayerMaxHealthDefault
	
	if hardcore {
		player.lives = 1
	} else {
		player.lives = 5
	}
}
```

Since the data is default-initialized first, a declaration with an initialization block *must* include a type annotation.

A declaration may also target control flow, such as an `if` or a `loop`. See [Control Flow](Control%20Flow.md).
##### Assignment Semantics
When *bound* data is assigned to a binding, it is *always* treated as a *copy*. The new binding holds its own value, and changes made to the original are *never* visible through it. How a type is copied is defined by its [lifecycle operators](Procedures.md#Lifecycle%20Operators).

- A *copy* simply *duplicates* the data. Where possible, this will manifest as a "*shallow copy*."
- A [pointer](Pointers.md) only *points* to the original data, taking up the size of a `usize`
- A *move* gives the data a new binding and new storage

```kotlin
import std.fmt
    
fn Main() {
	mut data hey = "hey"
	data hi = hey       // this is a copy
	mut data hiya = hey // this is a copy
	hey = "hello"
	
	mut data five = 5
	data num = five // this is a copy
	five = 1
	
	fmt.Print(hey, five, hi, num, hiya)
}
```
>[!tip] Output
> hello1hey5hey

This does *not* mean Mana always duplicates the data in memory. When the compiler can prove that a copy is indistinguishable from *pointing* to the original or *moving* it - for example, because the original is never modified while the new binding is alive, or because the original is never used again - it is free to point to or move the data instead, or simply alias the two bindings. An elided copy does *not* invoke [`operator#`](Procedures.md#Lifecycle%20Operators), whose purpose is *only* to copy. A copy written as `#x` is *never* elided.

In other words, optimizations may *never* affect behaviour in an observable way, other than allowing the same behaviour to execute faster.

Short of unnoticeable optimizations, addresses and moves in Mana are *always explicit*. 

##### Assignment Annotation
By default, assignment *copies*. You can explicitly tell Mana to handle the assignment differently using an *assignment annotation*: `#` to *force* a copy, `&` to take its *address*, and `$` to *move*.
```kotlin
import std.fmt
    
fn Main() {
	data spell = "Stupefy"
	
	data copy = spell  // copy
	data ptr  = &spell // address
	data move = $spell // move
	
	fmt.Print(copy) // ok
	fmt.Print(move) // ok
	
	fmt.Print(*ptr)  // won't compile
	fmt.Print(spell) // won't compile
}
```
>[!danger] Error
> Data `spell` was invalidated by an earlier move, and cannot be used
> 
> Pointer `ptr` was invalidated by an earlier move of the data it points to, and cannot be used

In the above example, `spell` became invalidated, because it was *moved* into `move`. `ptr` was invalidated along with it, because a move gives the data new storage, so *every* pointer to the moved data is invalidated.

A *move* acts on *bindings*. It takes the data bound by one binding and binds it to another, giving the data a new owner and new storage. The data itself is *not* modified, so immutable data may be moved.

What a move leaves behind depends on the mutability of its source:
- An *immutable* binding is *invalidated*.
- A *mutable* binding is *default-initialized*. If its type cannot be default-initialized, it is invalidated instead.

A binding is *invalidated* when it no longer holds data. An invalidated binding holds [`none`](Types.md#None): it cannot be used in any expression, and it has nothing to destroy.

A *field* may *only* be moved out of *mutable* data, which leaves the field default-initialized. To move out of immutable data, the *whole* binding must be moved.
```kotlin
mut data request = Request {}
data result = $request.result // 'request.result' is default-initialized
request.Retry()               // ok: 'request' is still whole

data order = Order {}
data item = $order.item       // error: 'order' is immutable
```

If the field cannot be default-initialized, it is invalidated instead, and its data cannot be used as a whole until the field is assigned again. Destroying the data counts as such a use.
```kotlin
fn Fine() {
	mut data player = Player {}
	data id = $player.id // 'player.id' is invalidated
	player.id = NextId() // 'player' is complete again
}

fn Broken() {
	mut data player = Player {}
	data id = $player.id
}                        // error: 'player' is destroyed while 'player.id' is invalidated
```

A binding invalidated on *some* paths is invalidated where those paths rejoin; on the paths where it still holds data, that data is destroyed there. Assigning to an invalidated mutable binding initializes it again.
```kotlin
fn Cast(spell: Spell) {
	if spell.instant {
		Resolve($spell)
		return         // this path leaves, so it never rejoins
	}

	queue.Push($spell) // 'spell' is still valid here
}
```

How data arrives at its new binding is defined by [`operator$`](Procedures.md#Lifecycle%20Operators).

This feature is an important part of how Mana handles *ownership*, which will be discussed later.

##### Type annotations
All data in Mana is *strongly and statically typed*. 

This means the types of all values must be known at compile-time, and data may not be assigned a value of a type that doesn't match its own, unless it [converts implicitly](Types.md#Conversions).

Data declarations may have *explicit* type annotations. This may be useful if you want to convert certain types, or ensure a variable's type doesn't silently change e.g. in the case of a function's return type being modified unexpectedly.
```kotlin
import std.fmt
    
fn Main() {
	data x: i32 = 5
	
	// 'x' and '2' are silently converted to f64 here
	data f: f64 = x * 2  
	
	// unassigned data is zeroed by default
	data z: i64
	
	fmt.Print("x: {x}\nf: {f}\nz: {z}")
}
```
>[!tip] Output
> x: 5
> f: 10.0
> z: 0

##### Uninitialized Data
Unassigned data declarations are zeroed by default in Mana. To leave it uninitialized, you must do so explicitly with the `@[NoInit]` attribute.
```kotlin
import std.fmt

fn Main() {
	// data will be uninitialized.
    @[NoInit] mut data x: bool
    
    // using it is either a compile error, or undefined behaviour
    fmt.Print(x) 
}
```
>[!danger] Error
>Data `x` was not initialized, but an attempt was made to read from it

This attribute can *only* be used with *mutable* data declarations. Immutable data bindings *cannot* be left uninitialized, as they would be permanently unusable.

Immutable declarations with an [initialization block](#Initialization%20Blocks) are no exception. There is no need for `@[NoInit]` there: whenever a block writes its data before reading it, the default value is never observed, so the compiler is free to skip default initialization entirely.

It also does this *outside* of initialization blocks, so `@[NoInit]` is generally unnecessary.
 
##### Constants
Compile-time constants are created with the `const` keyword.
They *must* have their type annotated, and cannot be unassigned.

Constants may only be assigned *constant expressions*. 
This includes other constants, as well as any other expressions that evaluate to a constant, such as value literals and constant procedures.
```kotlin
const Pi: f64 = 3.14159265358979
const RadCircle: f64 = 2 * Pi

const SolPlanets = 8 
const Something: string
```
>[!danger] Error
> Constant `SolPlanets` was not annotated
> Constant `Something` was not assigned

##### Module Data
Data declared at module scope is *module data*. Like a constant, its initializer *must* be a constant expression. Module data is initialized before any code runs.

This also applies to [allocators](Memory.md#Allocator%20Declarations) declared at module scope.
```kotlin
mut data score: i32 = 0
mut data config: Config
data settings = LoadSettings("game.cfg")
```
>[!danger] Error
> Module data `settings` was not initialized with a constant expression

Module data is destroyed when the program exits, in *reverse import order* of its Artifacts. Within an Artifact, the order of destruction is *unspecified*, unless annotated with `@[Outlive(n)]`.

Annotated module data is destroyed *after* all unannotated module data of its Artifact, in *descending* order of `n`, so that `1` is destroyed *last*. Within an Artifact, `n` *must* be unique, and the values used *must* run from `1` without gaps.
```kotlin
@[Outlive(1)] mut data log: LogFile        // destroyed last
@[Outlive(2)] mut data profiler: Profiler  // destroyed before 'log'
```

##### Lists
Lists may be declared via a *list-expression*, and indexed via the *indexing operator*.
```kotlin
data numbers = [5, 10, 15, 20, 25]
fmt.Print("{numbers[2]}")
```
>[!tip] Output
>15

List types are deduced from their members. If: 
- *All* elements in a *list-expression* are of the *same type* as its *first* element
	- That list is an *array-expression*
- *Any* element in a *list-expression* has a type different from its *first* element
	- That list is a *tuple-expression* 

List types are annotated by surrounding a data type with square brackets.
```kotlin
data tuple = [3.5, 2.2859, 8.3, "how'd i get here", 16.323]
data values: [f32] = [3.5, 2.2859, 8.3, "how'd i get here", 16.323]
```
>[!danger] Error
> Data `values` was declared as an array of `f32`, but was assigned a `string`

The *array-type-specifier* takes the form `[T, N]` where:
- `T` is any extant type
- `N` is any integral constant

The integral constant specifies the *size* of the array, and may be omitted in any scenario where the array is immediately assigned.

If the array is *not* immediately assigned, its size *must* be specified in the declaration.

An array which is not immediately assigned will have all its values *zeroed* by default. Much like scalar data, if you want it to be uninitialized, it must be annotated with `@[NoInit]`.
```kotlin
// creates immutable 'x' of size '5' with type 'f64'
// all its elements will have the value '0.0'
data x: [f64, 5] 

// error
data y: [f64] 

// will be uninitialized
@[NoInit] mut data z: [i32, 8]

// error
@[NoInit] data w: [i32, 8]
```
>[!danger] Error
> Data `y` was declared as an array of `f64`, but was not assigned, and has no size specifier
> 
> Data `w` was annotated with `@[NoInit]`, but it is immutable. There is no situation where it could be used

Indexing an array of size `N` with a constant index outside `0` to `N - 1` is a *compile error*. Any other out-of-bounds index is a [runtime-checked error](Build%20Modes.md#Runtime-Checked%20Errors).
```kotlin
data scores: [i32, 4]

data a = scores[7] // error: 7 is out of bounds for '[i32, 4]'
data b = scores[i] // checked at runtime
```

An *empty-list* expression `[]` is valid, but its type *must* be specified in the declaration.

The *tuple-type-specifier* takes the form `[T1, T1, T2, T3, T1, Etc]` where each entry is any extant type, matching *exactly* with the order of declaration of the tuple's literal.