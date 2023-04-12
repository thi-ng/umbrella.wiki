A dictionary of common terms and abbreviations used throughout the
thi.ng/umbrella environment. Where relevant links to related references &
packages are provided too.

**Alphabetical index**

[A](#a) [B](#b) [C](#c) [D](#d) [E](#e) [F](#f) [G](#g) [H](#h) [I](#i) [K](#k)
[L](#l) [M](#m) [N](#n) [O](#o) [P](#p) [R](#r) [S](#s) [T](#t) [W](#w) [Z](#z)

## A

### Adjacency

The information that two or more elements are somehow connected to each other,
either conceptually, structurally/topologically or in any other abstract manner.
Here the term is usually mentioned in relation to [graphs](#graph) and matrices
describing graphs.

- [@thi.ng/adjacency](https://github.com/thi-ng/umbrella/blob/develop/packages/adjacency)
- [@thi.ng/bitfield](https://github.com/thi-ng/umbrella/blob/develop/packages/bitfield)
- [@thi.ng/spare](https://github.com/thi-ng/umbrella/blob/develop/packages/sparse)

### Allocator

Memory allocator. Used by/for object or vector pools and for [WebAssembly
interop](#webassembly).

- [@thi.ng/malloc](https://github.com/thi-ng/umbrella/blob/develop/packages/malloc)
- [@thi.ng/soa](https://github.com/thi-ng/umbrella/blob/develop/packages/soa)
- [@thi.ng/vector-pools](https://github.com/thi-ng/umbrella/blob/develop/packages/vector-pools)
- [@thi.ng/wasm-api](https://github.com/thi-ng/umbrella/blob/develop/packages/wasm-api)


### Array of Structures

Conventional memory layout in which complex data structures are laid out in
interleaved/[strided](#strided-layout) manner. E.g. A 3D vector consists of X,
Y, Z components. In _AoS_ layout an array of such vectors would be stored as `X
Y Z X Y Z X Y Z ...`.

For an alternative layout see [Structure of Arrays (SoA)](#structure-of-arrays).

- [@thi.ng/soa](https://github.com/thi-ng/umbrella/blob/develop/packages/soa)
- [@thi.ng/vector-pools](https://github.com/thi-ng/umbrella/blob/develop/packages/vector-pools)

### AssemblyScript

A TypeScript-like language which compiles directly to [WebAssembly](#webassembly).

- [assemblyscript.org](https://www.assemblyscript.org/)
- [@thi.ng/simd](https://github.com/thi-ng/umbrella/blob/develop/packages/simd)

### Associative data structure

A data structure which associates [keys](#key) with values and allows values to
be referred to via these keys. Examples include JavaScript objects (where keys
are usually called "properties") and `Map`s.

- [@thi.ng/associative](https://github.com/thi-ng/umbrella/blob/develop/packages/associative)
- [@thi.ng/adjacency](https://github.com/thi-ng/umbrella/blob/develop/packages/adjacency)

### AxiDraw

A popular pen plotter designed & sold by [Evil Mad Scientist Labs](https://)

Related packages:

- [@thi.ng/axidraw](https://github.com/thi-ng/umbrella/blob/develop/packages/axidraw)
- [@thi.ng/geom-axidraw](https://github.com/thi-ng/umbrella/blob/develop/packages/geom-axidraw)

## B

### Bit field

A 1D, array-like data structure which uses individual bits to store boolean
states in a highly (memory) efficient manner. E.g. Useful when dealing with a
large number elements and tracking if an item has already been visited or not.

- [@thi.ng/bitfield](https://github.com/thi-ng/umbrella/blob/develop/packages/bitfield)

### Bit matrix

2D version of a [Bit field](#bit-field), e.g. used to store [adjacency
information](#adjacency) between nodes in a [graph](#graph).

- [@thi.ng/bitfield](https://github.com/thi-ng/umbrella/blob/develop/packages/bitfield)

### Bit Stream

A stream abstraction for binary data, providing bitwise read/write access

- [@thi.ng/bitstream](https://github.com/thi-ng/umbrella/blob/develop/packages/bitstream)

## C

### Cellular Automata

- [@thi.ng/cellular](https://github.com/thi-ng/umbrella/blob/develop/packages/cellular)

### Code generation

The concept of generating (instead of manually writing) source code via an
algorithm. Usually based on some form of input data structure, but both
granularity and mechanism used is highly context specific. E.g. in
thi.ng/vectors, hundreds of small, one-line functions are generated, whereas
other packages generate kilobytes of complex program code.

- [@thi.ng/gp](https://github.com/thi-ng/umbrella/blob/develop/packages/gp)
- [@thi.ng/parse](https://github.com/thi-ng/umbrella/blob/develop/packages/parse)
- [@thi.ng/pixel](https://github.com/thi-ng/umbrella/blob/develop/packages/pixel)
- [@thi.ng/shader-ast](https://github.com/thi-ng/umbrella/blob/develop/packages/shader-ast)
- [@thi.ng/shader-ast-stdlib](https://github.com/thi-ng/umbrella/blob/develop/packages/shader-ast-stdlib)
- [@thi.ng/vectors](https://github.com/thi-ng/umbrella/blob/develop/packages/vectors)
- [@thi.ng/webgl](https://github.com/thi-ng/umbrella/blob/develop/packages/webgl)
- [@thi.ng/wasm-api-bindgen](https://github.com/thi-ng/umbrella/blob/develop/packages/wasm-api-bindgen)

### Comparator

A function which decides about the ordering of 2 given elements. Usually
provided to a sorting algorithm to implement arbitrary sort criteria.

- [@thi.ng/arrays](https://github.com/thi-ng/umbrella/blob/develop/packages/arrays)
- [@thi.ng/compare](https://github.com/thi-ng/umbrella/blob/develop/packages/compare)

### Composition (functional)

TODO

`h(x) =

Also see [Higher order functions](#higher-order-function).

- [@thi.ng/compose](https://github.com/thi-ng/umbrella/blob/develop/packages/compose)

### Convolution

- [Blog post](https://medium.com/@thi.ng/of-umbrellas-transducers-reactive-streams-mushrooms-pt-3-a1c4e621db9b)
- [@thi.ng/cellular](https://github.com/thi-ng/umbrella/blob/develop/packages/cellular)
- [@thi.ng/colored-noise](https://github.com/thi-ng/umbrella/blob/develop/packages/colored-noise)
- [@thi.ng/pixel](https://github.com/thi-ng/umbrella/blob/develop/packages/pixel)
- [@thi.ng/transducers](https://github.com/thi-ng/umbrella/blob/develop/packages/transducers)

## D

### DAG

Abbreviation for [Directed Acyclic Graph](#directed-acyclic-graph)

### Data Oriented Design

TODO

Also see [Entity Component System](#entity-component-system), [SIMD](#simd),
[Structure of Arrays](#structure-of-arrays), [WebAssembly](#webassembly),
[Zig](#zig).

- [Wikipedia](https://en.wikipedia.org/wiki/Data-oriented_design)
- [@thi.ng/ecs](https://github.com/thi-ng/umbrella/blob/develop/packages/ecs)
- [@thi.ng/simd](https://github.com/thi-ng/umbrella/blob/develop/packages/simd)
- [@thi.ng/soa](https://github.com/thi-ng/umbrella/blob/develop/packages/soa)
- [@thi.ng/vector-pools](https://github.com/thi-ng/umbrella/blob/develop/packages/vector-pools)

### Declarative

Instead of writing programs instructing the machine to perform a certain
sequence of precise instructions directly (aka the [imperative
model](#imperative-programming)), in a more declarative approach one merely
provides ("declares") a set of inputs (data) and completely delegates all other
decision making w.r.t. order & control flow to the underlying process/algorithm,
hence much reducing the cognitive load required (for the human) to perform the
task at hand.

- [Wikipedia](https://en.wikipedia.org/wiki/Declarative_programming)

### Digital Signal Processing

TODO

- [@thi.ng/dsp](https://github.com/thi-ng/umbrella/blob/develop/packages/dsp)
- [@thi.ng/dsp-io-wav](https://github.com/thi-ng/umbrella/blob/develop/packages/dsp-io-wav)
- [@thi.ng/math](https://github.com/thi-ng/umbrella/blob/develop/packages/math)

### Directed Acyclic Graph

A special type of [graph](#graph) in which no directed cycles (loops) are
allowed.

- [Wikipedia](https://en.wikipedia.org/wiki/Directed_acyclic_graph)
- [@thi.ng/dgraph](https://github.com/thi-ng/umbrella/blob/develop/packages/dgraph)
- [@thi.ng/dgraph-dot](https://github.com/thi-ng/umbrella/blob/develop/packages/dgraph-dot)

### Domain Specific Language

TODO

- [Wikipedia](https://en.wikipedia.org/wiki/Domain-specific_language)
- [@thi.ng/parse](https://github.com/thi-ng/umbrella/blob/develop/packages/parse)
- [@thi.ng/pointfree](https://github.com/thi-ng/umbrella/blob/develop/packages/pointfree)
- [@thi.ng/pointfree-lang](https://github.com/thi-ng/umbrella/blob/develop/packages/pointfree-lang)
- [@thi.ng/sexpr](https://github.com/thi-ng/umbrella/blob/develop/packages/sexpr)
- [@thi.ng/shader-ast](https://github.com/thi-ng/umbrella/blob/develop/packages/shader-ast)

### DOD

Abbreviation for [Data Oriented Design](#data-oriented-design)

### Dot

The native file format of [Graphviz](https://graphviz.org), a popular
visualization software for directed and undirected [graphs](#graph). You can
find a comprehensive syntax guide here:

- [Syntax guide](http://www.graphviz.org/pdf/dotguide.pdf)
- [@thi.ng/dot](https://github.com/thi-ng/umbrella/blob/develop/packages/dot)
- [@thi.ng/dgraph-dot](https://github.com/thi-ng/umbrella/blob/develop/packages/dgraph-dot)
- [@thi.ng/rstream-dot](https://github.com/thi-ng/umbrella/blob/develop/packages/rstream-dot)

### DSL

Abbreviation for [Domain Specific Language](#domain-specific-language)

### DSP

Abbreviation for [Digital Signal Processing](#digital-signal-processing)

## E

### Eager evaluation

The default mode of program evaluation, i.e. an algorithm will consume and
process available inputs as much as possible without interruption. Opposite of
[lazy evaluation](#lazy-evaluation).

### ECS

See [Entity Component System](#entity-component-system)

### Endianness

The byte order of numeric values requiring a multi-byte representation. This
order can be both predetermined by hardware and software platforms. In Little
Endian, the least significant byte (LSB) is stored first. Conversely, on a Big
Endian platform, the most significant byte (MSB) is stored first.

- [Wikipedia](https://en.wikipedia.org/wiki/Endianness)

### Entity Component System

A powerful software architecture (and alternative to [Object Oriented
Programming](#oop)) which uses composition instead of inheritance to define
complex (and changing) data structures/entities from simple data components.
Users can then define queries & systems to operate on all entities which have
certain components.

ECS architectures

- [Wikipedia](https://en.wikipedia.org/wiki/Entity_component_system)
- [@thi.ng/ecs](https://github.com/thi-ng/umbrella/blob/develop/packages/ecs)
- [@thi.ng/idgen](https://github.com/thi-ng/umbrella/blob/develop/packages/idgen)

## F

### Fast Fourier Transform

TODO

- [Wikipedia](https://en.wikipedia.org/wiki/Fast_Fourier_transform)
- [@thi.ng/dsp](https://github.com/thi-ng/umbrella/blob/develop/packages/dsp)

### FFT

Abbreviation for [Fast Fourier Transform](#fast-fourier-transform)

### Finite State Machine

TODO

- [@thi.ng/parse](https://github.com/thi-ng/umbrella/blob/develop/packages/parse)
- [@thi.ng/sax](https://github.com/thi-ng/umbrella/blob/develop/packages/sax)
- [@thi.ng/transducers-fsm](https://github.com/thi-ng/umbrella/blob/develop/packages/transducers-fsm)

### FSM

Abbreviation for [Finite State Machine](#finite-state-machine)

### Functional programming

A programming style focused on solving tasks primarily via the application and
composition of functions rather than [imperative](#imperative-programming)
program flow and control structures.

Also see [Composition](#composition-functional) and [Higher Order
Functions](#higher-order-function).

- [@thi.ng/compose](https://github.com/thi-ng/umbrella/blob/develop/packages/compose)
- [@thi.ng/defmulti](https://github.com/thi-ng/umbrella/blob/develop/packages/defmulti)
- [@thi.ng/parse](https://github.com/thi-ng/umbrella/blob/develop/packages/parse)
- [@thi.ng/transducers](https://github.com/thi-ng/umbrella/blob/develop/packages/transducers)

### Fuzzy Logic

TODO

- [Wikipedia](https://en.wikipedia.org/wiki/Fuzzy_logic)
- [@thi.ng/fuzzy](https://github.com/thi-ng/umbrella/blob/develop/packages/fuzzy)
- [@thi.ng/fuzzy-viz](https://github.com/thi-ng/umbrella/blob/develop/packages/fuzzy-viz)

## G

### Generator function

A type of function which can be suspended and be used as fundamental building block to implement [cooperative multitasking](https://en.wikipedia.org/wiki/Cooperative_multitasking) and pull-based

### GLSL

C-like programming language used for [Shader programming](#shader), specifically
OpenGL/[WebGL](#webgl).

- [@thi.ng/shader-ast](https://github.com/thi-ng/umbrella/blob/develop/packages/shader-ast)
- [@thi.ng/shader-ast-glsl](https://github.com/thi-ng/umbrella/blob/develop/packages/shader-ast-glsl)
- [@thi.ng/shader-ast-stdlib](https://github.com/thi-ng/umbrella/blob/develop/packages/shader-ast-stdlib)
- [@thi.ng/webgl](https://github.com/thi-ng/umbrella/blob/develop/packages/webgl)
- [@thi.ng/webgl-shadertoy](https://github.com/thi-ng/umbrella/blob/develop/packages/webgl-shadertoy)

### GPU

Graphics Processing Unit, aka graphics cards (incl. onboard & mobile versions).

### GPGPU

General Purpose GPU processing. The ability or technique to utilize [GPU](#gpu)
hardware not only for graphics or visualization, but to perform other
computations, exploiting the massively parallel architecture of GPUs to achieve
much better performance than using the CPU.

- [@thi.ng/shader-ast](https://github.com/thi-ng/umbrella/blob/develop/packages/shader-ast)
- [@thi.ng/shader-ast-stdlib](https://github.com/thi-ng/umbrella/blob/develop/packages/shader-ast-stdlib)
- [@thi.ng/webgl](https://github.com/thi-ng/umbrella/blob/develop/packages/webgl)
- [@thi.ng/webgl-shadertoy](https://github.com/thi-ng/umbrella/blob/develop/packages/webgl-shadertoy)

### Graph

TODO

- [Wikipedia](https://en.wikipedia.org/wiki/Graph_(discrete_mathematics))
- [@thi.ng/adjacency](https://github.com/thi-ng/umbrella/blob/develop/packages/adjacency)
- [@thi.ng/dot](https://github.com/thi-ng/umbrella/blob/develop/packages/dot)
- [@thi.ng/dgraph](https://github.com/thi-ng/umbrella/blob/develop/packages/dgraph)
- [@thi.ng/dgraph-dot](https://github.com/thi-ng/umbrella/blob/develop/packages/dgraph-dot)
- [@thi.ng/rstream](https://github.com/thi-ng/umbrella/blob/develop/packages/rstream)
- [@thi.ng/rstream-graph](https://github.com/thi-ng/umbrella/blob/develop/packages/rstream-graph)
- [@thi.ng/rstream-query](https://github.com/thi-ng/umbrella/blob/develop/packages/rstream-query)
- [@thi.ng/system](https://github.com/thi-ng/umbrella/blob/develop/packages/system)

## H

### Hiccup

An [S-expression](#s-expression) inspired data structure convention to encode
(not only) hierarchical data using a language's built-in array literals. The
basic convention is: `["tag", { attribs }, children]`, where `tag` is can be
e.g. an HTML tag or SVG shape name, or any other context specific identifier.
The attributes (in 2nd position) are usually reserved for arbitrary metadata and
`children` can be any other data and are optional (again, all context
specific!).

This overall format lends itself very well to many processing and (code)
generation contexts, as well as interchange and serialization formats... It's
widely used throughout thi.ng/umbrella:

- [@thi.ng/axidraw](https://github.com/thi-ng/umbrella/blob/develop/packages/axidraw)
- [@thi.ng/geom](https://github.com/thi-ng/umbrella/blob/develop/packages/geom)
- [@thi.ng/hiccup](https://github.com/thi-ng/umbrella/blob/develop/packages/hiccup)
- [@thi.ng/hiccup-canvas](https://github.com/thi-ng/umbrella/blob/develop/packages/hiccup-canvas)
- [@thi.ng/hiccup-css](https://github.com/thi-ng/umbrella/blob/develop/packages/hiccup-css)
- [@thi.ng/hiccup-html](https://github.com/thi-ng/umbrella/blob/develop/packages/hiccup-html)
- [@thi.ng/hiccup-svg](https://github.com/thi-ng/umbrella/blob/develop/packages/hiccup-html)
- [@thi.ng/rdom](https://github.com/thi-ng/umbrella/blob/develop/packages/rdom)
- [@thi.ng/rdom-canvas](https://github.com/thi-ng/umbrella/blob/develop/packages/rdom-canvas)
- [@thi.ng/rdom-components](https://github.com/thi-ng/umbrella/blob/develop/packages/rdom-components)

### Higher Order Function

Higher order function, a function which returns another function as result. This
is a common and important [functional programming](#functional-programming)
technique, e.g. used to pre-configure the behavior of a function prior to its
use. Extremely widely used in various thi.ng/umbrella packages.

- [Blog post](https://medium.com/@thi.ng/of-umbrellas-transducers-reactive-streams-mushrooms-pt-2-9c540beb0023)
- [@thi.ng/arrays](https://github.com/thi-ng/umbrella/blob/develop/packages/arrays)
- [@thi.ng/compare](https://github.com/thi-ng/umbrella/blob/develop/packages/compare)
- [@thi.ng/compose](https://github.com/thi-ng/umbrella/blob/develop/packages/compose)
- [@thi.ng/defmulti](https://github.com/thi-ng/umbrella/blob/develop/packages/defmulti)
- [@thi.ng/shader-ast-stdlib](https://github.com/thi-ng/umbrella/blob/develop/packages/shader-ast-stdlib)
- [@thi.ng/strings](https://github.com/thi-ng/umbrella/blob/develop/packages/strings)
- [@thi.ng/transducers](https://github.com/thi-ng/umbrella/blob/develop/packages/transducers)

### HOF

Abbreviation for [Higher Order Function](#higher-order-function).

## I

### IGES

Initial Graphics Exchange Specification, an ancient, but still fairly widespread
graphics file format for exchanging vector graphics & geometry data between a
variety of CAD systems.

- [Wikipedia](https://en.wikipedia.org/wiki/IGES)
- [@thi.ng/iges](https://github.com/thi-ng/umbrella/blob/develop/packages/iges)

### Imperative programming

TODO

Also see in contrast: [Declarative](#declarative)

- [Wikipedia](https://en.wikipedia.org/wiki/Imperative_programming)

### Interface

In software architecture, an interface is an [abstract
contract](https://en.wikipedia.org/wiki/Interface_(computing)#Software_interfaces)
describing an API (a set of operations) and/or data structure (e.g for
configuration objects). Being abstract, interfaces do not provide an
implementation, which must by provided by actual concrete types/classes or the
user. This separation provides a flexible and powerful mechanism to design
highly re-usable & extensible APIs, whilst reducing cognitive load for the user
(who only needs to learn the interface).

Almost all thi.ng/umbrella packages define some interfaces, but the most widely
used/shared ones (incl. dozens of other type definitions) are all in this
package:

- [@thi.ng/api](https://github.com/thi-ng/umbrella/blob/develop/packages/api)

### Interval

An interval represents a numeric value range with different options for describing
the general shape and/or "ends" (if any) on either side (i.e. open/closed).
The documentation of various packages in this monorepo uses the [standardized notation](https://en.wikipedia.org/wiki/ISO_31-11#Sets)
and the following package can be used to define, combine & work with intervals (the
readme also includes various examples):

- [@thi.ng/intervals](https://github.com/thi-ng/umbrella/blob/develop/packages/intervals)

### Iterator / iterable

In the JavaScript context, any data type which implements the standard [iterator
protocol](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterator_protocol).
This includes built-in data types: arrays, maps, sets, strings, classes with
`[Symbol.iterator]` implementations.

Also see [Generator function](#generator-function)

- [@thi.ng/associative](https://github.com/thi-ng/umbrella/blob/develop/packages/associative)
- [@thi.ng/csv](https://github.com/thi-ng/umbrella/blob/develop/packages/csv)
- [@thi.ng/dsp](https://github.com/thi-ng/umbrella/blob/develop/packages/dsp)
- [@thi.ng/grid-iterators](https://github.com/thi-ng/umbrella/blob/develop/packages/grid-iterators)
- [@thi.ng/transducers](https://github.com/thi-ng/umbrella/blob/develop/packages/transducers)
- [@thi.ng/transducers-fsm](https://github.com/thi-ng/umbrella/blob/develop/packages/transducers-fsm)
- [@thi.ng/transducers-binary](https://github.com/thi-ng/umbrella/blob/develop/packages/transducers-binary)
- [@thi.ng/transducers-stats](https://github.com/thi-ng/umbrella/blob/develop/packages/transducers-stats)

## K

### Key

The name or identifier in a `[name, value]` pair/tuple, generally used to write
or look up the pair's value in an [associative data
structure](#associative-data-structure). In some cases keys can be of any data
type, in others (e.g. JavaScript objects), only strings, numbers or symbols are
allowed.

Also see [Value equivalence](#value-equivalence).

## L

### Lane

In the context of thi.ng/umbrella, either a single scalar value within a
[SIMD](#simd) word/register, e.g. the X component of a 4D floating point vector.
In other cases, a lane is a group of bits (e.g. a byte) within a [packed
integer](#packed-integer), e.g. the red color channel of a 32bit ARGB value.

Also see [Endianness](#endianness), [SIMD](#simd), [Swizzling](#swizzle).

- [@thi.ng/binary](https://github.com/thi-ng/umbrella/blob/develop/packages/binary)
- [@thi.ng/pixel](https://github.com/thi-ng/umbrella/blob/develop/packages/pixel)
- [@thi.ng/simd](https://github.com/thi-ng/umbrella/blob/develop/packages/simd)

### Lazy evaluation

TODO

- [@thi.ng/compose](https://github.com/thi-ng/umbrella/blob/develop/packages/compose)
- [@thi.ng/geom-axidraw](https://github.com/thi-ng/umbrella/blob/develop/packages/geom-axidraw)
- [@thi.ng/grid-iterators](https://github.com/thi-ng/umbrella/blob/develop/packages/grid-iterators)
- [@thi.ng/transducers](https://github.com/thi-ng/umbrella/blob/develop/packages/transducers)

### Linked data

TODO

- [@thi.ng/egf](https://github.com/thi-ng/umbrella/blob/develop/packages/egf)
- [@thi.ng/prefixes](https://github.com/thi-ng/umbrella/blob/develop/packages/prefixes)
- [@thi.ng/rstream-query](https://github.com/thi-ng/umbrella/blob/develop/packages/oquery)
- [@thi.ng/rstream-query](https://github.com/thi-ng/umbrella/blob/develop/packages/rstream-query)

## M

### Memoization

TODO

- [Wikipedia](https://en.wikipedia.org/wiki/Memoization)
- [@thi.ng/cache](https://github.com/thi-ng/umbrella/blob/develop/packages/cache)
- [@thi.ng/compose](https://github.com/thi-ng/umbrella/blob/develop/packages/compose)
- [@thi.ng/memoize](https://github.com/thi-ng/umbrella/blob/develop/packages/memoize)

### Multiple Dispatch

TODO

- [Wikipedia](https://en.wikipedia.org/wiki/Multiple_dispatch)
- [@thi.ng/defmulti](https://github.com/thi-ng/umbrella/blob/develop/packages/defmulti)

## N

### Noise

TODO

- [@thi.ng/colored-noise](https://github.com/thi-ng/umbrella/blob/develop/packages/colored-noise)
- [@thi.ng/shader-ast-stdlib](https://github.com/thi-ng/umbrella/blob/develop/packages/shader-ast-stdlib)

## O

### Openness (geometry)

Classification if a geometrical entity defines a boundary of a fully closed or
open shape. E.g. a simple 2D polygon describes a closed shape, whereas an 180°
arc describes an open geometry.

- [@thi.ng/geom](https://github.com/thi-ng/umbrella/blob/develop/packages/geom)
- [@thi.ng/geom-hull](https://github.com/thi-ng/umbrella/blob/develop/packages/geom-hull)
- [@thi.ng/geom-poly-utils](https://github.com/thi-ng/umbrella/blob/develop/packages/geom-poly-utils)
- [@thi.ng/geom-resample](https://github.com/thi-ng/umbrella/blob/develop/packages/geom-resample)
- [@thi.ng/geom-subdiv-curve](https://github.com/thi-ng/umbrella/blob/develop/packages/geom-subdiv-curve)

### Openness (interval)

A classification for numeric intervals, describing if either endpoint of an
interval is included, excluded or even unbounded (i.e. ±∞)

- open
- semi open/closed
- semi unbounded
- closed

- [Wikipedia](https://en.wikipedia.org/wiki/Interval_(mathematics)#Classification_of_intervals)
- [@thi.ng/intervals](https://github.com/thi-ng/umbrella/blob/develop/packages/intervals)
- [@thi.ng/math](https://github.com/thi-ng/umbrella/blob/develop/packages/math)

## P

### Path (data structure)

TODO

A sequence of [keys](#key) and/or numeric indices, describing the access route
to an arbitrary value within a (deeply) nested data structure.

- [@thi.ng/atom](https://github.com/thi-ng/umbrella/blob/develop/packages/atom)
- [@thi.ng/paths](https://github.com/thi-ng/umbrella/blob/develop/packages/paths)
- [@thi.ng/resolve-map](https://github.com/thi-ng/umbrella/blob/develop/packages/resolve-map)

### Polyline

Geometry shape type consisting of at least two points/vertices, defining
consecutive line segments. Polylines can be [open or closed](#openness-geometry).

- [@thi.ng/geom](https://github.com/thi-ng/umbrella/blob/develop/packages/geom)
- [@thi.ng/geom-poly-utils](https://github.com/thi-ng/umbrella/blob/develop/packages/geom-poly-utils)
- [@thi.ng/geom-resample](https://github.com/thi-ng/umbrella/blob/develop/packages/geom-resample)
- [@thi.ng/geom-subdiv-curve](https://github.com/thi-ng/umbrella/blob/develop/packages/geom-subdiv-curve)

### Polymorphic function

TODO

- [@thi.ng/defmulti](https://github.com/thi-ng/umbrella/blob/develop/packages/defmulti)

### PRNG

Pseudo Random Number Generator.

- [@thi.ng/random](https://github.com/thi-ng/umbrella/blob/develop/packages/random)
- [@thi.ng/random-fxhash](https://github.com/thi-ng/umbrella/blob/develop/packages/random-fxhash)

## R

### Reactive

TODO

- [@thi.ng/rstream](https://github.com/thi-ng/umbrella/blob/develop/packages/rstream)
- [@thi.ng/rstream-dot](https://github.com/thi-ng/umbrella/blob/develop/packages/rstream-dot)
- [@thi.ng/rstream-gestures](https://github.com/thi-ng/umbrella/blob/develop/packages/rstream-gestures)
- [@thi.ng/rstream-graph](https://github.com/thi-ng/umbrella/blob/develop/packages/rstream-graph)
- [@thi.ng/rstream-log](https://github.com/thi-ng/umbrella/blob/develop/packages/rstream-log)
- [@thi.ng/rstream-query](https://github.com/thi-ng/umbrella/blob/develop/packages/rstream-query)

### Reducer

TODO

Also see [Functional programming](#functional-programming),
[Transducers](#transducer).

- [Blog post](https://medium.com/@thi.ng/of-umbrellas-transducers-reactive-streams-mushrooms-pt-2-9c540beb0023)
- [@thi.ng/transducers](https://github.com/thi-ng/umbrella/blob/develop/packages/transducers)

## S

### S-expression

TODO

- [Wikipedia](https://en.wikipedia.org/wiki/S-expression)
- [@thi.ng/sexpr](https://github.com/thi-ng/umbrella/blob/develop/packages/sexpr)

### Shader

Generally refers to a program aimed to be run in a [GPU-like](#gpu) context,
traditionally (as the name implies) for shading purposes, but these days for any
type of [GPGPU](#gpgpu) use cases, incl. many types of simulation & ML. For
[WebGL](#webgl), shaders always consist as pair of vertex and fragment shader.
More modern & less restrictive envs (incl. [WebGPU](#webgpu)) also support
compute shaders...

- [@thi.ng/shader-ast](https://github.com/thi-ng/umbrella/blob/develop/packages/shader-ast)
- [@thi.ng/shader-ast-glsl](https://github.com/thi-ng/umbrella/blob/develop/packages/shader-ast-glsl)
- [@thi.ng/shader-ast-js](https://github.com/thi-ng/umbrella/blob/develop/packages/shader-ast-js)
- [@thi.ng/shader-ast-stdlib](https://github.com/thi-ng/umbrella/blob/develop/packages/shader-ast-stdlib)

### SIMD

Single Instruction, Multiple Data. A feature of modern CPUs to process multiple
values (as vectors) in parallel, hence offering substantial speed ups (in some
situations). Also see [Structure Of Arrays](#structure-of-arrays),
[WebAssembly](#webassembly).

- [Wikipedia](https://en.wikipedia.org/wiki/Single_instruction,_multiple_data)
- [@thi.ng/simd](https://github.com/thi-ng/umbrella/blob/develop/packages/simd)

### Strided layout

A memory layout of values which are _not_ stored in a dense or even successive
manner (a more generalized version of [AoS](#array-of-structures)). The stride
length/size refers to the number (and sign) of elements between the actual
values of interest. E.g. there're dozens of functions in the [thi.ng/vectors]()
package supporting strides for both individual vector components and vectors
themselves.

- [@thi.ng/simd](https://github.com/thi-ng/umbrella/blob/develop/packages/simd)
- [@thi.ng/soa](https://github.com/thi-ng/umbrella/blob/develop/packages/soa)
- [@thi.ng/vector-pools](https://github.com/thi-ng/umbrella/blob/develop/packages/vector-pools)
- [@thi.ng/vectors](https://github.com/thi-ng/umbrella/blob/develop/packages/vectors)


### Structure of Arrays

Mmemory layout in which complex data structures are laid out in non-interleaved
manner, using an individual array for each component/field. E.g. A 3D vector
consists of X, Y, Z components. In _SoA_ layout a collection of such vectors
would be stored using 3 arrays:

- `X1 X2 X3 X4 ...`
- `Y1 Y2 Y3 Y4 ...`
- `Z1 Z2 Z3 Z4 ...`

This layout is more favorable to modern CPU architectures, [SIMD](#simd) and the
[Data Oriented Design](#data-oriented-design) approach. For an alternative
layout see [Array of Structures (AoS)](#array-of-structures).

- [@thi.ng/soa](https://github.com/thi-ng/umbrella/blob/develop/packages/soa)
- [@thi.ng/vector-pools](https://github.com/thi-ng/umbrella/blob/develop/packages/vector-pools)

### Sparse

A data representation suitable for "low density" data, i.e. data which contains
a high ratio of "zero" elements. Usually, this term is used in combination with
vectors or matrices.

- [@thi.ng/adjacency](https://github.com/thi-ng/umbrella/blob/develop/packages/adjacency)
- [@thi.ng/associative](https://github.com/thi-ng/umbrella/blob/develop/packages/associative)
- [@thi.ng/ecs](https://github.com/thi-ng/umbrella/blob/develop/packages/ecs)
- [@thi.ng/sparse](https://github.com/thi-ng/umbrella/blob/develop/packages/sparse)

### Swizzle

The ability to (re)compose arrays or vectors by arbitrarily rearranging and
combining their components. A common technique used in [Shader
programming](#shader), conversions between cordinate systems,
[endianness](#endianness), or pixel buffer formats (e.g. ARGB -> ABGR).

- [Wikipedia](https://en.wikipedia.org/wiki/Swizzling_(computer_graphics))
- [@thi.ng/binary](https://github.com/thi-ng/umbrella/blob/develop/packages/binary)
- [@thi.ng/colors](https://github.com/thi-ng/umbrella/blob/develop/packages/colors)
- [@thi.ng/pixel](https://github.com/thi-ng/umbrella/blob/develop/packages/pixel)
- [@thi.ng/vectors](https://github.com/thi-ng/umbrella/blob/develop/packages/vectors)

## T

### Topological ordering

Related to [Directed Acyclic Graphs](#directed-acyclic-graph), describes a
linear ordering of elements (i.e. nodes in the graph) such that each item only
appears _after_ all of its transitive dependencies.

- [Wikipedia](https://en.wikipedia.org/wiki/Topological_sorting)
- [@thi.ng/arrays](https://github.com/thi-ng/umbrella/blob/develop/packages/arrays) ([`topoSort()`](https://docs.thi.ng/umbrella/arrays/functions/topoSort.html) function)
- [@thi.ng/dgraph](https://github.com/thi-ng/umbrella/blob/develop/packages/dgraph)
- [@thi.ng/system](https://github.com/thi-ng/umbrella/blob/develop/packages/system)

### Transducer

TODO

- [Blog post](https://medium.com/@thi.ng/of-umbrellas-transducers-reactive-streams-mushrooms-pt-2-9c540beb0023)
- [@thi.ng/transducers](https://github.com/thi-ng/umbrella/blob/develop/packages/transducers)

### Triple

TODO

Also see [Linked Data](#linked-data).

- [Wikipedia]()
- [@thi.ng/oquery](https://github.com/thi-ng/umbrella/blob/develop/packages/oquery)
- [@thi.ng/rstream-query](https://github.com/thi-ng/umbrella/blob/develop/packages/rstream-query)

## V

### Value equivalence (compare by value)

Checking/comparing values (esp. complex/nested data types) not by their
[pointer](#pointer) (object identity), but by their actual encoded values.

- [@thi.ng/associative](https://github.com/thi-ng/umbrella/blob/develop/packages/associative)
- [@thi.ng/compare](https://github.com/thi-ng/umbrella/blob/develop/packages/compare)
- [@thi.ng/equiv](https://github.com/thi-ng/umbrella/blob/develop/packages/equiv)
- [@thi.ng/transducers](https://github.com/thi-ng/umbrella/blob/develop/packages/transducers)

## W

### WASM

Abbreviation for [WebAssembly](#webassembly)

### WebAssembly

TODO

- [webassembly.org](https://webassembly.org/)
- [@thi.ng/leb128](https://github.com/thi-ng/umbrella/blob/develop/packages/leb128)
- [@thi.ng/simd](https://github.com/thi-ng/umbrella/blob/develop/packages/simd)
- [@thi.ng/wasm-api](https://github.com/thi-ng/umbrella/blob/develop/packages/wasm-api)
- [@thi.ng/wasm-api-bindgen](https://github.com/thi-ng/umbrella/blob/develop/packages/wasm-api-bindgen)
- [@thi.ng/wasm-api-dom](https://github.com/thi-ng/umbrella/blob/develop/packages/wasm-api-dom)
- [@thi.ng/wasm-api-schedule](https://github.com/thi-ng/umbrella/blob/develop/packages/wasm-api-schedule)

### WebGPU

### WebGL

Web API for hardware (GPU) accelerated graphics & basic [GPGPU](#gpgpu)
processing workflows.

- [@thi.ng/shader-ast](https://github.com/thi-ng/umbrella/blob/develop/packages/shader-ast)
- [@thi.ng/shader-ast-stdlib](https://github.com/thi-ng/umbrella/blob/develop/packages/shader-ast-stdlib)
- [@thi.ng/webgl](https://github.com/thi-ng/umbrella/blob/develop/packages/webgl)
- [@thi.ng/webgl-msdf](https://github.com/thi-ng/umbrella/blob/develop/packages/webgl-msdf)
- [@thi.ng/webgl-shadertoy](https://github.com/thi-ng/umbrella/blob/develop/packages/webgl-shadertoy)
- [@thi.ng/vectors](https://github.com/thi-ng/umbrella/blob/develop/packages/vectors)

### Window function

TODO

Also see [Convolution](#convolution).

- [Wikipedia](https://en.wikipedia.org/wiki/Window_function)
- [@thi.ng/dsp](https://github.com/thi-ng/umbrella/blob/develop/packages/dsp)
- [@thi.ng/fuzzy](https://github.com/thi-ng/umbrella/blob/develop/packages/fuzzy)
- [@thi.ng/fuzzy-viz](https://github.com/thi-ng/umbrella/blob/develop/packages/fuzzy-viz)
- [@thi.ng/transducers](https://github.com/thi-ng/umbrella/blob/develop/packages/transducers)
- [@thi.ng/transducers-stats](https://github.com/thi-ng/umbrella/blob/develop/packages/transducers-stats)

## Z

### Zig

A modern systems programming language supporting direct compilation to
[WebAssembly](#webassembly).

- [ziglang.org](https://ziglang.org)
- [@thi.ng/leb128](https://github.com/thi-ng/umbrella/blob/develop/packages/leb128)
- [@thi.ng/wasm-api](https://github.com/thi-ng/umbrella/blob/develop/packages/wasm-api)
- [@thi.ng/wasm-api-bindgen](https://github.com/thi-ng/umbrella/blob/develop/packages/wasm-api-bindgen)
- [@thi.ng/wasm-api-dom](https://github.com/thi-ng/umbrella/blob/develop/packages/wasm-api-dom)
- [@thi.ng/wasm-api-schedule](https://github.com/thi-ng/umbrella/blob/develop/packages/wasm-api-schedule)