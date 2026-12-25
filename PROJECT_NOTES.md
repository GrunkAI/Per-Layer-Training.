# Per-Layer Training

An experimental C# / ILGPU next-character model using per-input nearest-key slot routing, layer normalization, tanh activations, residual hidden layers, and AdamW.

## Source

The current source project is in [NeuronBP/](NeuronBP/). The original [source archive](Per-Layer-Training.zip) is retained for reference.

## Build

Requires the .NET 10 SDK:

```sh
dotnet restore NeuronBP/NeuronBP.csproj
dotnet build NeuronBP/NeuronBP.csproj -c Release
```

## Run

The program requires a CUDA-capable NVIDIA GPU and a plain-text corpus. Place `corpus.txt` beside the executable (or pass `corpus=path/to/file.txt`):

```sh
dotnet NeuronBP/bin/Release/net10.0/NeuronBP.dll mode=stage slots=8
```

Use `slots=1` as the dense/single-slot comparison. The included run log is a historical experiment, not a reproducible benchmark: its corpus is not included.

## Training modes

- `mode=stage`: train one layer at a time while freezing earlier layers.
- `mode=e2e`: train all layers together.

## Current investigation

The included log reports lower final validation loss for `slots=1` than `slots=8` in the recorded equal-time runs. That is a result to investigate, not proof that slot routing is inherently worse. Useful next measurements are per-kernel time (especially Match, SlotGradW, and SlotBackLin), slot occupancy, and repeated runs with the same corpus and multiple seeds.

## CI scope

GitHub Actions restores and compiles the project. It does not run training or the GPU gradient check because hosted runners do not provide the required NVIDIA CUDA environment or the experiment's corpus.
