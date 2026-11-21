# Failure Detection - Why and How

*Written by Siddesh. Last updated 21 November 2026.*

This page explains the failure detection side feature I'm working on: what I'm trying to do, why the printers' own AI isn't enough, how my detector works, why I picked the model I did, and how I'm going to test it. Every claim has a source, listed at the bottom.

## 1. What I expect

Our main project is about scheduling the 3D printers so they use energy well. Spotting failed prints is a side feature I'm adding to help with that.

When a print fails and nobody notices, the printer keeps running. It wastes electricity and time on a part that will go in the bin, and the schedule still thinks the job will finish. If I can catch the failure early, we save that energy, and the scheduler (I-EPOS) can move the remaining jobs around straight away. I'm measuring the energy in Wh with the Shelly smart plugs.

Other work backs this up. Leenheer (2025) says spaghetti failures are "mostly unrecoverable, resulting in wasted time and materials". Erokhin et al. (2023) list the common FDM print defects, what causes them and how to prevent them.

## 2. The failures I'm looking for

I'm testing three kinds of failure on our two filament printers, the K2 Plus and the K1:

- **First-layer failure:** the first layer doesn't stick to the bed, or comes out messy.
- **Detachment:** the part comes loose from the bed or falls over partway through.
- **Spaghetti:** the printer keeps pushing out plastic into the air and it ends up as a tangled mess.

Detachment usually turns into spaghetti. Leenheer (2025) made spaghetti on purpose by printing a part designed to fall over. Spaghetti is also one of the easiest failures for a camera model to spot. Sani et al. (2026) found it "generally easier to detect", and the other studies (Hany and Elashry, 2026; Sani et al., 2025) agree.

I'm leaving out stringing (thin hairs of plastic between parts). Every study found it the hardest to detect, because the threads are only 1 to 3 pixels wide in the image (Sani et al., 2025). Problems that don't show up on camera, like running out of filament, a printer error or a print that stops moving, are already caught by our logger, which reads the printer's status directly. The resin printers are handled separately.

## 3. Why the printers' own AI isn't enough

Both printers already have Creality's AI failure detection. The K2 Plus has it built in, and on 19 November we added Creality's AI camera to the K1, which is meant to spot spaghetti and loose parts and pause the printer (Alpha3D Lab, no date).

Creality itself says not to rely on it alone. Its own help page says the AI "cannot achieve 100% accuracy" and that it's switched off by default (Creality, no date). In our lab on 19 November, the K2's AI caught only 1 out of 3 failures. Users online report the same thing; one K1 Max owner wrote that "it doesn't detect spaghetti messes" (Creality Forum, no date).

The bigger problem is that Creality's AI is a closed box. I can't see how it works, measure how accurate it is, change its settings or teach it our own failures. Leenheer (2025) had the same problem with another brand's closed detector. It also only sends alerts to Creality's app, so our scheduler and energy logger never hear about the failure.

The main free alternative, Obico, isn't good enough either. It uses a much older model, and Leenheer (2025) found it scored 39.8% against 62.7% for a modern model, and stopped prints by mistake more often than it caught real failures.

So my point isn't that Creality's AI is bad. It's that I can't measure it or connect it to our system, and it missed 2 of 3 failures in our test. I'm still including both printers' AI in my testing, so the comparison is fair.

## 4. How my detector works

Here's the whole process, step by step:

1. A Raspberry Pi 5 (a small, cheap computer) watches the live camera feed from both printers. I'm using the live feed because the K2's timelapse only takes one photo per layer, which is too slow (Creality, no date).
2. About once a second, the Pi runs a detection model (YOLO) on the latest frame from each printer.
3. If it sees a failure for about 3 seconds in a row, the Pi pauses the print through Moonraker, the printer's control software.
4. A person checks and confirms whether the print really failed.
5. A confirmed failure is sent to the scheduler (I-EPOS), which re-plans the remaining jobs.
6. The Shelly plugs record the energy, so we can show how much we saved.

I'm not building this from nothing. Zárate (2026) already built a spaghetti detector on a Raspberry Pi using the same model. I'm reusing his method (and crediting him), including the 3-second rule and his settings. His version only sends a warning; mine also pauses the printer.

The Pi is fast enough. Sani et al. (2025) ran the same model on a Pi 5 at about 57 frames per second when it was saved in a Pi-friendly format called NCNN. I only need about one frame per second per printer, so there's plenty of spare capacity and no extra AI hardware is needed. The Pi also uses little power: about 4–5 W at rest (Raspberry Pi Ltd, no date) and about 11 W when working hard (bret.dk, no date). I'll check the real figure with a Shelly plug.

Why wait 3 seconds, and why have a person confirm? Leenheer (2025) showed that waiting for a few detections in a row before stopping cuts down on false alarms. A person confirms because no detector is perfect. Even the best models in these studies still raised some false alarms, often caused by lighting, shiny filament or the camera shaking (Leenheer, 2025; Sani et al., 2025).

## 5. Why I chose YOLO11n

YOLO is a family of models that find and box objects in an image. It's the usual choice for spotting print failures: Hany and Elashry (2026) call it "the dominant choice", because it's fast and runs on small devices (Sani et al., 2026). YOLO11n is the smallest ("nano") version of YOLO11.

I picked it because it's light and quick, not because it's far more accurate than older versions. Sani et al. (2026) found it just as accurate as the older YOLOv5n while doing less work per image. Hany and Elashry (2026) found it as accurate as YOLOv8n, but smaller, faster on a normal processor and better at coping with blurry or grainy camera images. Studies in other areas show the same pattern: newer versions are about as good or slightly better (the Chroma-YOLO and casting studies), and occasionally an older one edges ahead (Wang et al., 2026).

Here are the main numbers side by side. mAP is the usual accuracy score for these models (higher is better, out of 1 or 100%). GFLOPs is how much work the model does per image (lower is lighter).

- **YOLO11n vs older YOLOv5n** (Sani et al., 2026): accuracy 0.510 vs 0.509 mAP, basically the same. But YOLO11n does 6.4 GFLOPs of work per image against 7.1 for YOLOv5n, about 10% less.
- **YOLO11n vs YOLOv8n** (Hany and Elashry, 2026): accuracy 0.771 vs 0.772 mAP, again basically the same. But YOLO11n has 2.6 million parameters against 3.0 million (14% smaller), a 10.6 MB file against 12.3 MB, and runs in 48 ms per image on a normal processor against 53 ms.
- **Coping with a bad camera** (Hany and Elashry, 2026): when the test images were blurred or made grainy, YOLO11n lost the least accuracy of the four models tested, dropping 28.8% on average against 31.4% for YOLOv8n.
- **Spotting spaghetti specifically**: about 0.82 for YOLO11n in Hany and Elashry (2026), and about 87% in Sani et al. (2025). Stringing, which I'm leaving out, only scored about 0.45–0.48.
- **YOLO11 vs the free Obico detector** (Leenheer, 2025): an overall score (F1) of 62.7% against 39.8%. On black filament it was 76.8% against 56.8%, and on a set of photos neither model had seen before it was 49.2% against 31.7%.
- **On the Raspberry Pi 5** (Sani et al., 2025): YOLO11n ran at about 57 frames per second (18 ms per frame) in the NCNN format, against about 1.5 frames per second (671 ms) in its default format. That's why the NCNN format matters.
- **Training cost** (Hany and Elashry, 2026): one full training run of YOLO11n took 92.9 minutes on one GPU.

It also beats the newest released model, YOLO26, at this small size. Çarkılı Yavuz (2026) found YOLO11n more accurate than YOLO26n on all three datasets tested (by 2.5 points of mAP on average), and faster too (0.6 ms against 0.8 ms per image on their test machine). The author recommends YOLO11 for small devices like ours.

I'm not training the model from scratch, which is the sustainability side. I start from a model that has already learned general images, fine-tune it on a free public set of 5,793 print-failure photos (wangdada, 2025), and finally on a small amount of footage from our own lab. Every study I'm using does this. It works better with little data (Sani et al., 2025; Leenheer, 2025) and costs very little: one full training run took about 1.5 hours on one GPU (Hany and Elashry, 2026), roughly 0.11 kWh. Schwartz et al. (2020) argue that AI work should report its energy cost, not just its accuracy, so I'll report training time, Pi power and energy saved, which fits our project's energy theme.

My settings also come from these papers:

- Only flag a failure when the model is fairly confident (a confidence threshold around 0.25–0.27) (Zárate, 2026; Leenheer, 2025).
- Add blur and noise to the training photos so the model copes with a poor camera (Hany and Elashry, 2026).
- Include black filament in training, since dark plastic is harder to see (Leenheer, 2025).
- Keep all frames from one print together when splitting the data, so the test is fair (Leenheer, 2025).
- Save the model in the NCNN format for the Pi (Zárate, 2026; Sani et al., 2025).

## 6. How I'm testing it

I'll record the live camera feed during about 15–20 prints that fail and 15–20 that print normally. Then I'll run three detectors on the same recordings: the K2's built-in AI, the K1's AI camera and my YOLO11n. For each one I'll count:

- how many real failures it catches,
- how many times it stops a print by mistake,
- how long it takes to stop a failed print,
- how much energy is wasted or saved (in Wh, from the Shelly plugs).

For my detector I'll also measure how fast the Pi runs, how much power it uses and how hot it gets. Every result will have a margin of error (confidence interval), so the numbers can be trusted.

## 7. What's new about this

Spotting print failures with a camera isn't new. Brion and Pattinson (2022) built a system that spots errors and adjusts print settings to fix them. Sani et al. (2025) ran a detector on a Raspberry Pi 5, but only tested the "pause" step on recorded video, not on a real print, and didn't measure power. They list automatic pausing on Klipper printers as future work. Zárate (2026) only sends a warning.

My system does the next step. It pauses real prints live on our Klipper printers, with a person confirming. I'm testing those stops on real prints in our lab, measuring the energy saved, and sending each failure to the scheduler so the plan adapts. The detector itself is borrowed and credited, which keeps it a side feature that supports our main scheduling work.

## 8. Next steps

- On the K1's screen, turn on AI detection and "pause on fault" (Settings, Camera, AI), and check it still works with Moonraker installed.
- Ask Zhuolun or Abhinav before changing printer settings or making prints fail on purpose.
- Set up the Pi, record footage and train YOLO11n.
- Measure the Pi's speed and power, then run the full comparison.

## References

- Alpha3D Lab. no date. *Creality AI camera for K1/K1 Max.* [Online]. [Accessed 21 November 2026]. Available from: https://alpha3dlab.com/products/ai-camera-k1-k1_max
- bret.dk. no date. *How to power the Raspberry Pi 5: a complete guide.* [Online]. [Accessed 21 November 2026]. Available from: https://bret.dk/how-to-power-the-raspberry-pi-5-a-complete-guide
- Brion, D.A.J. and Pattinson, S.W. 2022. Generalisable 3D printing error detection and correction via multi-head neural networks. *Nature Communications*. 13, article no: 4654 [no pagination]. Available from: https://doi.org/10.1038/s41467-022-31985-y
- Çarkılı Yavuz, B. 2026. Scale-dependent performance analysis of YOLO26 and YOLOv11 for PPE detection. *Electronics*. 15(6), article no: 1146 [no pagination]. Available from: https://doi.org/10.3390/electronics15061146
- Comparative analysis of YOLO architectures for automated casting defect detection in industrial quality control. 2026. [Online]. Available from: https://link.springer.com/article/10.1007/s44245-026-00308-6
- Creality. no date. *K1 series AI feature description.* [Online]. [Accessed 21 November 2026]. Available from: https://wiki.creality.com/en/k1-flagship-series/k1-max/quick-start-guide/ai-feature-description
- Creality Forum. no date. *AI – anything but intelligent.* [Online]. [Accessed 21 November 2026]. Available from: https://forum.creality.com/t/ai-anything-but-intelligent/3970
- Enhanced Chroma-YOLO framework for effective defect detection and fatigue life prediction in 3D-printed polylactic acid. 2025. *Materials*. 18. Available from: https://doi.org/10.3390/ma18225159
- Erokhin, K.S., Naumov, S.A. and Ananikov, V.P. 2023. Analysis, classification and remediation of defects in material extrusion 3D printing. *Russian Chemical Reviews*. 92(11), article no: RCR5103 [no pagination]. Available from: https://doi.org/10.59761/RCR5103
- Hany, H. and Elashry, A. 2026. Comparative benchmarking of the small and nano versions YOLOv8 and YOLOv11 for FDM 3D printing fault detection. *Scientific Reports*. 16, article no: 35764 [no pagination]. Available from: https://doi.org/10.1038/s41598-026-73375-0
- Leenheer, B. 2025. *Improved low-contrast spaghetti defect detection for FDM printers.* MSc thesis, University of Twente.
- Raspberry Pi Ltd. no date. *Use-case-specific thermal performance of Raspberry Pi SBCs.* [Online]. [Accessed 21 November 2026]. Available from: https://pip-assets.raspberrypi.com/categories/685-app-notes-guides-whitepapers/documents/RP-010139-WP-1-Use-case-specific%20thermal%20performance%20of%20Raspberry%20Pi%20SBCs.pdf
- Sani, A.R., Kouzani, A.Z. and Zolfagharian, A. 2025. Real-time defect monitoring in material extrusion 3D printing using optimized YOLO models. *Progress in Additive Manufacturing*. 11, pp.1115-1137. Available from: https://doi.org/10.1007/s40964-025-01401-0
- Sani, A.R., Zolfagharian, A. and Kouzani, A.Z. 2026. Automated defects detection in extrusion 3D printing using YOLO models. *Journal of Intelligent Manufacturing*. 37, pp.351-371. Available from: https://doi.org/10.1007/s10845-024-02543-8
- Schwartz, R., Dodge, J., Smith, N.A. and Etzioni, O. 2020. Green AI. *Communications of the ACM*. 63(12), pp.54-63. Available from: https://doi.org/10.1145/3381831
- wangdada. 2025. *3D printing failure detection.* [Dataset]. Roboflow Universe. CC BY 4.0. Available from: https://universe.roboflow.com/wangdada/3d-printing-failure-detection-wwufu
- Wang, X., Yan, C. and Li, X. 2026. Comparative evaluation of YOLO and RT-DETR models for real-time defect detection in wood-based 3D printing. *Scientific Reports*. Available from: https://www.nature.com/articles/s41598-026-41855-y
- Zárate, R. 2026. *Week 16: wildcard – computer vision for 3D print failure detection.* Fab Academy, Puebla. [Online]. [Accessed 21 November 2026]. Available from: https://fabacademy.org/2026/labs/puebla/students/rodrigo-zarate/assignments/week16.html

**Related:** [[Raspberry Pi Setup]]