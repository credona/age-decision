# Research and references

Age Decision evaluates model and system behavior separately from software correctness. Research is continuous, before, during and after the pilot; it is not tied to a dedicated software release.

## Models and related work

| Area | References and scope |
|---|---|
| Face detection | [YuNet / OpenCV Zoo](https://github.com/opencv/opencv_zoo/tree/main/models/face_detection_yunet) — face localization, not identity recognition. |
| Age estimation | Core uses ONNX inference. See its versioned model metadata for exact model identity; [MobileNetV2](https://arxiv.org/abs/1801.04381) is a related architecture reference, not evidence of the deployed model's training corpus. |
| Presentation attack detection | AntiSpoof uses MiniFASNet-style inference and image heuristics. See the component model documentation; [face anti-spoofing survey](https://arxiv.org/abs/2106.14948) and [CelebA-Spoof](https://arxiv.org/abs/2007.12342) are field references. |

These references are not proof of training-data independence, dataset access, usage permission or measured Age Decision performance.

## Evidence and limits

The v2.6.0 software provides evaluation and calibration capabilities. Experimental results are retained in the private Benchmark pending publication-rights review. No independent scientific validation, measured fairness, robustness, stability, PAD accuracy or production performance is claimed in this documentation. Drift preparation is not production monitoring.

Image quality, lighting, sensors, compression, pose, occlusion, demographic representation, label uncertainty, distribution shift and attacks can affect outcomes. Still-image PAD cannot establish resistance to all physical presentation attacks or digital injection and replay.

The [benchmark methodology](benchmarks/README.md) describes the evaluation programme. Model and dataset licensing remains separate from the project's software license.
