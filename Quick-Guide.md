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