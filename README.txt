AI 375 Computer Vision - Assignment 2: Small Object Detection with YOLOv8
=====================================================================
DATASET: VisDrone2019-DET (10 classes: pedestrian, people, bicycle, car, van, truck, tricycle, awning-tricycle, bus, motor)
  train: 6471 images (343205 objects) of 6471
  val  : 548 images (38759 objects) of 548
  test : 1610 images (75102 objects) of 1610  (VisDrone2019-DET-test-dev, never used in training)
  % of test objects smaller than 32x32 px: 67.7
PREPROCESSING: raw VisDrone annotations (x,y,w,h,score,category,...) converted to YOLO txt (class-1, normalised xywh);
  ignored regions (score=0) and category 'others' removed; if a subset was used it was sampled with random seed 0.
MODEL: yolov8s.pt (COCO-pretrained). Baseline = unmodified weights; fine-tuned = same architecture trained on VisDrone-train.
TRAINING: epochs=30, batch=16, imgsz=640, lr0=0.001, optimizer=AdamW, seed=0, deterministic=True.
  Best epoch chosen on validation set (Ultralytics fitness = 0.1*mAP50 + 0.9*mAP50-95). Full config: training_config.yaml
EVALUATION: both models run on the identical test images at imgsz=640, conf=0.001, NMS IoU=0.6, batch size 1.
  Baseline predictions are remapped COCO->VisDrone for the 6 shared classes; both models are compared on those 6 classes.
ENVIRONMENT: Python 3.13.18, torch 2.14.1+cu130, ultralytics 8.4.246, GPU Tesla T4
LIBRARIES: see requirements.txt
REPRODUCE: open the notebook in Colab (T4 GPU), Runtime > Run all. Or locally:
  python prepare_data.py --train_dir ... --val_dir ... --test_dir ...
  python train.py ; python evaluate.py ; python visualize.py ; python demo.py --source 0 --show
