# HopeLens — AI First-Aid Smart Glasses for Humanitarian Crisis

AR smart glasses that detect and classify burn injuries **in real time, fully offline, hands-free** — built for humanitarian crisis zones where medical infrastructure, trained responders, and network connectivity are all scarce.

📄 **Published:** [*HopeLens: AI-Powered First-Aid Technology for Humanitarian Crisis*](https://link.springer.com/chapter/10.1007/978-3-032-29653-5_15) — in *Universal Access in Human-Computer Interaction* (HCI International), Springer **Lecture Notes in Computer Science**, 2026, pp. 243–256. DOI: `10.1007/978-3-032-29653-5_15`

🏆 **1st Place + Exceptional Innovation Award** — King Salman Humanitarian Aid & Relief Centre × Alfaisal University Hackathon (2025) · Featured at the **UNDP Human Capital Initiative Dialogue**.

## The system

```
Vuzix Blade AR glasses (live video)
   → YOLOv7 burn detection & severity classification (1st / 2nd / 3rd degree)
   → ONNX conversion → TensorRT hardware acceleration
   → AR overlay: bounding boxes + triage cues in the responder's line of sight
   — everything on-device. No internet. No external computing.
```

The architectural bet is **disconnected-first**: in a disaster zone, connectivity is the first thing to fail, so inference is decoupled from remote servers entirely. On-device processing also makes the system **private by design** — sensitive medical imagery never leaves the glasses' air-gapped chipset.

Detection builds on the MIT-licensed open-source YOLOv7 burn model by [Michael-OvO](https://github.com/Michael-OvO/Skin-Burn-Detection-Classification) (pretrained weights, ~2,500 images from MedPix/DermNet NZ); our contribution is the wearable, edge-optimized AR system around it — model compression, real-time overlay synchronization, and the hands-free triage interface.

## Performance

Repository-reported baseline metrics (honestly attributed in the paper — we did not re-benchmark on a statistically strong sample):

| Metric | Value |
|---|---|
| Precision, 1st-degree burns | 91.2% (recall 89.5%) |
| Precision, 2nd-degree burns | 88.7% (recall 90.2%) |
| Overall mAP@0.5 | ~72% |
| Inference latency target | < 50 ms |

![Training and validation curves](figures/training-validation-curves.png)

## Ethics, stated plainly

The paper devotes real space to limitations, because a triage tool that overclaims is dangerous:

- **Skin-tone bias**: public burn datasets underrepresent darker skin (Fitzpatrick IV–VI) — precisely the populations in regions where this technology is most needed. Fairness-aware training and synthetic augmentation are named priorities.
- **Assistive, not diagnostic**: outputs are triage signals; low-confidence cases prompt the responder rather than asserting certainty.
- **Unverified in degraded conditions** (smoke, dust, poor light) and constrained by AR hardware thermals — stated, not hidden.

## Team

Baraa Helal, Abdulrahman Raed, Lubaba Raed, Lina Alnasi, Wahaj Saidam, **Rasha Alqahtani**, Ahmad Fares Mzayek — Alfaisal University (Medicine, Engineering) × Prince Sultan University (CCIS). With thanks to the Office of Research and Innovation and the AI Center at Alfaisal University.
