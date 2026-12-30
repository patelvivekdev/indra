# Blood indra-tiny

CPU OCR for the indra-tiny models, written in Blood. The runtime loads the ONNX files directly. It does not use Python, ONNX Runtime, or OpenCV.

## Build

Blood 0.0.26:

```bash
cd blood
blood build --opt 3 --release -o /tmp/indra-tiny-blood app/indra-tiny
```

## Run

Point `--model-dir` at a folder with the indra-tiny files (`det.onnx`, `rec.onnx`, `order.onnx`, `orient.onnx`, `tsr_rel.onnx`, `tsr_split.onnx`, `meta.json`, `table_verify.json`):

```bash
/tmp/indra-tiny-blood --model-dir /tmp/indra-tiny --threads 4 page.png
```

`--format text` and `--format json` are also available. `--bench N` prints warm timings after one warmup pass.

## Checks

```bash
cd blood
blood check
blood lint
blood test
```
