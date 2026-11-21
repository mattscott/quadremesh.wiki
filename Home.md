# Quadremesh

A clean-room C# (.NET 8) automatic quad remesher: triangle mesh in, field-aligned quads out.

Quadremesh reimplements [Instant Meshes](https://github.com/wjakob/instant-meshes) (orientation and position fields, then extraction) and adds [QuadriFlow](https://github.com/hjwdzh/QuadriFlow)'s min-cost-flow extraction as a pure-quad option. It has no native dependencies and no mixed-integer solver.

## Where it fits

Quadremesh is the **first** stage of a three-tool asset pipeline:

```
quadremesh (retopology) → uvbake (UV unwrap) → normalbake (texture bake)
```

The other two: [uvbake](https://github.com/mattscott/uvbake) · [normalbake](https://github.com/mattscott/normalbake). Each tool works on its own.

## Formats

OBJ and binary FBX, for both input and output.

## Pages

- [[Getting Started]]: build, test and install
- [[CLI Reference]]: every command-line option
- [[Library API]]: using it from C#
- [[Design Docs]]: the research and plans behind it


## Contributing and security

Bug reports with a reproducing mesh are the most useful thing you can send. See
[CONTRIBUTING.md](https://github.com/mattscott/quadremesh/blob/main/CONTRIBUTING.md). Report security issues privately, as described in
[SECURITY.md](https://github.com/mattscott/quadremesh/blob/main/SECURITY.md), not in a public issue.
