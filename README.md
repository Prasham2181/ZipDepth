# ZipDepth (model code only)

Trimmed copy of the `zipdepth` Python package from
[fabiotosi92/ZipDepth](https://github.com/fabiotosi92/ZipDepth) (MIT license,
see `LICENSE`) — model architecture only, no training/eval/data code, no
checkpoints.

Exists so `Spiking_RL_Pear`'s `src/zipdepth_head.py` can import
`zipdepth.model.architecture` for benchmarking on the Jetson. It expects this
repo to be checked out as a **sibling directory** of the `Spiking_RL_Pear`
checkout (same parent folder), e.g.:

```
some_dir/
  Spiking_RL_Pear/
  ZipDepth/
```
