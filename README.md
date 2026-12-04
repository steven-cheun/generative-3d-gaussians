# Generative 3D Gaussians

Course project for Generative AI: a reproduction and extension of **DreamGaussian** (Tang et al., ICLR 2024), which turns a single image or a text prompt into a textured 3D object using SDS-guided 3D Gaussian Splatting.

**Status:** complete. Image-to-3D and text-to-3D reproduced, and our improvement implemented and evaluated over 7 conditions, 14 objects and 3 seeds (294 runs).

| | |
|---|---|
| Team | Steven Cheun, Hector Pena |
| Original paper | [arXiv 2309.16653](https://arxiv.org/abs/2309.16653) |
| Original code | [dreamgaussian/dreamgaussian](https://github.com/dreamgaussian/dreamgaussian) (upstream commit `69a3c70`) |
| Our improvement | A second reference photo from the side |
| Headline result | Proportion error 0.218 down to 0.070, a 68% drop (p = 0.013) |

---

## Our improvement

One photo fixes an object's width and height but says nothing about its depth, so Zero123 has to invent it. It often guesses badly, and a flat cartridge comes out about four times too thick.

We add a second reference photo from the side at a known angle. Both photos get a reference loss in stage 1. Zero123 still takes one photo at a time, so which one it sees is a design choice, and we test all three options:

| Condition | What Zero123 is conditioned on |
|---|---|
| 2V-a | always the front photo (the original conditioning) |
| 2V-b | the photo nearest to each sampled view |
| 2V-c | one of the two photos at random each step |

**iFusion** (Wu et al., arXiv [2312.17250](https://arxiv.org/abs/2312.17250)) also adds a second view to DreamGaussian, but it estimates the second camera's pose and fine-tunes Zero123 with LoRA. We use known angles and measure shape error against the ground-truth scans. 2V-c follows iFusion's random conditioning rule.

---

## Results

Test set: 14 Google Scanned Objects (`data/gso_inputs/objects.csv`), 3 seeds each. Lower proportion error is better.

| Tag | Condition | Proportion error | CLIP | Held-out CLIP |
|---|---|---|---|---|
| `gso_baseline` | Original reproduction | 0.264 | 0.682 | n/a |
| `gso_bexact` | Front only, exact outline | 0.258 | 0.686 | 0.718 |
| `gso_bpair` | **Front only, control for the two-view runs** | **0.218** | 0.719 | 0.752 |
| `gso_side` | Side only | 0.188 | 0.681 | 0.706 |
| `gso_2va` | **2V-a** | **0.094** | 0.732 | 0.774 |
| `gso_2vb` | **2V-b** | **0.070** | 0.734 | 0.772 |
| `gso_2vc` | **2V-c** | **0.069** | 0.737 | 0.777 |

Metrics:

- **Proportion error** (primary): `e = ½(|ln r_w| + |ln r_d|)`, where `r_w` and `r_d` are our width/height and depth/height ratios divided by the scan's. Zero is perfect, one ratio off by 2x gives 0.35, both give 0.69.
- **CLIP similarity**: the paper's metric, between renders and the reference photo.
- **Held-out CLIP**: the same, excluding 90 and 270 degrees, the angles a two-view run gets as input.

Findings:

- Two photos cut proportion error by about two thirds (p = 0.013, Wilcoxon signed-rank, better on 10 of 14 objects).
- Most of the gain comes from fitting the side photo at all, which is 2V-a. Letting Zero123 see it helps further but is only suggestive (2V-a to 2V-b, p = 0.07).
- Nearest and random conditioning make no measurable difference (0.070 against 0.069, p = 0.068).
- The worst-stretched objects improve most, from 0.372 to 0.075. The cartridge's depth ratio goes from 4.06 to about 1.2.
- The best single photo chosen in hindsight only reaches 0.101, so two photos beat any one-photo choice.
- Costs: objects that were already well proportioned (cups, T. rex, lion) get slightly worse, and CLIP rises only about 0.02, which is not significant. CLIP compares renders against the front photo, so it is close to blind to depth. The shark's shape error fell by 69% while its CLIP barely moved.

`gso_bpair` is the fair control rather than `gso_baseline`, because it uses the same shared zoom and exact outline as the two-view runs, so the only difference is the second photo.

Reproduction CLIP is 0.682 against the paper's 0.738, but on a different test set (our 14 GSO objects against the paper's own 30 images), so the two are not directly comparable. A run takes 59 to 66 seconds per object on the RTX 5070, with peak VRAM under 6 GB.

---

## Repository layout

```
dreamgaussian/   Authors' code (first commit is unmodified upstream, later commits are our changes)
docker/          Dockerfile and pinned package versions
scripts/         Our batch runners, input preparation and evaluation
notebooks/       Analysis notebooks 04 to 06
data/            Test-set input images and objects.csv
results/         Run logs, metric CSVs and console output of the long jobs
CHANGELOG.md     Dated log of every change to shared code, and why
```

Notebooks, all CPU only, reading the committed CSVs:

| Notebook | Covers |
|---|---|
| `04_evaluation.ipynb` | Baseline evaluation: per-object CLIP, seed spread, per-group tables, comparison with the paper |
| `05_failures.ipynb` | Failure analysis: decimation cap, mesh size against CLIP, failure tags, usable-angle check |
| `06_results.ipynb` | The two-view experiment: every table and figure in the report, plus significance tests |

Main scripts:

| Script | Does |
|---|---|
| `image_prep.py` | Renders GSO scans and processes the head-on render into a 256x256 RGBA input |
| `pair_prep.py` | Builds the two-view, side-only and exact-outline inputs |
| `run_batch.py` | Runs both stages over images and seeds, logging time, VRAM, Gaussian count and mesh size |
| `run_2v_all.sh`, `run_2vc.sh` | The full experiment, unattended |
| `run_text3d.sh` | Text-to-3D for 4 prompts in three settings |
| `eval_clip.py`, `clip_sim.py` | CLIP similarity per object, seed and angle |
| `proportions.py` | Proportion error of each mesh against the GSO scan |
| `compare_videos.py`, `make_sheets.py` | Side-by-side videos and contact sheets for the visual check |
| `export.sh` | Copies the deliverables to a chosen folder |

---

## Environment

Tested on an **NVIDIA RTX 5070** (Blackwell, compute capability 12.0), Windows 11 with WSL2 and Docker. A CUDA GPU is needed to generate 3D models, but not to rerun the notebooks.

- Base image `pytorch/pytorch:2.11.0-cuda12.8-cudnn9-devel` (PyTorch 2.11, CUDA 12.8)
- Packages pinned in `docker/constraints.txt`, with the exact environment of the runs in `docker/pip-freeze-2026-10-19.txt`
- CUDA extensions (diff-gaussian-rasterization, simple-knn, nvdiffrast) compiled for `sm_120`
- MVDream, for text-to-3D only, is installed in the container and not yet in the Dockerfile: `pip install -c docker/constraints.txt git+https://github.com/bytedance/MVDream`

```bash
# build
docker build -f docker/Dockerfile -t dreamgaussian:cu128 .

# start a container
docker run -it --gpus all --name dg \
  -v <parent-of-this-repo>:/workspace \
  -v ~/hf-cache:/root/.cache/huggingface \
  dreamgaussian:cu128 bash
```

`~/hf-cache` keeps the model weights (about 2.5 GB) between containers. The image's default folder is `/workspace/generative-3d-gaussians/dreamgaussian`, so keep the repo folder named `generative-3d-gaussians`.

For other GPUs, change `TORCH_CUDA_ARCH_LIST` in `docker/Dockerfile` (`"7.5;12.0"` also supports the RTX 20-series) and rebuild.

---

## Quick start

Run these inside the container from `dreamgaussian/`. `force_cuda_rast=True` avoids OpenGL, which may be unavailable in WSL.

One photo, the original method:

```bash
python main.py  --config configs/image.yaml input=data/anya_rgba.png save_path=anya force_cuda_rast=True
python main2.py --config configs/image.yaml input=data/anya_rgba.png save_path=anya force_cuda_rast=True
kire logs/anya.obj --save_video logs/anya.mp4 --wogui --force_cuda_rast
```

Two photos, our improvement. `side_input=auto` loads `<name>_side.png` from the same folder:

```bash
python main.py  --config configs/image.yaml \
  input=../data/gso_inputs_2v/shark_rgba.png side_input=auto \
  zero123_cond=nearest seed=0 save_path=shark_2vb force_cuda_rast=True
python main2.py --config configs/image.yaml \
  input=../data/gso_inputs_2v/shark_rgba.png save_path=shark_2vb force_cuda_rast=True
```

Use `zero123_cond=front` for 2V-a and `zero123_cond=random` for 2V-c. With the default `side_input: null` the code behaves exactly like upstream.

The full experiment:

```bash
bash scripts/run_2v_all.sh   # 2V-a, 2V-b, side only, baseline-exact, then CLIP
bash scripts/run_2vc.sh      # 2V-c, then CLIP and proportion error for every tag
bash scripts/run_text3d.sh   # text-to-3D in three settings
```

Text-to-3D needs an `hf_key`, because `stabilityai/stable-diffusion-2-1-base` was removed from Hugging Face:

```bash
python main.py --config configs/text.yaml prompt="a corgi" \
  hf_key=sd2-community/stable-diffusion-2-1-base save_path=corgi force_cuda_rast=True
```

MVDream runs through `configs/text_mv.yaml`. It fixes the Janus problem on both test prompts, though its colors stay unnatural.

---

## Changes to the original code

| Change | Where | Why |
|---|---|---|
| Add `#include <cfloat>` | `simple-knn/simple_knn.cu` | Newer compilers no longer include it implicitly, so the build failed |
| Seed command-line runs from config, and `cudnn.benchmark` from True to False | `main.py`, `main2.py`, `configs/*.yaml` | Seeding was GUI only. A fixed algorithm choice makes runs repeatable, though they still differ about 2 to 3% from GPU nondeterminism, which is why we average 3 seeds |
| Two-view reference loss: `side_input`, `side_azimuth`, and a known-view loss that loops over `self.ref_views` | `main.py`, `configs/image.yaml` | Our improvement. Off by default, and the front keeps its baseline weight because the per-photo losses are summed |
| `zero123_cond` with values `front`, `nearest` and `random` | `main.py`, `configs/image.yaml` | The design choice our experiment tests. `front` reproduces the original conditioning, and the random pick has its own generator so camera angles still match across conditions for a given seed |
| `hf_key` option | `main.py`, `main2.py`, `configs/text.yaml` | The official Stable Diffusion 2.1 base repo was removed from Hugging Face |
| MVDream scheduler loaded from a community mirror | `guidance/mvdream_utils.py` | Same reason. The MVDream weights still come from `MVDream/MVDream` |
| Per-angle output, and the `clip_0` to `clip_315` and `clip_heldout` columns | `scripts/clip_sim.py`, `scripts/eval_clip.py` | Needed to exclude the input angles from CLIP |
| `clip_sim.py` fixed for transformers 5 | `scripts/clip_sim.py` | Copy of the authors' `kiui/cli/clip_sim.py`, with features computed as vision model then projection, which is the same math |

`CHANGELOG.md` has the dated detail. `git diff 876d6fc -- dreamgaussian/` shows every change to the authors' code.

---

## Data

| Folder | Contents |
|---|---|
| `data/gso_inputs/` | 14 front inputs, 256x256 RGBA, background removed with rembg |
| `data/gso_inputs_2v/` | Front and side pairs, one shared zoom per object |
| `data/gso_inputs_side/` | Side-only control |
| `data/gso_inputs_exact/` | Front only, own zoom, exact outline |

Outlines for the two-view inputs come from `kire` depth renders rather than rembg, which cut away white parts touching the white background. The shared zoom shrinks the front view to 55 to 66% of its usual size for the three long objects (orca, shark, turtle) so both views fit the same frame.

Generated meshes and turntable videos are too large to commit. Rebuild them with the scripts above, or see the report figures and the recorded presentation.

---

## Credits and licenses

This project builds directly on the work below. All original license files are kept in `dreamgaussian/`.

- **DreamGaussian** by Tang, Ren, Zhou, Liu and Zeng. MIT License.
- **3D Gaussian Splatting** by Kerbl, Kopanas, Leimkühler and Drettakis (Inria). `simple-knn` and the differentiable rasterizer derive from this work and are under the Inria license, for non-commercial research and evaluation only. See `dreamgaussian/LICENSE_GAUSSIAN_SPLATTING.md`.
- **diff-gaussian-rasterization** (the fork with depth and alpha) and **kiuikit** by Jiaxiang Tang.
- **nvdiffrast** by NVIDIA Research.
- **Zero-1-to-3** (Liu et al., ICCV 2023), the view-conditioned diffusion model used as guidance. Zero123-XL weights via Hugging Face (`ashawkey/zero123-xl-diffusers`).
- **MVDream** (Shi et al., 2023), used in the text-to-3D comparison.
- **Google Scanned Objects** (Downs et al., 2022), the 14 test objects and their ground-truth scans.
- **iFusion** (Wu et al., 2023), prior work on adding a second view.

Because of the Inria license, this repository is for non-commercial research and educational use.

```bibtex
@misc{tang2024dreamgaussiangenerativegaussiansplatting,
      title={DreamGaussian: Generative Gaussian Splatting for Efficient 3D Content Creation}, 
      author={Jiaxiang Tang and Jiawei Ren and Hang Zhou and Ziwei Liu and Gang Zeng},
      year={2024},
      eprint={2309.16653},
      archivePrefix={arXiv},
      primaryClass={cs.CV},
      url={https://arxiv.org/abs/2309.16653}, 
}
```
