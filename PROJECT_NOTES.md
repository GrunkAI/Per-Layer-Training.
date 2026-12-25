# Per-Layer Training

An experimental C# / ILGPU next-character model using per-input nearest-key slot routing, layer normalization, tanh activations, residual hidden layers, and AdamW.

## Source

The original C# project is currently stored inside [Per-Layer-Training.zip](Per-Layer-Training.zip), under the `NeuronBP/` directory. The archive contains the source, project file, run script, README, and historical run log.

## Build

Requires the .NET 10 SDK. Extract the archive, then run:

```sh
unzip -q Per-Layer-Training.zip -d .
dotnet restore NeuronBP/NeuronBP.csproj
dotnet build NeuronBP/NeuronBP.csproj -c Release --no-restore
```

## Run

The program requires a CUDA-capable NVIDIA GPU and a plain-text corpus. Put `corpus.txt` in `NeuronBP/` (or pass `corpus=path/to/file.txt`):

```sh
cd NeuronBP
dotnet run -c Release -- mode=stage slots=8
```

Use `slots=1` as the single-slot comparison. The included run log is a historical experiment, not a reproducible benchmark: its corpus is not included.

## Training modes

- `mode=stage`: train one layer at a time while freezing earlier layers.
- `mode=e2e`: train all layers together.

## Current investigation

The included log reports lower final validation loss for `slots=1` than `slots=8` in the recorded equal-time runs. That is a result to investigate, not proof that slot routing is inherently worse. Useful next measurements are per-kernel time (especially Match, SlotGradW, and SlotBackLin), slot occupancy, and repeated runs with the same corpus and multiple seeds.

## CI scope

GitHub Actions extracts the archive, restores, and compiles the project. It does not run training or the GPU gradient check because hosted runners do not provide the required NVIDIA CUDA environment or the experiment's corpus.
