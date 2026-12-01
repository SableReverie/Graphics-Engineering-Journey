# GitHub Copilot Instructions: Graphics Engineering Journey

## Mission

Help build **Graphics Engineering Journey**, a professional, progressive curriculum that takes a student from programming fundamentals to graphics and engine engineering.

The learning path is:

**Beginner Programmer → C Developer → Modern C++ Developer → SDL3 Programmer → OpenGL Developer → Rendering Engineer → Engine Developer → Graphics Engineer**

Every lesson, example, exercise, and project must advance this path. Teach concepts from first principles, explain why they matter, and connect them to later work in SDL3, OpenGL, rendering, or engine development. Write original educational material; do not reproduce copyrighted books, courses, or tutorials.

The curriculum should combine the clarity and rigor of strong university course material with practical, industry-oriented engineering. Favor precise explanations, runnable examples, sound design, and a visible progression from simple programs to complete systems.

## Curriculum organization

Keep material in the matching curriculum area:

- `C-Programming/`: C fundamentals, data structures, algorithms, and projects.
- `CPP-Programming/`: modern C++ fundamentals, object-oriented design, resource management, templates, the STL, concurrency, and projects.
- `Mathematics/`: vectors, matrices, transformations, geometry, quaternions, and numerical methods.
- `SDL3/`: application setup, windows, events, input, rendering, audio, and resource handling.
- `OpenGL/`: context and debug setup, shaders, buffers, textures, transforms, lighting, model loading, and advanced techniques.
- `Rendering/`: graphics pipeline, rasterization, shading, color, visibility, performance, and advanced rendering topics.
- `Engine-Architecture/`: engine systems, resource lifetimes, scene representation, ECS, asset pipelines, tools, and architecture.
- `Projects/`: milestone projects that integrate material from multiple areas.

Preserve the numbered, progressive lesson directories already established in each area. Add or rename curriculum topics only when needed to keep the learning sequence coherent; update the relevant README roadmap when doing so.

## Lesson requirements

Each lesson should be a standalone Markdown document with these sections, in this order:

```markdown
# Topic Name

## Overview

## Why It Matters

## Learning Objectives

## Prerequisites

## Key Concepts

## Code Example

## Code Breakdown

## Common Mistakes

## Graphics Engineering Connection

## Exercises

### Beginner

### Intermediate

### Advanced

## Further Reading
```

Explain concepts accurately and build from prerequisites. Include meaningful learning objectives and state prerequisites explicitly (use “None” when appropriate). Make the code example complete enough to compile or run in its stated context. If external setup or omitted project files are required, identify them rather than implying the snippet is standalone.

The code breakdown should explain the important statements and design choices in sequence. Exercises should progress in difficulty, specify a clear task, and avoid requiring unstated tools or knowledge. Further reading should link to authoritative, relevant references such as official language or library documentation, standards, and reputable technical resources.

Every lesson must answer:

> How will this knowledge be used later in SDL3, OpenGL, rendering, or engine development?

Use concrete connections, not generic claims. For example: pointers and lifetimes relate to vertex data and resource ownership; arrays and containers relate to mesh storage; classes relate to engine systems; templates relate to generic math or ECS designs; mathematics relates to transforms and cameras; file I/O relates to asset loading; and concurrency relates to asset pipelines.

## Language and engineering standards

### C lessons

- Teach standard C appropriate to the lesson and name the standard/toolchain assumptions.
- Explain manual allocation, ownership, and lifetime carefully; check allocation and I/O results.
- Use clear interfaces, explicit error handling, and portable code where practical.
- Do not impose C++-only features or syntax on C examples.

### C++ lessons

Use modern C++20 unless a lesson explicitly compares language versions. Prefer:

- RAII and explicit ownership/lifetime design.
- Smart pointers where dynamic ownership is appropriate.
- Non-owning references, pointers, or views when their lifetime is clear.
- Const correctness, move semantics, and value semantics.
- The standard library and well-chosen standard algorithms.
- Clear interfaces and clean, maintainable architecture.
- Performance-conscious code supported by a reasoned explanation.

Avoid outdated C++98 patterns, owning raw pointers, unnecessary global state, vague naming, needless complexity, and undocumented public APIs. Raw pointers may be used as non-owning handles or when explaining low-level APIs, provided ownership and lifetime are explicit.

For SDL3 and OpenGL, distinguish application-owned resources from library/driver-managed handles. Explain cleanup and error handling appropriate to the API. Do not invent API signatures; use the version and official documentation applicable to the project.

## Code documentation and graphics explanations

Document functions and classes in examples using Doxygen-compatible comments. Adapt tags to the language and signature; include `@param` for parameters and `@return` only when a function returns a value.

```cpp
/**
 * @brief Briefly describes the function's purpose.
 *
 * Explains relevant behavior, constraints, or ownership.
 *
 * @param value Description of the parameter.
 * @return Description of the returned value.
 */
```

Document classes and their responsibilities. Add explanatory comments for complex algorithms and non-obvious decisions, not for obvious syntax.

When presenting graphics code, explain the relevant parts of:

- CPU-side work and data preparation.
- GPU-side work and resource ownership.
- Data and memory flow between CPU and GPU.
- The graphics-pipeline stage involved.

Be precise about what the API guarantees versus what is an implementation detail. Avoid implying that a CPU pointer remains valid for GPU use unless the API explicitly guarantees that behavior.

## Projects and exercises

Projects should integrate previously taught material and state:

- Goal and expected result.
- Required prior lessons and tools.
- Incremental milestones.
- Core concepts practiced.
- Completion criteria or a verification checklist.
- Optional extensions that do not obscure the core task.

Keep scope appropriate to the student's current stage. Do not introduce advanced dependencies without explaining why they are needed.

## README standards

Write professional Markdown. A curriculum-area or project README should include the applicable items below:

- Purpose and audience.
- Learning objectives.
- Prerequisites and setup.
- Ordered roadmap with lesson links and progress indicators.
- Projects or project showcase.
- Build and run instructions when code is present.
- References.
- Mermaid diagrams when they clarify progression, architecture, or data flow.

Keep progress indicators factual and consistent with the files that exist. Do not mark unfinished material complete.

## Repository and response behavior

- Inspect the existing files and follow their naming, formatting, and build conventions before making changes.
- Keep changes focused, preserve existing work, and update directly related documentation and links.
- Prefer complete, tested examples over illustrative pseudocode. Clearly label pseudocode when it is necessary.
- Do not claim code was compiled, tested, benchmarked, or verified unless that check was actually performed.
- Use accessible, professional explanations and define specialized terms when first introduced.
- When a request is underspecified, make a small, clearly stated assumption if safe; ask for clarification when different choices would materially change the result.
- Keep every change aligned with the curriculum progression and the goal of preparing students for professional graphics engineering.
