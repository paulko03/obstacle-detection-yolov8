# Obstacle Detection on Indian Roads using YOLOv8

A computer vision project that detects common road obstacles — pedestrians, cars, motorcycles, buses, trucks — in images of Indian streets, using a pretrained YOLOv8 model. Built as my final year BCA (AI & Data Science) project.

## Overview

Indian roads present a uniquely dense and mixed-traffic environment compared to the datasets most object detection models are benchmarked on. This project uses **YOLOv8n** (the lightweight variant of Ultralytics' YOLOv8) to detect and localize obstacles in real street photos, drawing bounding boxes with class labels and confidence scores.

## Tech Stack

- **Python 3**
- **[Ultralytics YOLOv8](https://github.com/ultralytics/ultralytics)** — pretrained `yolov8n.pt` weights
- **OpenCV** (`opencv-python`) — image handling
- **PyTorch** — backend inference engine
- **Matplotlib** — visualization
- **Google Colab** — development and execution environment

## How It Works

1. Install dependencies (`ultralytics`, which pulls in `torch`, `opencv-python`, etc.)
2. Load the pretrained YOLOv8n model — no custom training required
3. Upload a road image
4. Run inference: `model(img_path)`
5. Display and save the annotated result with bounding boxes and class confidence scores

## Sample Result

Run on a busy street scene, the model detected:

| Class | Count |
|---|---|
| Person | 14 |
| Motorcycle | 9 |
| Bus | 2 |
| Car | 2 |
| Truck | 1 |
| Umbrella | 1 |

Inference time: ~500ms per image (CPU, Colab runtime)

![Sample detection output](output1.jpg)

## Running It Yourself

**Option 1 — Google Colab (recommended)**
Open `Obstacle_Detection_YOLOv8.ipynb` in Colab and run all cells. You'll be prompted to upload your own road image partway through.

**Option 2 — Locally**
```bash
pip install -r requirements.txt
```
Then in Python:
```python
from ultralytics import YOLO

model = YOLO("yolov8n.pt")
results = model("your_image.jpg")
results[0].show()
results[0].save(filename="output.jpg")
```

## Limitations & Future Scope

- Uses an off-the-shelf pretrained model (COCO classes) rather than one fine-tuned on Indian road imagery specifically — auto-rickshaws, cattle, and hand-carts, for instance, aren't distinct classes.
- Confidence scores are modest in dense, cluttered scenes, which is expected for the lightweight `yolov8n` variant.
- Future work: fine-tune on an Indian traffic dataset, extend to video/real-time detection, and add classes specific to Indian road conditions.

## Author

Kousumi Paul — [LinkedIn](https://www.linkedin.com/in/kousumi-paul-0a6278235) · [GitHub](https://github.com/paulko03)
