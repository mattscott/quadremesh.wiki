# CLI Reference

```text
usage: quadremesh <in.obj|.fbx> <out.obj|.fbx> [--target <quads> | --edge <length>] [--pure] [--faithful]
```

| Option | Meaning |
|---|---|
| `--target <quads>` | aim for about this many quads (default 5000) |
| `--edge <length>` | target edge length instead of a quad count |
| `--pure` | pure-quad extraction (QuadriFlow-style integer solve) instead of the default quad-dominant extractor |
| `--faithful` | with `--pure`, take the coarse connectivity from the faithful QuadriFlow edge-graph collapse |

The input and output formats are chosen by file extension.

```sh
quadremesh input.obj output.obj --target 5000
quadremesh input.fbx output.fbx --edge 0.02
quadremesh input.obj output.obj --pure
```

The full faithful QuadriFlow pipeline (`FaithfulPipeline`) is available from the library, not the CLI;
see [[Library API]].
