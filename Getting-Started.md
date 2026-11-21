# Getting Started

## Requirements

- .NET 8 SDK (`global.json` rolls forward to newer SDKs)
- Windows, Linux or macOS. CI runs on Windows and Linux.

## Build and test

```sh
git clone https://github.com/mattscott/quadremesh.git
cd quadremesh
dotnet build
dotnet test
```

## Run the CLI

```sh
dotnet run -c Release --project src/Quadremesh.Cli -- input.obj output.obj --target 5000
```

## Next

- [[CLI Reference]]
- [[Library API]]
