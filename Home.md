**Welcome to the HLSV wiki!**

This wiki serves as the central documentation repository for the [HLSV project](https://github.com/mossseank/HLSV). It contains information on not only how to write and use HLSV programs, but also how to understand the code base so you can develop your own features and extensions to the language and tools.

## Overview

HLSV (High-Level SPIR-V) is a C-like GPU shader language very similar to [GLSL](https://en.wikipedia.org/wiki/OpenGL_Shading_Language) and [HLSL](https://en.wikipedia.org/wiki/High-Level_Shading_Language), mainly derived from GLSL for [Vulkan](https://en.wikipedia.org/wiki/Vulkan_(API)). It is designed to be easy to pick up if you know either GLSL or HLSL, and even more so if you are familiar with the GLSL extensions for Vulkan. The language is cross-compiled into Vulkan-style GLSL, which is then compiled into SPIR-V bytecode programs using the existing tools in the Vulkan SDK.