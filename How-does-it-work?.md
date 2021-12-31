These shaders use [HLSL](https://docs.microsoft.com/en-us/windows/win32/direct3dhlsl/dx-graphics-hlsl), although I only converted open-source GLSL Shaders to HLSL from [here](https://glslsandbox.com/). [Here's](https://xoxor4d.github.io/tutorials/) a in-depth tutorial by @xoxor4d.

Basically, you create a regular material from Asset Manager, but give it special properties. It is possible to use any number of shaders in just 1 material.

Hierarchy:

`2d-mats.gdt`
    > `cod4/deffiles/materials/(file).template` > `raw/techset/(file).techset` and `raw/techset/sm2/(file).techset` (both files are usually same)
    > `raw/techniques/(file).tech`
    > `raw/shader_bin/shader_src/ps_3_0_(shadername).hlsl` and `raw/shader_bin/shader_src/vs_3_0_(shadername).hlsl` compiled using `raw/shader_bin/shader_tool.exe`
    > `raw/shader_bin/(ps and vs file pair)`

File names are generally not important, except when compiling .hlsl file pair from `raw/shader_bin/shader_src`. They must contain `ps_3_0_(name).hlsl` and `vs_3_0_(name).hlsl`

`shader_tool.exe` uses `raw/shader_bin/shader_src/fxc.exe` to compile `ps`(pixel shader) and `vs`(vertex shader)