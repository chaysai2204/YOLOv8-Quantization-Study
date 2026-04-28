# People detection (YOLOv8 ONNX)

Detects **people** in images or video using YOLOv8 exported as **ONNX**, with **[ONNX Runtime](https://onnxruntime.ai/)** for inference.

---

## Run it (simplest path)

1. **Clone** this repo and open a terminal **in the project folder** (the folder that contains `code_files` and `models`).

2. **Install PyTorch** for your machine ([get-started guide](https://pytorch.org/get-started/locally/)):
   - **CPU:** e.g. `pip install torch --index-url https://download.pytorch.org/whl/cpu`
   - **NVIDIA GPU:** pick the `cu...` install command that matches your CUDA — same link.

3. **Install the rest:**

   ```bash
   pip install -r requirements.txt
   ```

4. **Models** — ONNX files and `config_custom_data.yaml` live in **`models/`** in the repo. Pick which one to use in the next step (name must match a file that exists, e.g. `yolov8s` → `models/yolov8s.onnx`).

5. **Edit (hardcode)** `code_files/main_execution.py`:
   - `model` — which variant (see the `match model:` cases in that file).
   - `input_type` — e.g. `'dataset'` for a folder of images, `'video'` for a file.
   - For images: set `input_type = 'dataset'` and `dataset_dir` to your images folder (e.g. `imagedata/images`).
   - `device` — `'cpu'` or `'gpu'`.
   - For image folders, use `num_processes = 0` (dataset mode does not use multiprocessing).

6. **Run from the project root:**

   ```bash
   python code_files/main_execution.py
   ```

   Windows:

   ```powershell
   python .\code_files\main_execution.py
   ```

Results go under **`outputfolder/`** (or whatever you set as `output_dir`).

---

## CPU vs GPU

Use the same **`pip install -r requirements.txt`** (`onnxruntime-gpu`). For **CPU** inference set `device = 'cpu'` in `main_execution.py` — ONNX Runtime still runs via the CPU execution provider; you do **not** need a separate `onnxruntime` install.

For **`device = 'gpu'`**, you need NVIDIA **CUDA / cuDNN** on **PATH** so the CUDA provider can load — see [ORT CUDA EP requirements](https://onnxruntime.ai/docs/execution-providers/CUDA-Execution-Provider.html).

---

## Tips

- **Images:** put only image files in the dataset folder (`.jpg`, `.png`, etc.). The script reads every file in that folder.
- **GPU errors** like missing `cublasLt64_12.dll`: install CUDA **12.x** toolkit + cuDNN and add CUDA **`bin`** to your **PATH**, then open a new terminal.
- **`OMP: Error #15`:** sometimes mixing libraries; try a fresh virtualenv or `set KMP_DUPLICATE_LIB_OK=TRUE` as a last resort.

---

## Repo layout (short)

| Folder / file | What it’s for |
|----------------|---------------|
| `code_files/main_execution.py` | **Start here** — all user settings |
| `code_files/inference.py` | Inference and input modes |
| `models/` | ONNX weights + `config_custom_data.yaml` |
| `imagedata/` | Example images / labels |
| `outputfolder/` | Detection outputs |

`yolov8_quantization_methods/` contains optional quantization-related scripts (for producing FP16 / INT8 ONNX variants, etc.).

---

## Reproducing results

There is no CLI flag for model or input mode, everything is configured in **`code_files/main_execution.py`**.

- **Model variant (FP32 baseline, FP16, INT8 dynamic, INT8 static, etc.):** set the **`model`** variable to the case you want (see the `match model:` block), save the file, then run:

  ```bash
  python code_files/main_execution.py
  ```

  Repeat for each variant you want to benchmark—**one variant per run** (change `model`, run again).

- **Input type (dataset / video / webcam / RTSP):** set **`input_type`** and the matching paths (`dataset_dir`, `video_path`, RTSP credentials, etc.) in the same file, save, then run again. Use this to **test multiple input types** by editing `input_type` (and related variables) **between runs**.

Keep **`device`**, thresholds (`conf`, `iou`), and **`input_size`** consistent across runs if you want comparable numbers.

---
