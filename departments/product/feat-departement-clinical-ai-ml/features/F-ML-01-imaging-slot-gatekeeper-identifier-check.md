---
tags: [feat-departement-clinical-ai-ml, feature]
---

# F-ML-01 · `imaging` + `clinical_pictures` + quality gate + identifier check

**Department:** [[Clinical AI - ML]]. **Feature `feat-departement-clinical-ai-ml`.** `[[01-decisions]]` §4 and §5.

**Scope:** `imaging` is real chest X-rays. `clinical_pictures` is real clinical photographs. `image_quality_gate` sends a bad image to `NEEDS_REUPLOAD`. `burned_in_id_check` is S1-15. `NEG-05`: a chest X-ray is accepted input. Train on the real images, then report calibration, Grad-CAM, ONNX, and a patient/source/cluster split with a leakage log before any metric. TorchXRayVision DenseNet121 is the chest starting checkpoint. Brain MRI and bone stretch are not v1.

**Labels:** `ml-vision`. **Sprints:** S1. **Tickets** `S{sprint}-{nn}` `docs/sprints/` + `tickets/`.

**DoR/DoD** `[[01-decisions]]` §9, `[[QA DevOps Docs]]`. Real clinical data is in scope. **Scrums** `scrums/`.
