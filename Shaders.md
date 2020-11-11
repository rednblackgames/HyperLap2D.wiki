Custom GLSL Shaders can be add to any object, including [Composites](Composite-Items).

![add-shader-component.png](images/add-shader-component.png)

When import both `<name>.frag` and `<name>.vert` you'll be able to set a shader with `Shader Component` properties.

![select-shader.png](images/select-shader.png)

**Uniform variables**

Custom uniform variables can be passed through [Custom Variables](Basic-Tools#custom-variables-and-tags). Use `_shader_<uniformProp>` as key to pass the value to Shader Program.

**Default Uniform variables**

HyperLap2D pass some default uniforms to any shader:
- `u_time` : **float** time passed since renderer is started
- `u_delta_time` : **float** delta time between frames
- `u_screen_size` : **vec2** size of the entity which shader is applied in World Unit

### Fragment Shader Editor

You can edit Fragment Shaders directly into HyperLap2D and watch changes in real time. Click the `Edit` button in `Shader Component` properties to open Code Editor. 

![glsl-editor.png](images/glsl-editor.png)