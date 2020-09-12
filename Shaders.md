Custom GLSL Shaders can be add to any object, including [Composites](@174899001jb61b).

![add-shader-component.png](images/add-shader-component.png)

When import both `<name>.frag` and `<name>.vert` you'll be able to set a shader with `Shader Component` properties.

![select-shader.png](images/select-shader.png)

Custom uniform parameters can be passed through [Custom Variables](https://github.com/rednblackgames/HyperLap2D/wiki/Basic-Tools#custom-variables-and-tags). Use `_shader_<uniformProp>` as key to pass the value to Shader Program.