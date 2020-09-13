Custom GLSL Shaders can be add to any object, including [Composites](https://github.com/rednblackgames/HyperLap2D/wiki/Composite-Items).

![add-shader-component.png](images/add-shader-component.png)

When import both `<name>.frag` and `<name>.vert` you'll be able to set a shader with `Shader Component` properties.

![select-shader.png](images/select-shader.png)

**Uniform variables**

Custom uniform variables can be passed through [Custom Variables](https://github.com/rednblackgames/HyperLap2D/wiki/Basic-Tools#custom-variables-and-tags). Use `_shader_<uniformProp>` as key to pass the value to Shader Program.

### Fragment Shader Editor

You can edit Fragment Shaders directly into HyperLap2D and watch changes in real time. Click the `Edit` button in `Shader Component` properties to open Code Editor. 

![glsl-editor.png](images/glsl-editor.png)