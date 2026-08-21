# OpenGL Advanced Project — Progress Checklist

**Project concept:** Small industrial warehouse / loading-bay scene built specifically to learn advanced OpenGL through purposeful features.

**Primary rule:** Do not add an abstraction or rendering feature until the scene has a concrete problem that the feature solves.

**Recommended stack**
- C++17 or newer
- OpenGL 3.3 Core initially
- GLFW
- GLAD
- GLM
- stb_image
- Assimp
- Visual Studio
- Git / GitHub
- RenderDoc
- Optional later: ImGui only for a tiny debug panel, not as an editor

---

## Progress Legend

- [ ] Not started
- [x] Complete
- **Gate:** Do not move on until the listed result works reliably.
- **Optional:** Useful extension, but not required for the project to be considered finished.

---

# Phase 0 — Project Definition & Scope

## Goal
Create a clean new project and lock the scope before writing advanced rendering code.

### Checklist
- [x] Create a new Git repository.
- [x] Create the Visual Studio project.
- [ ] Configure GLFW, GLAD, GLM, stb_image, and Assimp.
- [ ] Add a `.gitignore` that excludes `.vs/`, `x64/`, `Debug/`, `Release/`, binaries, PDBs, and other build output.
- [ ] Create `res/shaders`, `res/textures`, and `res/models`.
- [ ] Decide on one small warehouse/loading-bay layout.
- [ ] Limit the initial scene to roughly:
  - [ ] One floor
  - [ ] Three walls / structural boundaries
  - [ ] One open loading door
  - [ ] 10–20 crates or pallets
  - [ ] One imported hero model
  - [ ] One glass panel / office partition
  - [ ] A few light fixtures
  - [ ] One red emergency light
- [ ] Write the project finish conditions in the README.
- [ ] Commit the empty/scaffolded project.

### Implementation pointers
Keep the project intentionally small. The environment exists to force rendering problems, not to become a game.

Avoid adding:
- ECS
- physics
- scripting
- editor
- networking
- gameplay systems
- procedural generation
- animation systems

### Technologies / APIs
- Visual Studio
- Git / GitHub
- C++17+
- GLFW
- GLAD
- GLM
- stb_image
- Assimp

### Gate
You can build, run, open a window, and commit/push the project without any rendering features yet.

---

# Phase 1 — Rebuild the Fundamentals From Scratch

## Goal
Recreate the core knowledge from the previous project without copying the whole project architecture.

### Checklist
- [x] Initialize GLFW.
- [x] Create an OpenGL 3.3 Core context.
- [x] Load OpenGL functions through GLAD.
- [x] Add framebuffer-resize handling.
- [ ] Create one VBO.
- [ ] Create one VAO.
- [ ] Create one EBO.
- [ ] Render a textured cube.
- [ ] Load and compile vertex + fragment shaders from files.
- [ ] Add model, view, and projection matrices.
- [ ] Add depth testing.
- [ ] Add an FPS-style camera.
- [ ] Add delta-time-based WASD movement.
- [ ] Add mouse yaw / pitch.
- [ ] Add texture loading.
- [ ] Render one imported Assimp model.
- [ ] Add basic directional or point lighting.
- [ ] Add normals and correct normal transformation.

### Implementation pointers
Be able to explain the complete path:

`CPU vertex data → VBO → VAO attribute description → vertex shader → clip space → rasterization → fragment shader → depth test → framebuffer`

Do not move on if VAO/VBO/EBO state or model/view/projection still feels mysterious.

### Technologies / APIs
- `glGenBuffers`
- `glBindBuffer`
- `glBufferData`
- `glGenVertexArrays`
- `glVertexAttribPointer`
- `glEnableVertexAttribArray`
- `glDrawArrays`
- `glDrawElements`
- GLSL
- GLM transforms
- `glm::lookAt`
- `glm::perspective`
- Assimp

### Gate
You can build a simple lit scene with a movable camera and imported model without referring heavily to your old project.

---

# Phase 2 — Correct C++ Ownership / RAII

## Goal
Make OpenGL resource lifetime explicit and safe.

### Checklist
- [ ] Make GPU resource-owning classes destroy their OpenGL handles.
- [ ] Make `VertexBuffer` non-copyable.
- [ ] Make `VertexArray` non-copyable.
- [ ] Make `Texture` non-copyable.
- [ ] Make `Shader` non-copyable if it owns the program ID.
- [ ] Implement move construction where useful.
- [ ] Implement move assignment where useful.
- [ ] Ensure moved-from objects no longer delete the transferred OpenGL handle.
- [ ] Remove unnecessary raw owning pointers.
- [ ] Prefer values or `std::unique_ptr` where ownership is dynamic.
- [ ] Verify resources are destroyed before the OpenGL context is destroyed.

### Implementation pointers
For a GPU resource class, ownership should mean:

`constructor creates resource → object owns ID → destructor deletes ID`

If two C++ objects can accidentally own the same OpenGL handle, ownership is not yet correct.

Typical pattern:

```cpp
class VertexBuffer {
public:
    VertexBuffer(...);
    ~VertexBuffer();

    VertexBuffer(const VertexBuffer&) = delete;
    VertexBuffer& operator=(const VertexBuffer&) = delete;

    VertexBuffer(VertexBuffer&& other) noexcept;
    VertexBuffer& operator=(VertexBuffer&& other) noexcept;
};
```

### Technologies / Concepts
- RAII
- Rule of Five
- move semantics
- `std::unique_ptr`
- destructors
- ownership
- non-copyable resource wrappers

### Gate
Destroying or moving resource objects does not leak or double-delete OpenGL handles.

---

# Phase 3 — Scene Blockout

## Goal
Create the complete spatial layout before advanced effects.

### Checklist
- [ ] Build floor geometry.
- [ ] Build walls.
- [ ] Create open loading-door area.
- [ ] Place the hero object.
- [ ] Place crates/pallets.
- [ ] Place a transparent glass partition.
- [ ] Place light fixture objects.
- [ ] Create basic materials.
- [ ] Create a reusable `Transform` containing position, rotation, scale.
- [ ] Use a simple renderable object representation.
- [ ] Verify camera navigation throughout the whole environment.
- [ ] Fix clipping or scale inconsistencies.

### Implementation pointers
Use primitive meshes aggressively. A visually coherent scene made from cubes and planes is enough.

A minimal renderable can be conceptually:

`Mesh + Material + Transform`

Do not build a large scene graph unless you actually need parent/child relationships.

### Technologies / Concepts
- GLM
- Assimp
- transforms
- model matrices
- simple object/material representation

### Gate
The entire level is navigable and recognizable with basic textures and lighting.

---

# Phase 4 — Lighting Baseline & Material Cleanup

## Goal
Create a stable lighting system before adding advanced effects.

### Checklist
- [ ] Implement directional light.
- [ ] Implement point light.
- [ ] Implement spotlight.
- [ ] Implement ambient + diffuse + specular terms.
- [ ] Add light attenuation.
- [ ] Add spotlight inner/outer cutoff.
- [ ] Add diffuse material textures.
- [ ] Add specular maps.
- [ ] Transform normals correctly.
- [ ] Normalize normals in the fragment shader.
- [ ] Use one clear coordinate space consistently for lighting.
- [ ] Add a red point/emergency light near the floor.
- [ ] Keep ambient lighting low enough that direct lighting remains visible.

### Implementation pointers
Use one coordinate space for:
- fragment position
- normal
- camera position
- light position/direction

World space is a straightforward choice.

For the red emergency light, use a point light rather than a directional light if you want visible falloff and localized illumination from below.

### Technologies / APIs
- GLSL structs
- `dot`
- `reflect`
- normalization
- attenuation equations
- normal matrix
- sampler2D material maps

### Gate
Different lights can be enabled individually and produce predictable results.

---

# Phase 5 — Blending & Transparency

## Goal
Use transparency for the glass office / safety partition.

### Checklist
- [ ] Add a texture/material containing alpha.
- [ ] Enable blending.
- [ ] Configure standard alpha blending.
- [ ] Render opaque objects before transparent objects.
- [ ] Sort transparent objects back-to-front when necessary.
- [ ] Test viewing glass from multiple directions.
- [ ] Verify depth testing still behaves correctly.
- [ ] Experiment with disabling depth writes only for the transparent pass if needed.

### Implementation pointers
Start with:

```cpp
glEnable(GL_BLEND);
glBlendFunc(GL_SRC_ALPHA, GL_ONE_MINUS_SRC_ALPHA);
```

The difficult part is usually not enabling blending—it is the interaction between transparency, draw order, depth testing, and depth writes.

### Technologies / APIs
- `GL_BLEND`
- `glBlendFunc`
- alpha textures
- render ordering
- `glDepthMask`

### Gate
Glass looks correct from multiple camera angles without obviously incorrect overlap.

---

# Phase 6 — Stencil Buffer / Selection Outline

## Goal
Use stencil testing for a purposeful effect: highlighting the hero object.

### Checklist
- [ ] Enable stencil testing.
- [ ] Clear the stencil buffer every frame.
- [ ] Render the selected object while writing a stencil value.
- [ ] Disable stencil writes.
- [ ] Render a slightly enlarged copy of the object.
- [ ] Draw the enlarged version only where the stencil value is not the selected object's value.
- [ ] Use a simple solid outline shader.
- [ ] Toggle selection/outline on and off.

### Implementation pointers
Think of the stencil buffer as a per-pixel integer mask.

Pass 1:
`render selected object → write stencil = 1`

Pass 2:
`render slightly larger object → only where stencil != 1`

### Technologies / APIs
- `GL_STENCIL_TEST`
- `glStencilFunc`
- `glStencilOp`
- `glStencilMask`
- depth/stencil buffers

### Gate
The selected object has a clean visible outline with no outline drawn through its interior.

---

# Phase 7 — Framebuffer Pipeline

## Goal
Stop rendering the scene directly to the screen.

### Checklist
- [ ] Create a framebuffer object.
- [ ] Create a color texture attachment.
- [ ] Create a depth/stencil attachment.
- [ ] Check framebuffer completeness.
- [ ] Render the whole scene into your FBO.
- [ ] Create a fullscreen quad.
- [ ] Render the FBO color texture onto the fullscreen quad.
- [ ] Create a dedicated screen/post-process shader.
- [ ] Correctly handle framebuffer resizing.

### Implementation pointers
New pipeline:

`Scene → custom framebuffer → color texture → fullscreen quad → default framebuffer → monitor`

Once this works, many later effects become variations of the same idea.

### Technologies / APIs
- `glGenFramebuffers`
- `glBindFramebuffer`
- `glFramebufferTexture2D`
- `glRenderbufferStorage`
- `glFramebufferRenderbuffer`
- `glCheckFramebufferStatus`
- fullscreen quad
- render-to-texture

### Gate
The scene looks the same as before, but is now rendered through your own framebuffer first.

---

# Phase 8 — Post-Processing

## Goal
Use the framebuffer result as an image processed by GLSL.

### Checklist
- [ ] Add normal/pass-through mode.
- [ ] Add grayscale mode.
- [ ] Add one convolution effect such as sharpen or blur.
- [ ] Add an alarm mode.
- [ ] Add a vignette.
- [ ] Add a subtle red pulse or screen tint for alarm mode.
- [ ] Add keyboard toggles for effects.
- [ ] Ensure effects operate only in the screen shader.

### Implementation pointers
The fullscreen quad's fragment shader receives the entire rendered scene as a texture.

Useful experiments:
- grayscale
- inversion
- sharpening
- blur
- vignette
- color grading

Avoid making effects complicated before understanding texture-space sampling.

### Technologies / APIs
- GLSL texture sampling
- UV coordinates
- convolution kernels
- fragment shaders
- FBO color attachments

### Gate
You can switch between at least two clearly different screen-space effects at runtime.

---

# Phase 9 — MSAA

## Goal
Understand multisampled rendering and framebuffer resolve.

### Checklist
- [ ] Create a multisampled framebuffer.
- [ ] Use multisampled color storage.
- [ ] Use multisampled depth/stencil storage.
- [ ] Render scene into multisampled FBO.
- [ ] Resolve/blit into a normal framebuffer.
- [ ] Feed resolved image into post-processing.
- [ ] Compare MSAA on/off visually.

### Implementation pointers
Conceptual pipeline:

`Scene → multisampled FBO → resolve → normal texture → post-processing → screen`

Do not try to sample a normal `sampler2D` directly from a multisampled attachment unless you intentionally use multisample texture types.

### Technologies / APIs
- `GL_MULTISAMPLE`
- `glTexImage2DMultisample`
- `glRenderbufferStorageMultisample`
- `glBlitFramebuffer`
- framebuffer resolve

### Gate
Edges visibly improve, and post-processing still works.

---

# Phase 10 — Shadow Mapping

## Goal
Implement real directional shadows.

### Checklist
- [ ] Create a depth-only framebuffer.
- [ ] Create a depth texture.
- [ ] Render the scene from the light's point of view.
- [ ] Create a light-space view matrix.
- [ ] Create a light-space projection matrix.
- [ ] Store fragment depth in the shadow map.
- [ ] Pass light-space fragment position into the main lighting shader.
- [ ] Compare current fragment depth with stored shadow depth.
- [ ] Add shadow bias.
- [ ] Tune bias to reduce shadow acne.
- [ ] Avoid excessive peter-panning.
- [ ] Add PCF filtering.
- [ ] Debug the shadow depth texture by displaying it onscreen.

### Implementation pointers
Shadow mapping is fundamentally two render passes:

1. Render depth from the light.
2. Render normally and ask whether each fragment is behind the stored light depth.

Debug the depth map visually before debugging the final shadow calculation.

### Technologies / APIs
- depth-only framebuffer
- orthographic projection
- `sampler2D`
- light-space transforms
- PCF
- shadow bias

### Gate
At least one directional light produces stable, recognizable shadows.

### Optional
- [ ] Spotlight shadow map.
- [ ] Point-light omnidirectional shadow using a depth cubemap.

---

# Phase 11 — Cubemaps

## Goal
Add a night exterior and environment reflections.

### Checklist
- [ ] Load six cubemap faces.
- [ ] Create cubemap texture.
- [ ] Create a skybox cube.
- [ ] Render skybox correctly.
- [ ] Remove camera translation from skybox view matrix.
- [ ] Handle depth function correctly for the skybox.
- [ ] Add one reflective object/material.
- [ ] Compute reflection vector from view direction and surface normal.
- [ ] Sample the cubemap using the reflection vector.

### Implementation pointers
A cubemap maps a 3D direction to one of six texture faces.

For reflections:

`view direction + normal → reflect() → cubemap sample`

### Technologies / APIs
- `GL_TEXTURE_CUBE_MAP`
- six texture faces
- GLSL `samplerCube`
- `reflect`
- skybox rendering

### Gate
The warehouse opening shows a skybox, and at least one object reflects it.

---

# Phase 12 — Normal Mapping

## Goal
Make flat geometry appear to contain fine surface detail.

### Checklist
- [ ] Add a normal-map texture to a wall/floor material.
- [ ] Understand tangent space conceptually.
- [ ] Add tangent data to vertices.
- [ ] Add bitangent data or derive it as appropriate.
- [ ] Construct TBN matrix.
- [ ] Transform light/view vectors into tangent space or transform sampled normal into world space.
- [ ] Decode normal map values from `[0,1]` to `[-1,1]`.
- [ ] Compare normal mapping on/off.

### Implementation pointers
A normal map does not change geometry. It changes the normal used by the lighting equation per fragment.

Start on one flat wall or floor so the result is easy to inspect.

### Technologies / Concepts
- tangent space
- tangent / bitangent / normal
- TBN matrix
- normal maps
- GLSL matrix/vector transformations

### Gate
A flat plane gains clearly visible lighting detail without changing its silhouette.

---

# Phase 13 — Instanced Rendering

## Goal
Efficiently draw repeated warehouse props such as crates.

### Checklist
- [ ] Create 100+ repeated crates or small props.
- [ ] Measure/render them using normal draw calls first.
- [ ] Store per-instance transforms.
- [ ] Upload instance transforms to a buffer.
- [ ] Configure matrix attributes with a divisor.
- [ ] Draw instances using one instanced draw call.
- [ ] Compare draw-call count before/after.
- [ ] Confirm each instance has a different transform.

### Implementation pointers
The motivation should be visible:

Before:
`same mesh + many draw calls`

After:
`same mesh + per-instance data + one instanced draw`

### Technologies / APIs
- `glVertexAttribDivisor`
- `glDrawArraysInstanced`
- `glDrawElementsInstanced`
- per-instance vertex attributes

### Gate
A large group of crates is rendered through instancing rather than one draw call per crate.

---

# Phase 14 — Uniform Buffer Objects (UBOs)

## Goal
Share common shader data instead of uploading the same uniforms repeatedly.

### Checklist
- [ ] Identify data duplicated across shaders.
- [ ] Create a UBO for camera matrices.
- [ ] Define a GLSL uniform block.
- [ ] Use `std140`.
- [ ] Bind the UBO to a binding point.
- [ ] Connect shader uniform blocks to the binding point.
- [ ] Upload view/projection data once.
- [ ] Verify several shaders consume the same data.
- [ ] Remove duplicate per-shader camera uniform updates.

### Implementation pointers
A good first UBO:

```glsl
layout(std140) uniform CameraData {
    mat4 view;
    mat4 projection;
};
```

Learn UBOs only after you are annoyed by updating the same values across multiple programs.

### Technologies / APIs
- `GL_UNIFORM_BUFFER`
- `glBindBufferRange`
- `glUniformBlockBinding`
- GLSL uniform blocks
- `std140`

### Gate
At least two unrelated shader programs share the same camera-data UBO.

---

# Phase 15 — Gamma Correction

## Goal
Make texture and lighting calculations behave correctly in color space.

### Checklist
- [ ] Understand linear vs sRGB values.
- [ ] Load color textures using an sRGB internal format where appropriate.
- [ ] Keep non-color data textures linear.
- [ ] Perform lighting in linear space.
- [ ] Apply gamma correction at output if not using framebuffer sRGB conversion.
- [ ] Compare gamma correction on/off.

### Implementation pointers
Diffuse/albedo textures generally represent colors and may require sRGB handling.

Normal maps, specular maps, depth maps, and other data textures should not be gamma corrected like color textures.

### Technologies / APIs
- `GL_SRGB`
- `GL_SRGB_ALPHA`
- `GL_FRAMEBUFFER_SRGB`
- gamma transfer
- linear color space

### Gate
Lighting no longer looks artificially dark/harsh due to incorrect color-space handling.

---

# Phase 16 — HDR & Tone Mapping

## Goal
Allow lighting values brighter than the display range.

### Checklist
- [ ] Create a floating-point framebuffer color attachment.
- [ ] Render lighting without clamping everything into `[0,1]`.
- [ ] Add exposure control.
- [ ] Implement basic Reinhard tone mapping.
- [ ] Optionally implement another tone-mapping operator.
- [ ] Compare different exposures.
- [ ] Verify bright lights retain useful intensity differences.

### Implementation pointers
HDR keeps values such as:

`(4.0, 0.3, 0.1)`

instead of losing everything above `1.0`.

Tone mapping converts the HDR result back into the displayable range.

### Technologies / APIs
- `GL_RGBA16F`
- floating-point framebuffers
- tone mapping
- exposure
- HDR rendering

### Gate
Bright lights no longer simply clip to white, and exposure visibly controls the final scene.

---

# Phase 17 — Bloom

## Goal
Make very bright lights visibly glow.

### Checklist
- [ ] Extract bright fragments.
- [ ] Render bright output into a separate texture/attachment.
- [ ] Blur the bright texture.
- [ ] Use horizontal and vertical blur passes.
- [ ] Combine blurred brightness with the original HDR scene.
- [ ] Tune bloom intensity.
- [ ] Use bloom on the red emergency light and selected bright fixtures.

### Implementation pointers
Bloom pipeline:

`HDR scene → bright-pass extraction → blur → add blurred image back → tone map`

Avoid using bloom to make every surface glow.

### Technologies / APIs
- Multiple Render Targets (MRT)
- multiple color attachments
- Gaussian blur
- ping-pong framebuffers
- HDR framebuffer

### Gate
Only genuinely bright sources produce a controlled glow.

---

# Phase 18 — OpenGL Debug Output

## Goal
Stop relying only on visual symptoms when OpenGL state is wrong.

### Checklist
- [ ] Create an OpenGL debug context if supported.
- [ ] Enable debug output.
- [ ] Register a debug callback.
- [ ] Print source/type/severity/message.
- [ ] Filter insignificant notifications if necessary.
- [ ] Intentionally trigger an error and confirm the callback catches it.
- [ ] Add uniform-location warnings in debug builds.

### Implementation pointers
Use OpenGL's own debugging facilities before randomly changing code.

A missing uniform, invalid enum, bad framebuffer, or incorrect state should produce actionable information where possible.

### Technologies / APIs
- `GL_DEBUG_OUTPUT`
- `glDebugMessageCallback`
- OpenGL debug context
- debug-build assertions/logging

### Gate
You can deliberately create an OpenGL error and immediately see a useful diagnostic message.

---

# Phase 19 — RenderDoc

## Goal
Learn to inspect the GPU frame rather than guessing.

### Checklist
- [ ] Install RenderDoc.
- [ ] Launch/capture the application through RenderDoc.
- [ ] Capture a frame.
- [ ] Inspect the event/draw-call list.
- [ ] Inspect a VAO / vertex input.
- [ ] Inspect shader inputs.
- [ ] Inspect shader outputs.
- [ ] Inspect the scene framebuffer.
- [ ] Inspect the shadow-map texture.
- [ ] Inspect depth/stencil buffers.
- [ ] Inspect post-processing textures.
- [ ] Use RenderDoc to diagnose at least one real rendering issue.

### Implementation pointers
When an effect fails, ask:

- Did the draw call happen?
- Was the expected framebuffer bound?
- Does the input texture contain what I think it contains?
- Are shader uniforms correct?
- Is the depth/stencil state correct?
- What did the fragment shader output?

### Technologies
- RenderDoc
- GPU frame capture
- pipeline-state inspection
- resource inspection

### Gate
You can capture a frame and trace a chosen object from draw call through shaders to framebuffer output.

---

# Phase 20 — Performance Analysis

## Goal
Measure before optimizing.

### Checklist
- [ ] Track approximate draw-call count.
- [ ] Add CPU frame timing.
- [ ] Add GPU timer queries.
- [ ] Measure shadow pass cost.
- [ ] Measure post-processing cost.
- [ ] Compare instancing vs non-instancing.
- [ ] Test with MSAA on/off.
- [ ] Test with bloom on/off.
- [ ] Identify whether at least one workload is CPU-bound or GPU-bound.
- [ ] Document the results rather than optimizing blindly.

### Implementation pointers
CPU timing and GPU timing are not the same.

Avoid calling `glFinish()` as your normal performance measurement because it forces synchronization and changes behavior.

### Technologies / APIs
- `GL_TIME_ELAPSED`
- timer queries
- `std::chrono`
- RenderDoc
- optional GPU vendor profiler later

### Gate
You have a small table showing the measured cost of several rendering features.

---

# Phase 21 — Final Cleanup & Completion

## Goal
Finish the project instead of endlessly expanding it.

### Checklist
- [ ] Remove unused experimental code.
- [ ] Remove stale uniforms.
- [ ] Remove dead shaders.
- [ ] Remove unused textures/models.
- [ ] Verify resource cleanup.
- [ ] Verify all paths work from the intended working directory.
- [ ] Confirm clean rebuild from source.
- [ ] Confirm `.gitignore` excludes build output.
- [ ] Add screenshots.
- [ ] Add controls to README.
- [ ] Document the rendering pipeline.
- [ ] Document implemented features.
- [ ] Document known limitations.
- [ ] Add asset attribution.
- [ ] Make final Git commit/tag.
- [ ] Mark project complete.

### Final required feature set
- [ ] Small complete warehouse/loading-bay scene
- [ ] Free-look camera
- [ ] Imported model
- [ ] Directional / point / spotlight lighting
- [ ] Transparent material
- [ ] Stencil outline
- [ ] Offscreen framebuffer
- [ ] Post-processing
- [ ] MSAA
- [ ] Directional shadow mapping
- [ ] Skybox / cubemap
- [ ] Reflective material
- [ ] Normal mapping
- [ ] Instanced repeated objects
- [ ] UBO for shared camera data
- [ ] Gamma-correct rendering
- [ ] HDR + tone mapping
- [ ] Bloom
- [ ] OpenGL debug callback
- [ ] RenderDoc inspection
- [ ] Basic performance measurements
- [ ] RAII-based GPU-resource ownership

---

# Optional Extensions — Only After the Main Project Is Finished

These should **not** block project completion.

## Deferred Rendering
- [ ] Build a G-buffer.
- [ ] Store position or reconstructed depth.
- [ ] Store normals.
- [ ] Store albedo/specular or material data.
- [ ] Perform lighting in a separate fullscreen pass.
- [ ] Compare with forward rendering.

**Technologies:** MRT, multiple framebuffer attachments, G-buffer, screen-space lighting.

## SSAO
- [ ] Generate sample kernel.
- [ ] Generate noise texture.
- [ ] Sample neighboring depth/position information.
- [ ] Generate ambient-occlusion texture.
- [ ] Blur SSAO.
- [ ] Combine with lighting.

**Technologies:** FBOs, depth/position buffers, random kernels, screen-space sampling.

## PBR
- [ ] Learn albedo/metallic/roughness/AO material workflow.
- [ ] Implement Cook-Torrance BRDF.
- [ ] Add metallic and roughness textures.
- [ ] Compare against Blinn/Phong.

**Technologies:** GLSL BRDFs, Fresnel, GGX, geometry term.

## Image-Based Lighting
- [ ] Convert environment to cubemap.
- [ ] Irradiance convolution.
- [ ] Prefiltered environment map.
- [ ] BRDF lookup texture.

**Technologies:** cubemaps, HDR environment maps, PBR/IBL.

## Geometry Shader Experiment
- [ ] Visualize vertex normals using lines.

**Purpose:** Debugging/learning, not a core rendering feature.

## Compute Shader Experiment
- [ ] Run one standalone GPU compute task such as particle update or image filtering.

**Purpose:** Introduction to general-purpose GPU work after the core renderer is complete.

---

# Recommended Learning Order

Follow this order unless a real implementation problem gives you a strong reason to change it:

1. Fundamentals rebuild
2. RAII / ownership
3. Scene blockout
4. Baseline lighting
5. Blending
6. Stencil
7. Framebuffers
8. Post-processing
9. MSAA
10. Shadow mapping
11. Cubemaps
12. Normal mapping
13. Instancing
14. UBOs
15. Gamma correction
16. HDR / tone mapping
17. Bloom
18. OpenGL debug output
19. RenderDoc
20. Performance analysis
21. Cleanup and completion

---

# Rule for Every New Feature

Before implementing a feature, write down four answers:

- [ ] **What visible/problematic limitation in my current scene am I solving?**
- [ ] **What new GPU/OpenGL concept does this introduce?**
- [ ] **What is the smallest implementation that proves I understand it?**
- [ ] **What does "finished" mean for this feature?**

If you cannot answer the first question, do not add the feature yet.
