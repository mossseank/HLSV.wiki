This page will provide a quick overview of writing HLSV shaders, and is meant mostly to just cover the minimum of what is needed to write HLSV if you already know GLSL with its Vulkan extensions.

On this page, we will dissect the below HSLV program to explain what it does, and how it is similar to GLSL.

## Example Program

The below HLSV program is a very standard and overall simple shader program for drawing geometry that has a position, color, and texture associated with each vertex. Additionally, it has the ability to select from two different textures to use when texturing the geometry. It also loads a subpass input attachment to affect the color of the geometry (this doesn't really match any real world uses, it's just present to demonstrate). It also utilizes a specialization constant to change ambient lighting.

```
shader 100 graphics;

attr(0) vec3 inPosition;
attr(1) vec2 inTexCoord;
attr(2) vec4 inColor;

frag(0) vec4 outColor;

local vec2 vfTexCoord;
local vec4 vfColor;

unif(0) tex2D uTex1;
unif(1) tex2D uTex2;
unif(2) subpassInput<0> uSubInput;
unif(1, 0) block {
    mat4 uMVP;
};

push block {
    int uTexNum;
};

const(0) float AMBIENT = 0.25;

@vert {
    // Calculate the final vertex position
    vec4 pos = uMVP * vec4(inPosition, 1);
    $Position = pos;
    
    // Pass the vertex data to the fragment shader
    vfTexCoord = inTexCoord;
    vfColor = inColor;
}

@frag {
    // Load the texture and subpass input colors
    vec4 tcolor = {0};
    if (uTexNum == 0)
        tcolor = load(uTex1, vfTexCoord);
    else
        tcolor = load(uTex2, vfTexCoord);
    vec4 spcolor = load(uSubInput);
    
    // Do some random color combinations, write to attachments
    vec4 color = (tcolor * vfColor) + spcolor.wzyx;
    outColor = color + vec4(AMBIENT, AMBIENT, AMBIENT, 1);
}
```

## Breakdown

```
shader 100 graphics;
```

This line must go at the beginning of every HLSV program as the first non-comment, non-whitespace line. This statement tells the compiler which shader version to use, and what type the shader will be. As of right now, the only valid version is `100`, and the only valid shader type is `graphics`. In the future, we hope to support `compute` and `ray` shaders as well.

---

```
attr(0) vec3 inPosition;
attr(1) vec2 inTexCoord;
attr(2) vec4 inColor;
```

These lines define the vertex attributes that will be fed by data from a vertex buffer. Every attribute begins with the `attr` keyword, followed by the binding index for that attribute. This is directly equivalent to the `layout` statement in GLSL - the above `attr(0) vec3 inPosition;` would be translated to `layout(location = 0) in vec3 inPosition;`.

Attributes follow the same rules as they do in GLSL: they cannot overlap in binding index, but they do not necessarily have to be contiguous. Most types take up only one binding slot (16 bytes wide), but there are some that don't. See the [[Types]] page for more info.

---

```
frag(0) vec4 outColor;
```

This line defines the fragment output, and each fragment output will start with the `frag` keyword, with the attachment index. The index will be a one-to-one mapping to the matching framebuffer attachment bound when the shader program is run. The fragment type must match the texel type for the attachment, otherwise undefined operations will occur. Like the attributes, the index will map to a `layout` statement - the above line will translate to `layout(location = 0) out vec4 outColor;`.

Fragments must be contiguous, and two fragments cannot be bound to the same index. HLSV does not currently support more than 4 fragments at a time for fragment shaders.

---

```
local vec2 vfTexCoord;
local vec4 vfColor;
```

These lines define locals, which are values that are passed between shader stages, and are internal to the graphics processing (cannot be read or written to by the host application). Each local starts with the keyword `local`, and unlike GLSL, where the binding locations are manual and have to match perfectly across all files, the binding locations are managed by the compiler.

Locals are write-only in the vertex stage, and are read-only in all other stages. When passing to the fragment stage, the locals are interpolated (just like inter-stage variables in GLSL), unless the `flat` keyword is present before `local`. No interpolation will be done on `flat` locals. Integer types are automatically made `flat` by the compiler.

---

```
unif(0) tex2D uTex1;
unif(1) tex2D uTex2;
unif(2) subpassInput<0> uSubInput;
unif(1, 0) block {
    mat4 uMVP;
};
```

These lines define the uniform values that will be passed to the shader program. Each uniform starts with the `unif` keyword, and followed by either one or two integers. These integers give the uniform set and uniform binding indices - if only one is present, then that is taken as the binding, and the set is assumed to be zero. Identical to Vulkan GLSL, handle/opaque types must have their own uniform bindings, while value types must be in uniform blocks. Uniform blocks are defined by typing `block` after the uniform keyword, then giving a bracket enclosed list of types. Unlike GLSL, blocks cannot have names, and their members are in the global scope.

Shown in these lines are two examples of how the type system is different in HLSV. The first is the `tex2D` type, which actually maps to the `sampler2D` type in GLSL. HLSV does not have a concept of separate textures and samplers, all texture objects in HLSV represent their associated combined texture/sampler object types from Vulkan. Combined texture/sampler objects will never be slower than separate objects, and on most consumer hardware can actually be faster. Separate objects also provide little extra flexibility, so the decision was made to remove them entirely and only support combined objects.

The second type change is the type specifier seen in the subpass input line: `subpassInput<0>`. The angle brackets can be applied to subpass input and storage image types only, and are used to provide extra type information for those types. More details can be found on the [[Types]] page. This specific line tells the compiler that the `uSubInput` uniform is the subpass input attachment in index 0.

In HLSV, uniform blocks are laid out using `scalar` layout rules, from the little known and under-utilized [GL_EXT_scalar_block_layout](https://github.com/KhronosGroup/GLSL/blob/master/extensions/ext/GL_EXT_scalar_block_layout.txt) extension. The details can be found in the extension specification, but basically allow for perfectly tightly packed (zero padding) uniform buffers in nearly all cases (non-32-bit types can still mess this up sometimes, but not always).

---

```
push block {
    int uTexNum;
};
```

These lines show how to specify push constants for your shader, a concept new to Vulkan. Push constants are very small (128 bytes max on most hardware) chunks of data that act identical to uniforms on the shader side, but can be updated very rapidly and efficiently from the client application side. They make drawing multiple objects with very small differences between them trivial, compared to updating full uniforms for each new object. They are defined similarly to uniform blocks, but using the `push` keyword instead of `unif(...)`. Their memory layout is `scalar`, just like uniform blocks.

---

```
const(0) float AMBIENT = 0.25;
```

This line shows how to specify a specialization constant, another new concept unique to Vulkan. Specialization constants are values that can be given to change how a Vulkan program is compiled at runtime, and can be used to specialize (hmmm) the execution of a shader. This page will not describe their use (you can find this info elsewhere), just that they are an incredible addition to the shader arsenal. Specialization constants cannot be arrays, and must be scalar types. The integer gives the specialization constant index, and can be any integer between 0 and 255. Specialization constants can be given a default value that will be used if the pipeline does not modify them.

Non-specialization (normal) constants can be used as well, simply by dropping the index (i.e. `const` instead of `const(n)`). These will act like normal shader constants, that cant be modified from the client application. Normal constants can by any value type, unlike specialization constants.

---

```
@vert {
```

This line shows how the vertex shader function is specified. All shader stages are specified the same way, using the `@` symbol, and then the short name of the stage:
* `vert` - Vertex
* `tesc` - Tessellation Control *(Coming Soon)*
* `tese` - Tessellation Evaluation *(Coming Soon)*
* `geom` - Geometry *(Coming Soon)*
* `frag` - Fragment

The vertex and fragment stages have no extra arguments, but the other stages *(when they are implemented)* have extra arguments that are provided inside parenthesis, that come after the stage name and before the function body. The function body is all statements inside of the brackets that come after the stage name. See [[Stages]] for more information.

---

```
vec4 pos = uMVP * vec4(inPosition, 1);
$Position = pos;
```

These lines show the standard vertex shader function of transforming the vertex position into clip space using a Model-View-Projection matrix uniform. If you are coming from GLSL or HLSL (and you should be to understand this page), you will be immediately familiar with the vector construction and matrix/vector multiplication operations. HLSV matches GLSL and HLSL mathematical operations to about 99%, so no further explanation is needed for those.

The new line to most is the second one, which shows the calculated clip-space position being assigned to a hitherto unseen variable called `$Position`. This variable is a built-in variable, one that is used to communicate information into and out of the shader to the graphics pipeline as a whole. Unlike GLSL, which uses the OpenGL-centric and somewhat confusing `gl_` prefix for builtins, the `$` symbol provides the immediate and clear statement that the variable is a builtin. In this case, the `$Position` builtin directly maps to the `gl_Position` builtin of GLSL - the final output position of the vertex in clip space. A full list of builtin variables can be found on the [[Builtins]] page.

---

```
vfTexCoord = inTexCoord;
vfColor = inColor;
```

These lines assign the vertex attributes to be sent to the fragment stage as interpolated locals. This is a common shader function, where the color and texture coordinates are interpolated between vertices for each fragment to create a smooth final image.

---

```
vec4 tcolor = {0};
if (uTexNum == 0)
    tcolor = load(uTex1, vfTexCoord);
else
    tcolor = load(uTex2, vfTexCoord);
vec4 spcolor = load(uSubInput);
```

These lines introduce more features that are familiar to users of other shading languages, namely function calls and conditional statements. Good ol' `if` and his brother `else` are present and act identically to GLSL, but their strange love child `else if` has been changed to a cleaner `elif` (not shown here).

New here is the first line, with the C++-like initializer list used to construct the vec4 variable `tcolor`. This a new syntactic sugar feature for HLSV, which can be used in limited cases when the type can be clearly and unambiguously inferred from the context (such as during variable assignment). This syntactic sugar can also be used to initialize arrays and their members. When constructing a type, the initializer list is directly translated to the explicit type constructor in the generated GLSL, so if a type has a GLSL constructor, that constructor can be written as an initializer list in HLSV.

Also slightly different is the use of the `load` function for multiple types. From GLSL, which has `texture`, `imageLoad`, and `subpassLoad`, to HLSV, which uses the `load` function for all types where data is being fetched from an opaque handle type. On the flip side, `imageStore` has been reduced to just `store`.

---

```
vec4 color = (tcolor * vfColor) + spcolor.wzyx;
outColor = color + vec4(AMBIENT, AMBIENT, AMBIENT, 1);
```

These lines show the same features as the vertex function lines. The colors loaded in the preceding lines are combined in a nonsensical fashion, while showing off HLSV's support of swizzles, identical to GLSL swizzles. Swizzles allow the user to mix and match vector components, and are covered more on the [[Types]] page.

The second line shows how to write values to the output fragment variable. It also shows a case in which initializer lists cannot be used, as the type being added to `color` cannot be unambiguously inferred. This use of initializer lists will likely be added in the future.