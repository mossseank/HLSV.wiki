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

```
attr(0) vec3 inPosition;
attr(1) vec2 inTexCoord;
attr(2) vec4 inColor;
```

These lines define the vertex attributes that will be fed by data from a vertex buffer. Every attribute begins with the `attr` keyword, followed by the binding index for that attribute. This is directly equivalent to the `layout` statement in GLSL - the above `attr(0) vec3 inPosition;` would be translated to `layout(location = 0) in vec3 inPosition;`.

Attributes follow the same rules as they do in GLSL: they cannot overlap in binding index, but they do not necessarily have to be contiguous. Most types take up only one binding slot (16 bytes wide), but there are some that don't. See the [[Types]] page for more info.

```
frag(0) vec4 outColor;
```

This line defines the fragment output, and each fragment output will start with the `frag` keyword, with the attachment index. The index will be a one-to-one mapping to the matching framebuffer attachment bound when the shader program is run. The fragment type must match the texel type for the attachment, otherwise undefined operations will occur. Like the attributes, the index will map to a `layout` statement - the above line will translate to `layout(location = 0) out vec4 outColor;`.

Fragments must be contiguous, and two fragments cannot be bound to the same index. HLSV does not currently support more than 4 fragments at a time for fragment shaders.

```
local vec2 vfTexCoord;
local vec4 vfColor;
```

These lines define locals, which are values that are passed between shader stages, and are internal to the graphics processing (cannot be read or written to by the host application). Each local starts with the keyword `local`, and unlike GLSL, where the binding locations are manual and have to match perfectly across all files, the binding locations are managed by the compiler.

Locals are write-only in the vertex stage, and are read-only in all other stages. When passing to the fragment stage, the locals are interpolated (just like inter-stage variables in GLSL), unless the `flat` keyword is present before `local`. No interpolation will be done on `flat` locals. Integer types are automatically made `flat` by the compiler.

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

```
push block {
    int uTexNum;
};
```

These lines show how to specify push constants for your shader, a concept new to Vulkan. Push constants are very small (128 bytes max on most hardware) chunks of data that act identical to uniforms on the shader side, but can be updated very rapidly and efficiently from the client application side. They make drawing multiple objects with very small differences between them trivial, compared to updating full uniforms for each new object. They are defined similarly to uniform blocks, but using the `push` keyword instead of `unif(...)`. Their memory layout is `scalar`, just like uniform blocks.

```
const(0) float AMBIENT = 0.25;
```

This line shows how to specify a specialization constant, another new concept unique to Vulkan. Specialization constants are values that can be given to change how a Vulkan program is compiled at runtime, and can be used to specialize (hmmm) the execution of a shader. This page will not describe their use (you can find this info elsewhere), just that they are an incredible addition to the shader arsenal. Specialization constants cannot be arrays, and must be scalar types. The integer gives the specialization constant index, and can be any integer between 0 and 255. Specialization constants can be given a default value that will be used if the pipeline does not modify them.

Non-specialization (normal) constants can be used as well, simply by dropping the index (i.e. `const` instead of `const(n)`). These will act like normal shader constants, that cant be modified from the client application. Normal constants can by any value type, unlike specialization constants.