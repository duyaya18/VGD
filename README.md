# VGD

Code for the AAAI-27 paper “Hallucinations Leave a Grounding
Signature: Verifier-Guided Decoding for Selective Object Correction.”

VGD detects ungrounded object mentions from attention and confidence features,
then rolls back and resumes greedy decoding while suppressing the rejected
object.

Download and extract [VGD-code-and-data.zip](./VGD-code-and-data.zip) for the source code and reproduction scripts.

## Installation

The shared utilities use Python 3.10:

```bash
python -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
```

Model execution requires the corresponding checkpoint and runtime:

```bash
# LLaVA-1.5
pip install -r environment-lock/llava-runtime.txt

# Qwen2-VL or Shikra
pip install -r environment-lock/qwen-shikra-runtime.txt
```

Use separate environments for these profiles. LLaVA and Shikra also require
the compatible serving checkout used by the drivers, supplied through
`VGD_PAI_ROOT`.

Model weights and benchmark data are not included. Obtain the required
LLaVA-1.5, Qwen2-VL, Shikra, COCO/CHAIR, AMBER, NoCaps, and Open Images assets
from their official sources.

## Usage

Prepare annotations:

```bash
python reproduction/preprocess/prepare_coco_annotations.py --help
python reproduction/preprocess/prepare_nocaps_openimages.py --help
```

Collect grounding features:

```bash
python reproduction/features/llava_grounding_probe.py --help
python reproduction/features/qwen_grounding_probe.py --help
python reproduction/features/shikra_grounding_probe.py --help
```

Train and calibrate the verifier:

```bash
python reproduction/training/train_verifier.py --help
python reproduction/training/calibrate_threshold.py --help
```

Run VGD:

```bash
python reproduction/models/llava_vgd.py --help
python reproduction/models/qwen_vgd.py --help
python reproduction/models/shikra_vgd.py --help
```

Evaluate generated captions:

```bash
python reproduction/evaluation/chair_eval.py --help
python reproduction/evaluation/score_amber.py --help
python reproduction/evaluation/score_nocaps_openimages.py --help
```

Additional analysis, causal intervention, timing, and plotting scripts are
under `reproduction/`.

## License

Author-written code is released under Apache-2.0. External models, datasets,
evaluators, and baselines retain their upstream licenses. The vendored CHAIR
evaluator and synonym resource remain subject to the license in
`reproduction/evaluation/chair/`.
