# OpenGL Advanced Project — Structure, Third Parties & Dependencies

This structure is designed for the **small industrial warehouse / loading-bay renderer project**. It is deliberately more organized than the previous OpenGL Basics project, but it avoids turning the project into a full engine.

> **Important:** Treat the tree below as the *target structure*. Do not create every class on day one. Add each subsystem when the project reaches the feature that needs it.

---

# 1. Recommended Repository Structure

```text
OpenGL-Warehouse/
│
├── README.md
├── .gitignore
├── OpenGL-Warehouse.sln
├── OpenGL-Warehouse.vcxproj
├── OpenGL-Warehouse.vcxproj.filters
│
├── docs/
│   ├── OpenGL_Advanced_Project_Checklist.md
│   ├── architecture.md                 # optional, once architecture stabilizes
│   └── performance_notes.md            # added when profiling begins
│
├── external/
│   ├── glad/
│   │   ├── include/
│   │   │   ├── glad/
│   │   │   └── KHR/
│   │   └── src/
│   │       └── glad.c
│   │
│   └── stb/
│       └── stb_image.h
│
├── res/
│   ├── shaders/
│   │   ├── scene/
│   │   │   ├── scene.vert
│   │   │   └── scene.frag
│   │   │
│   │   ├── lighting/
│   │   │   ├── lighting.vert
│   │   │   └── lighting.frag
│   │   │
│   │   ├── shadow/
│   │   │   ├── shadow_depth.vert
│   │   │   └── shadow_depth.frag
│   │   │
│   │   ├── post/
│   │   │   ├── screen.vert
│   │   │   ├── postprocess.frag
│   │   │   ├── blur.frag
│   │   │   └── bloom_combine.frag
│   │   │
│   │   ├── skybox/
│   │   │   ├── skybox.vert
│   │   │   └── skybox.frag
│   │   │
│   │   ├── outline/
│   │   │   ├── outline.vert
│   │   │   └── outline.frag
│   │   │
│   │   └── debug/
│   │       └── ...
│   │
│   ├── textures/
│   │   ├── concrete/
│   │   ├── metal/
│   │   ├── crates/
│   │   ├── glass/
│   │   └── props/
│   │
│   ├── cubemaps/
│   │   └── night/
│   │       ├── right.*
│   │       ├── left.*
│   │       ├── top.*
│   │       ├── bottom.*
│   │       ├── front.*
│   │       └── back.*
│   │
│   └── models/
│       ├── hero_object/
│       ├── forklift/
│       └── props/
│
└── src/
    ├── main.cpp
    │
    ├── Application/
    │   ├── Application.h
    │   └── Application.cpp
    │
    ├── Core/
    │   ├── Window.h
    │   ├── Window.cpp
    │   ├── Time.h
    │   └── Time.cpp
    │
    ├── Graphics/
    │   ├── Buffer.h
    │   ├── Buffer.cpp
    │   ├── VertexArray.h
    │   ├── VertexArray.cpp
    │   ├── Shader.h
    │   ├── Shader.cpp
    │   ├── Texture.h
    │   ├── Texture.cpp
    │   ├── Framebuffer.h
    │   ├── Framebuffer.cpp
    │   ├── UniformBuffer.h
    │   ├── UniformBuffer.cpp
    │   ├── Mesh.h
    │   ├── Mesh.cpp
    │   ├── Model.h
    │   └── Model.cpp
    │
    ├── Scene/
    │   ├── Camera.h
    │   ├── Camera.cpp
    │   ├── Transform.h
    │   ├── Material.h
    │   ├── Light.h
    │   └── SceneObject.h
    │
    ├── Rendering/
    │   ├── Renderer.h
    │   ├── Renderer.cpp
    │   ├── ShadowMap.h
    │   ├── ShadowMap.cpp
    │   ├── PostProcessor.h
    │   ├── PostProcessor.cpp
    │   ├── Skybox.h
    │   └── Skybox.cpp
    │
    └── Debug/
        ├── GLDebug.h
        ├── GLDebug.cpp
        ├── GPUProfiler.h
        └── GPUProfiler.cpp
```

---

# 2. Do Not Create All of This Immediately

Start with this:

```text
src/
├── main.cpp
├── Application/
│   └── Application.*
├── Core/
│   └── Window.*
├── Graphics/
│   ├── Buffer.*
│   ├── VertexArray.*
│   ├── Shader.*
│   └── Texture.*
└── Scene/
    └── Camera.*
```

Then expand only when needed.

Recommended growth:

```text
Need imported models
    ↓
add Mesh + Model

Need clean material handling
    ↓
add Material

Need render-to-texture
    ↓
add Framebuffer

Need shared camera matrices
    ↓
add UniformBuffer

Need shadow mapping
    ↓
add ShadowMap

Need post-processing
    ↓
add PostProcessor

Need skybox/environment mapping
    ↓
add Skybox

Need GPU diagnostics
    ↓
add Debug/
```

This prevents architecture from becoming the project instead of rendering.

---

# 3. Responsibilities by Folder

## `Application/`

Owns the high-level program lifecycle.

Typical responsibility:

```text
initialize
load scene
process input
update scene
render frame
shutdown
```

Do not put low-level OpenGL buffer code here.

---

## `Core/`

Small platform/runtime utilities.

### `Window`
Owns:
- GLFW initialization relationship
- window creation/destruction
- OpenGL context
- resize events
- input-facing window access

### `Time`
Owns:
- frame delta time
- optional elapsed time
- timing helpers

Do not turn `Core` into a dumping ground.

---

## `Graphics/`

Low-level OpenGL resource wrappers.

These classes should correspond fairly closely to real GPU/OpenGL resources.

### Buffer
May eventually represent:
- vertex buffer
- index buffer

You may keep separate `VertexBuffer` / `IndexBuffer` classes if that is clearer while learning.

### VertexArray
Owns a VAO and its vertex layout configuration.

### Shader
Owns:
- shader compilation
- linking
- program ID
- uniform setters

### Texture
Owns:
- texture ID
- target
- loading
- texture parameters

### Framebuffer
Owns:
- FBO
- attachments
- resize/recreation behavior

Do not create it before Phase 7.

### UniformBuffer
Owns a `GL_UNIFORM_BUFFER`.

Do not create it before the UBO phase.

### Mesh
Contains renderable geometry:
- vertex/index data uploaded to GPU
- VAO
- material texture references

### Model
Contains one or more meshes loaded through Assimp.

---

# 4. `Scene/`

Represents objects in the world rather than raw OpenGL resources.

## Camera

Contains:

```text
position
forward
up
yaw
pitch
FOV
near/far planes
```

Produces view/projection matrices.

---

## Transform

Keep this deliberately simple:

```cpp
struct Transform
{
    glm::vec3 position{0.0f};
    glm::vec3 rotation{0.0f};
    glm::vec3 scale{1.0f};

    glm::mat4 Matrix() const;
};
```

---

## Material

Initially it may contain:

```text
diffuse texture
specular texture
shininess
```

Later:

```text
normal map
transparency
emissive properties
```

Do not design PBR materials yet.

---

## Light

Simple POD-style structures are sufficient:

```cpp
struct DirectionalLight;
struct PointLight;
struct SpotLight;
```

Do not build a polymorphic light hierarchy unless you actually encounter a reason.

---

## SceneObject

A simple object can be:

```text
Transform
Model/Mesh reference
Material reference
```

Avoid ECS architecture for this project.

---

# 5. `Rendering/`

This folder contains systems that perform **multi-step rendering operations**, rather than wrapping individual GPU resources.

Do not create these classes until the matching phase.

## Renderer

Initially this can be very small.

Possible responsibility:

```text
begin frame
render opaque objects
render transparent objects
render selected object
```

Avoid a giant `Renderer` class that knows everything.

---

## ShadowMap

Added when you implement shadows.

Owns:
- shadow framebuffer
- depth texture
- light-space matrix configuration
- shadow-map resolution

---

## PostProcessor

Added after framebuffers.

Owns:
- screen quad
- post-process shader
- related framebuffer(s)

Later it may coordinate:
- HDR
- tone mapping
- blur
- bloom

---

## Skybox

Owns:
- cubemap
- skybox VAO
- skybox shader/render function

---

# 6. `Debug/`

Add this late, when you start actively debugging and profiling GPU work.

## GLDebug

Contains:
- OpenGL debug callback
- readable error messages
- optional debug labels/groups

## GPUProfiler

Contains:
- timer-query helpers
- simple per-pass GPU timing

Example output:

```text
Shadow Pass      0.74 ms
Scene Pass       2.13 ms
Bloom Blur       0.81 ms
Post Process     0.16 ms
```

---

# 7. Third-Party Dependencies

## Core Dependencies

| Dependency | Purpose | Recommendation |
|---|---|---|
| GLFW | Window, OpenGL context, keyboard/mouse events | External/package-managed |
| GLAD | OpenGL function loader | Vendor generated source |
| GLM | Vector/matrix mathematics | External/package-managed |
| stb_image | Image loading | Vendor single header |
| Assimp | 3D model importing | External/package-managed |
| OpenGL | Rendering API | Windows/OpenGL driver |

---

# 8. Recommended Dependency Strategy

Use two categories.

## A. Vendor tiny/source dependencies

Keep these directly in:

```text
external/
```

### GLAD

```text
external/glad/
├── include/
│   ├── glad/
│   └── KHR/
└── src/
    └── glad.c
```

Generate GLAD for the OpenGL version/profile you are targeting.

For this project, staying with **OpenGL 3.3 Core** initially is completely sufficient for:
- framebuffers
- shadows
- cubemaps
- instancing
- UBOs
- HDR
- bloom
- stencil
- MSAA

Some optional advanced experiments may eventually justify a newer OpenGL version.

---

### stb_image

```text
external/stb/
└── stb_image.h
```

Then create one implementation source file, for example:

```cpp
#define STB_IMAGE_IMPLEMENTATION
#include <stb_image.h>
```

Do not define `STB_IMAGE_IMPLEMENTATION` in more than one translation unit.

---

# 9. Package-Managed Dependencies

For larger libraries, avoid copying random binaries and headers into the repository.

Recommended package-managed libraries:

```text
GLFW
GLM
Assimp
```

On Windows, **vcpkg** is a good fit if you want to improve your project/dependency setup skills.

Conceptually:

```text
vcpkg
├── glfw3
├── glm
└── assimp
```

Benefits:
- cleaner repository
- correct headers/libraries
- easier dependency updates
- easier Debug/Release configuration
- avoids manually copying `.lib` files around

If you prefer to focus purely on OpenGL for now, your existing manually configured Visual Studio dependency setup is also acceptable.

Do not let package-manager learning block the rendering project.

---

# 10. External Tools That Are Not Linked Libraries

These are part of the workflow but should not live inside the repository as dependencies.

## RenderDoc

Purpose:

```text
GPU frame capture
draw-call inspection
texture inspection
framebuffer inspection
shader/state debugging
```

Install it separately.

Do not copy RenderDoc binaries into the project.

---

## Visual Studio Graphics / Diagnostics

Useful for CPU-side debugging and ordinary C++ work.

---

## Git / GitHub

Use for:
- source history
- milestones
- experimentation branches
- documenting progress

---

# 11. Optional Dependency: Dear ImGui

Do **not** add ImGui initially.

It can be useful later for a tiny developer/debug panel containing controls such as:

```text
Exposure
Bloom strength
Shadow bias
Light intensity
MSAA on/off
Post-process mode
GPU timings
```

That is a legitimate use.

Do not turn it into:
- scene editor
- asset browser
- hierarchy editor
- level editor

That would expand the project's scope significantly.

---

# 12. Recommended Includes Policy

Avoid relative include chains like:

```cpp
#include "../../../Graphics/Shader.h"
```

Prefer configuring the project's include path so code can use:

```cpp
#include "Graphics/Shader.h"
#include "Scene/Camera.h"
#include "Application/Application.h"
```

For third-party code:

```cpp
#include <glad/glad.h>
#include <GLFW/glfw3.h>
#include <glm/glm.hpp>
#include <assimp/Importer.hpp>
#include <stb_image.h>
```

A useful convention:

```text
"..."  → your project's headers
<...>  → third-party/system headers
```

---

# 13. Header Dependency Hygiene

Headers should include only what they require.

Prefer forward declarations when practical.

Example:

Instead of including a complete model header in a class header just to store a pointer:

```cpp
class Model;

class SceneObject
{
    Model* model;
};
```

Then include `Model.h` in the `.cpp`.

Do not obsess over this initially, but gradually improve it as the project grows.

---

# 14. Shader Organization

Do not put every experiment into one huge fragment shader.

A good progression is:

```text
scene/
    normal scene lighting

shadow/
    shadow depth pass

outline/
    stencil outline

skybox/
    cubemap rendering

post/
    framebuffer processing

debug/
    visualization shaders
```

When code begins repeating heavily between shaders, **then** consider GLSL preprocessing/include infrastructure.

Do not build a shader include system at the beginning.

---

# 15. Resource Paths

Keep all runtime resources underneath:

```text
res/
```

Example:

```text
res/shaders/scene/scene.vert
res/textures/concrete/albedo.jpg
res/models/forklift/forklift.obj
res/cubemaps/night/right.jpg
```

The application should run with the repository/project root as its working directory.

Later, a small resource-path helper can centralize the root:

```cpp
ResourcePath("textures/concrete/albedo.jpg");
```

Do not build a complete asset manager unless duplicate loading becomes a real problem.

---

# 16. Git Repository — What to Commit

Commit:

```text
src/
res/
external/glad/
external/stb/
docs/
README.md
.gitignore
.sln
.vcxproj
.vcxproj.filters
```

Also commit asset licenses/attribution where required.

---

# 17. Git Repository — What NOT to Commit

Exclude:

```gitignore
.vs/
x64/
Debug/
Release/

*.obj
*.pdb
*.ilk
*.exe
*.dll
*.exp
*.idb
*.tlog
*.log

Thumbs.db
.DS_Store
```

If vcpkg is used, do not commit its installed package tree.

---

# 18. Dependency Ownership Summary

```text
REPOSITORY
│
├── YOUR CODE
│   └── src/
│
├── YOUR RUNTIME ASSETS
│   └── res/
│
├── SMALL VENDORED SOURCE LIBRARIES
│   └── external/
│       ├── glad/
│       └── stb/
│
├── PACKAGE-MANAGED LIBRARIES
│   ├── GLFW
│   ├── GLM
│   └── Assimp
│
└── EXTERNAL DEVELOPMENT TOOLS
    ├── Visual Studio
    ├── Git
    └── RenderDoc
```

This separation makes it immediately clear what is your code, what ships as source with the project, what is installed as a dependency, and what is merely part of the development environment.

---

# 19. Target Architecture

The target flow should remain approximately:

```text
main.cpp
   │
   ↓
Application
   │
   ├─────────────── input/update
   │
   ↓
Scene
   │
   ├── Camera
   ├── Objects
   ├── Lights
   └── Materials
   │
   ↓
Renderer
   │
   ├── Shadow Pass
   ├── Main Scene Pass
   ├── Transparent Pass
   ├── Outline Pass
   ├── HDR/Bloom Passes
   └── Final Post-Process Pass
   │
   ↓
Graphics Resources
   │
   ├── Shader
   ├── Buffer
   ├── VertexArray
   ├── Texture
   ├── Framebuffer
   └── UniformBuffer
   │
   ↓
OpenGL
   │
   ↓
GPU
```

The important separation is:

```text
Scene = what exists

Renderer = how it is drawn

Graphics resources = wrappers around GPU/OpenGL objects

Application = when everything runs
```

---

# 20. Rendering Passes by the End of the Project

By the final stage, one frame may conceptually look like:

```text
FRAME START
    │
    ├── 1. Shadow Depth Pass
    │       scene → depth texture
    │
    ├── 2. Main HDR Scene Pass
    │       opaque geometry
    │       lighting
    │       shadows
    │       skybox
    │
    ├── 3. Transparent Pass
    │       glass
    │
    ├── 4. Selection / Stencil Pass
    │       optional outline
    │
    ├── 5. Bloom Extraction
    │
    ├── 6. Bloom Blur Passes
    │
    ├── 7. Final Post-Process
    │       HDR scene
    │       + bloom
    │       + tone mapping
    │       + gamma correction
    │
    └── 8. Present to Default Framebuffer
```

You should **not** build this pipeline up front.

Your rendering pipeline should grow from:

```text
Scene → Screen
```

to:

```text
Scene → FBO → Screen
```

to:

```text
Shadow → Scene → HDR → Post → Screen
```

one problem at a time.

---

# 21. Recommended Dependency Set for This Project

## Required from the beginning

```text
OpenGL
GLFW
GLAD
GLM
stb_image
```

## Add when model loading begins

```text
Assimp
```

## Install when GPU debugging begins

```text
RenderDoc
```

## Optional much later

```text
Dear ImGui
```

That is enough. Avoid accumulating utility libraries merely because they are common in game engines.

---

# Final Rule

A folder, class, dependency, or abstraction should enter the project only when you can answer:

> **What problem in the current project does this solve?**

Examples:

```text
Repeated shader matrices
    → UniformBuffer

Need image of previous rendering pass
    → Framebuffer

Hundreds of identical crates
    → Instancing

Need shadow depth resource
    → ShadowMap

Need GPU frame inspection
    → RenderDoc
```

This keeps the project challenging without allowing it to grow into an unfinished engine.
