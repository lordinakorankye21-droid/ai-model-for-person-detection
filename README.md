# AI Model for Person Detection

This repository is being used for **Pentecost University — Artificial Intelligence for Robotics, Assignment 2: Eight-Person Detection and Tracking**.

## Assignment brief

See [Assignment 2: Eight-Person Detection and Tracking](docs/ASSIGNMENT_2_EIGHT_PERSON_DETECTION.md) for the task objective, required workflow, deliverables, marking criteria, and submission instructions.

## Project objective

Build a computer-vision pipeline that detects eight lecturer-specified people in video and tracks each person while maintaining a consistent identity.

## Planned workflow

1. Inspect the eight supplied videos and record their properties.
2. Extract frames and annotate each target with bounding boxes and the lecturer-provided identity labels.
3. Split each video into contiguous, non-overlapping training (about 70%), validation (15%), and test (15%) segments to reduce data leakage.
4. Train an eight-class detector and document its configuration and preprocessing.
5. Connect detections to a tracker with persistent track IDs.
6. Evaluate detection and tracking, including precision, recall, mAP@0.5, IDF1, and identity switches.
7. Demonstrate results on the supplied videos and, when provided, the separate unseen lecturer test video.

## Suggested repository structure

```text
.
├── README.md
├── docs/
│   └── ASSIGNMENT_2_EIGHT_PERSON_DETECTION.md
├── data/
│   ├── raw/              # Keep lecturer videos out of Git unless requested
│   ├── images/
│   └── labels/
├── configs/
│   └── classes.txt
├── src/
│   ├── prepare_data.py
│   ├── train.py
│   ├── detect.py
│   └── track.py
├── weights/              # Add trained weights when available
├── outputs/
│   ├── figures/
│   └── demonstrations/
└── requirements.txt
```

The structure above is a suggested organisation; files should be added as the implementation is developed.

## Current status

- [x] Assignment brief added.
- [ ] Receive and inspect all eight lecturer-provided videos.
- [ ] Confirm the eight official identity labels/class map.
- [ ] Annotate frames and create leakage-aware data splits.
- [ ] Train and evaluate the detector.
- [ ] Implement and evaluate tracking.
- [ ] Prepare demonstration and technical report.
- [ ] Test on the separate unseen video when supplied.

## Important

Do not use the separate unseen test video for training or tuning. Do not commit lecturer-provided source videos unless requested. Record software versions, dependencies, training settings, and reproducible run instructions before submission.
