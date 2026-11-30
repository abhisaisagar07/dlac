# Deep Learning Skill Lab — VisionPort (Skill 1–5)

**Name:** Mekonda Abhi Sai Sagar
**Roll No.:** 2520090173
**Course:** Deep Learning Skill Lab (DLAC 25CS3112E)
**Guide:** Mrs. Ch. Anitha

## Mam's method — what to do

1. Copy the code to Google Colab.
2. Run it in Colab (Runtime > Run all).
3. Check the output is there.
4. Save the notebook **with output** in Colab.
5. Download it from Colab.
6. Upload it to GitHub in this repo, in the `skill/` folder.

Do one skill at a time. Do not upload a notebook with no output.

## Files in this folder

| File | What it does | What you must upload in Colab when it asks | Output you should see |
|---|---|---|---|
| DL-Skill-1-VisionPort-YOLOv8-Object-Detection.ipynb | YOLOv8 object detection on a real photo | `images (6).jpeg` — a real photograph | 21 objects detected. Top: car 92.46%. Image size (424, 724, 3). |
| DL-Skill-2-VisionPort-FastAPI-End-to-End-Architecture.ipynb | FastAPI server + YOLOv8, POST /predict, JSON reply | `images (6).jpeg` — same photo as Skill 1 | FastAPI at http://127.0.0.1:8000, 21 objects, inference 7250.29 ms, CPU only. TensorRT not installed, Triton not running. |
| DL-Skill-3-VisionPort-Lifecycle-Breakdown-Benchmark.ipynb | Latency breakdown by stage, concurrency 1 / 4 / 8 / 16 | Nothing to upload | Totals 15.4, 17.0, 20.7, 26.9 ms. GPU inference is the biggest stage. Note: these latencies are simulated values written in the code, not a measured GPU run. |
| DL-Skill-4-VisionPort-Repository-Git-PyTorch-CUDA.ipynb | VisionPort repo, Git branch + merge, PyTorch/CUDA check, small CNN | Nothing to upload | Commits ee800d3, f80e5eb, merge b5f0540. PyTorch 2.14.1+cpu, CUDA False, CPU. CNN 5,418 params, CPU 17.2675 ms. |
| DL-Skill-5-COCO-Traffic-Dataset-Exploration.ipynb | COCO128 traffic photos + bounding boxes | `coco128 (1).zip` | 128 photos, 22 traffic images, 90 annotations. Car 46, traffic light 13, truck 12. Average 4.09 objects per image. |

## GitHub location

Repo: `abhisaisagar07/Diabetic-Retinopathy-Severity-Classification`
Folder: `skill/`
Upload these 5 `.ipynb` files there, with output saved inside each one.

## Notes — be honest in viva

- Skill 2 ran on CPU. GPU was False, TensorRT was not installed, Triton was not running. Triton / TensorRT in the diagram are conceptual in this run.
- Skill 3 latencies are simulated realistic values from the code, not measured on a GPU.
- Skill 4 predicted classes were all 9 because the input was random noise and the model was untrained — that run only proves the model executes, it is not accuracy.
