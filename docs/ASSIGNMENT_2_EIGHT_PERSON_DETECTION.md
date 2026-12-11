# Assignment 2: Eight-Person Detection and Tracking

**Institution:** Pentecost University, Faculty of Engineering Science and Computing  
**Course:** Artificial Intelligence for Robotics  
**Level:** BEng L400  
**Duration:** 2 weeks  
**Lecturer:** Dr. Yao Yeboah  
**Submission deadline stated in the assignment:** Tuesday, 8 December 2026, 11:59 p.m.

## 1. Objective

Develop a computer-vision system that detects and tracks eight specified people in video. The lecturer provides one video for each target person. Annotate the supplied videos, train a detector to recognise the eight identities, and use detections to maintain each person's identity over time. The trained detection and tracking components will be reused in Assignment 3.

## 2. Learning outcomes

- Prepare and annotate video data for an eight-class person-detection task.
- Train and configure a detector to identify the eight specified people.
- Associate detections across video frames and maintain consistent person tracks.
- Evaluate detection and tracking performance using appropriate metrics and examples.
- Package a reproducible model and tracking pipeline for later use.

## 3. Assignment tasks

### Part A — Video preparation and detection

1. Inspect all eight supplied videos and record duration, frame rate, and other relevant properties.
2. Annotate visible target people with bounding boxes and one consistent identity label per person. Use the identifiers supplied by the lecturer in the class map.
3. Create training, validation, and test splits from each video using contiguous, non-overlapping segments (approximately 70%, 15%, and 15%). Keep adjacent or near-duplicate frames in the same split to reduce data leakage.
4. Train an object detector with eight target identity classes. State the model, training settings, preprocessing, and augmentation used.

### Part B — Tracking

5. Use detector outputs to track the eight people across frames. Each track should retain the correct target identity and a persistent track ID.
6. Describe how detections are associated between frames and how the system handles missed detections, brief occlusion, and a person leaving and re-entering the scene.
7. Show tracked examples for all eight identities, including at least one failure case. Discuss identity switches, missed tracks, and false tracks.

### Part C — Separate video test

At the end of the two-week training period, the lecturer will provide a separate, unseen video. Run the completed detector and tracker on this video. Do not use it to train the model or tune settings. Include resulting detections and tracks in the demonstration and briefly discuss generalisation to this new video.

## 4. Deliverables and marks

| Deliverable | Required content | Weight |
|---|---|---:|
| Code and model | Training and inference code, trained weights, eight-class map, configuration, and README with run instructions | 35% |
| Technical report | Annotation and split, model and training, detection/tracking metrics, results on supplied videos, limitations, and separate-video test when provided | 35% |
| Demonstration | Short video or in-class demonstration showing detection and persistent tracking for all eight people; include separate test video when provided | 20% |
| Reproducibility and presentation | Organised files, clear setup instructions, readable figures/tables, and well-structured submission | 10% |

## 5. Evaluation criteria

- Annotation quality, identity consistency, and leakage-aware data split — 15%.
- Detector implementation, training choices, and per-identity detection results — 25%.
- Tracking quality, persistent identity, and handling of missed detections/occlusion — 20%.
- Evaluation and interpretation, including detection precision, recall, mAP@0.5, tracking IDF1, and identity switches — 20%.
- Reproducible code, model package, report, and demonstration — 20%.

## 6. Tools and environment

Use Python with an appropriate computer-vision and deep-learning framework, for example OpenCV and PyTorch. A detector and tracking method covered in class may be used, or another suitable approach may be justified. Record software versions and dependencies in the README.

## 7. Submission guidelines

Submit one compressed folder containing the report, code, model weights, configuration, class map, and demonstration. Name the report:

`Surname_Name_StudentCode_Assignment2.pdf`

Include your name and student ID in the report and README. Do not include lecturer-provided source videos unless requested.

The separate test video will be provided after the two-week training period. Keep the submission ready to run on it; submit the test output and a short generalisation note through the course submission channel when the video is provided.

## 8. Connection to Assignment 3

Keep the trained detector, tracker, class map, and inference instructions organised so the detection and tracking system can be reused in Assignment 3.

---

**Source note:** This Markdown file is a written project brief based on the lecturer's two-page Assignment 2 handout. Keep the original handout separately if an exact copy is required.
