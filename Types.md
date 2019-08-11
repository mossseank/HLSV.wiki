This page describes the types available in the type system of HLSV. Those coming from GLSL or HLSL will be familiar with many of these types and related concepts, but HLSV does make a few significant changes to the types that newcomers will have to learn. This document only covers general type information, you should already be familiar with integers, floating points, booleans, and how they are mathematically related to each other.

HLSV types are split into two categories: value types and handle types. Value types contain numeric and boolean values, and their vector types. Handle types are opaque types that represent references to external resources that exist in the memory of the graphics device, such as textures, images, and subpass input attachments. Value types are passed an manipulated in place using bit-level representations in memory of the values they contain. Handle types can only be manipulated through functions, and themselves can be thought of as pointers, or references, to objects in the graphics memory.

# Value Types

All value types are either scalar (single), or vector (multiple), sets of numeric or boolean values. Numeric values include twos-compliment integers, and IEEE floating point limited-precision real numbers. Boolean values, while outwardly a different type, are implemented in hardware using 32-bit integers, which 0 representing `false`, and non-zero (usually always 1) representing `true`.

As of version 100, HLSV only supports 32-bit integers, and 32- and 64-bit floating point values. The full set of value types is:
* `bool` - Boolean true/false value, implemented as 32-bit integers in hardware and when passing values between the client and graphics hardware.
* `int` - 32-bit twos-compliment signed integer
* `uint` - 32-bit twos-compliment unsigned integer
* `float` - 32-bit single-precision floating point real number
* `double` - 64-bit double-precision floating point real number

## Scalars

Scalars are single value types (the real number system we use every day), such as 4, -89.33, or even positive infinity. To declare a variable as a scalar, just use one of the keywords given in the type list above.

## Vectors

Vectors are collections (with 2, 3, or 4 members) of scalar values that are treated as a single object. They can be used to represent a multitude of concepts, such as position in 2D or 3D space, or 4-component colors. Their components can be accessed using swizzles, in which individual characters represent components of the vectors. In order, these components are `xyzw` (position), `rgba` (color), `stpq` (texture coordinates). These components are appended to the end of a vector type, after a dot, and can be in any order, and even repeated.

To declare a vector type, the format "*x*vec*n*" is used, where *x* is a prefix denoting the component type, and *n* is the number of components in the vector (2, 3, or 4). The prefixes are:
* `int` -> `i`
* `uint` -> `u`
* `float` -> *none*
* `double` -> `d`
* `bool` -> `b`

## Matrices

Matrices are a unique type of collection of scalars, in which scalars are stored as an abstract 2D grid. They are often used to represent transformations in Cartesian space (model/world matrices), such as translations, scales, or rotations. Another common use is to store information on how to transform geometry so that it looks like it is being viewed through different types of cameras (projection matrices), or from different distances and angles (view matrices).

Matrices are defined using a format similar to the vectors, but with `mat` instead of `vec`. Additionally, the only valid prefix is `d` (for `double` components), or no prefix (for `float` components), and the size specifier gives the side length (e.g. `mat3` is a 3x3 matrix of `float`s). Unlike GLSL or HLSL, HLSV only supports square matrices (for now).

## Casting

Casting is the process of converting one value type into another value type. Implicit casting is conversions done automatically by the type system, while explicit casting is done by the user. Generally, implicit casting is done when the conversion does not cause information loss (such as `4` to `4.0`), and explicit casting is required when the conversion causes information loss (such as `4.5` to `4`). Explicit casting is done by writing a function call, where the function name is the type to cast to, and the call has a single argument, which is the value type to cast from.

The casting rules for HLSV types (identical to GLSL casting) is somewhat complex, but follows these general rules:
* Any matrix can implicitly cast to any other matrix
  * Any "added" matrix components when casting between types will be set to zero
* Scalars can only cast to other scalars
* Vectors can only cast to other vectors of the same size
  * When casting vectors, each component will be cast individually to the new type
* Implicit casting chain: `int` -> `uint` -> `float` -> `double`
  * Explicit casting is required when moving against the direction of this chain
* Booleans cannot be cast to or from in any case

## Construction

Constructing types is done by writing a function call, where the function name is the type name to construct. If the constructor has only one argument, then it is treated like an explicit cast, if possible. For vectors, a single scalar value will set all components of the vector to the value. For matrices, a single scalar value will set the diagonal values in the matrix to that value.

If there are multiple arguments to the constructor, then a very simple rule is checked: if the sum of the components of the arguments is equal to the number of components in the type, then the construction is considered valid. If the component count is not equal, then the construction will throw a compiler error. When constructing in this fashion, the components are filled in from the arguments in order (matrices are row-major).