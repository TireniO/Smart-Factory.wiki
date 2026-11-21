# Raspberry Pi - Setup and Failure Detection

*Written by Siddesh. Last updated 21 November 2026.*

This page explains what the Raspberry Pi is for, what hardware we're using, how I'm setting it up, and how the failure detector will run on it. For why we're doing failure detection at all, and the research behind it, see the [[Failure Detection]] page.

Everything on this page is tentative for now. It's my current plan based on the research, but once we actually have the Pi in hand and can test things properly, I'll adjust the setup, steps and timings to match what works.

## 1. What the Pi is for

The Pi is a small, cheap computer that sits next to the printers on the same network. It has three jobs:

- **Running our loggers.** Right now the loggers run on the printers themselves, and the SL1S logger even runs on the K2. Moving them all to the Pi takes load off the printers and puts all our data in one place.
- **Being a control point.** It's the one machine that can talk to every printer and Shelly plug.
- **Running the failure detector.** It watches the printers' cameras, spots failed prints and pauses them.

Putting all three on one machine is simpler than spreading them across the printers, and it means nothing depends on one printer being switched on. This was Abhinav's idea.

## 2. The hardware

We're using the **Raspberry Pi 5 Starter Kit (8GB)** from The Pi Hut. It includes:

- **Raspberry Pi 5, 8GB.** The same board Sani et al. (2025) used to run the same model on two cameras at about 57 frames per second. We only need about one frame per second per printer, so it has lots of spare power.
- **Official case with a fan.** The Pi will run all day, and the fan stops it slowing down when it gets warm.
- **Official power supply.** Cheaper ones can cause random crashes on a Pi 5, so the official one is worth having.
- **64GB microSD card with Raspberry Pi OS.** This is the Pi's storage.
- **Micro-HDMI cable.** Only needed if we plug in a screen for the first setup. After that we use it from our laptops.

We don't need an AI HAT (extra AI hardware) or extra cameras. The detector uses the cameras already built into the printers.

One thing to keep in mind: our loggers write data every second, all day, and SD cards can wear out with that much writing. The SD card is fine to start with. If it becomes a problem, we can add a small SSD later.

## 3. Connecting it to the network

The Pi joins the same router as the printers. Like the printers, it should always have the same IP address, so the scripts always know where to find it. I'll reserve one in the router settings (for example 192.168.1.10, to be confirmed).

The other addresses on the network:

- K2 Plus: 192.168.1.3
- K1: 192.168.1.4
- SL1S: 192.168.1.8
- Shelly plug (K2): 192.168.1.9

We'll log in to the Pi from our laptops over SSH, the same way we did with the printers. You need to be on the printer router's Wi-Fi, not eduroam.

Passwords for the Pi and printers are never put on the wiki, GitHub or the group chat. Ask me directly if you need them.

## 4. First-time setup

These are the steps I'll follow when the Pi arrives:

1. Plug it in with a screen, keyboard and the HDMI cable, or set it up headless using Raspberry Pi Imager on a laptop.
2. Set the username, Wi-Fi and time zone (Europe/London), and turn on SSH.
3. Update everything: `sudo apt update && sudo apt full-upgrade`.
4. Check the clock is syncing automatically: `timedatectl`. This matters because the Pi's logs need to line up with the printers and Shelly plugs.
5. Reserve the Pi's IP address in the router.
6. Test that I can SSH in from my laptop and reach each printer from the Pi, for example `curl http://192.168.1.3:7125/printer/info` for the K2.

## 5. Moving the loggers onto the Pi

The loggers I've already built (K2, K1, SL1S and the Shelly readings) will run on the Pi instead of on the printers. Each one will be set up as a background service, which means:

- it starts automatically when the Pi turns on,
- it restarts by itself if it crashes,
- all the CSV files are saved in one folder on the Pi.

This also means the SL1S logger no longer depends on the K2. The loggers only read data from the printers. They never control anything.

## 6. How the failure detector works

Here's how my detector works, step by step:

1. It reads the live camera feed from each printer. The K2's feed is at `http://192.168.1.3:4408/webcam/?action=stream`. The K1's address will be confirmed once its AI camera is set up.
2. About once a second, it grabs the latest frame from each printer and runs the YOLO11n model on it. The model looks for spaghetti and parts coming loose.
3. If it sees a failure for about 3 seconds in a row, it pauses that print through Moonraker, the printer's control software. This is a single command from the Pi to the printer.
4. It logs the failure with the time, printer, job name and a snapshot of the frame.
5. I (or whoever is in the lab) check the printer and confirm whether it really failed. If it was a false alarm, we resume the print.
6. A confirmed failure is passed on as an event for the scheduler (I-EPOS), so it can re-plan the remaining jobs.
7. The Shelly plug data shows how much energy the print used up to the pause, so we can work out the energy saved.

The design is based on Zárate (2026), who built a spaghetti detector on a Raspberry Pi with the same model. I'm reusing his method and settings, with credit. His version only sends a warning; mine also pauses the printer. The settings and the reasons behind them (the 3-second rule, confidence threshold and so on) are explained on the Failure Detection page.

The detector will also have a **replay mode**. Instead of the live feed, it can run on recorded videos. That way we can test it on the same footage over and over, without having to fail real prints each time.

## 7. Training the model

I don't train the model on the Pi. I do that on Google Colab, which gives free access to a GPU. The steps are:

1. Start from the standard YOLO11n model, which has already learned general images.
2. Fine-tune it on the free public print-failure dataset (5,793 images) (wangdada, 2025).
3. Fine-tune it again on a small amount of footage from our own lab, including black filament.
4. Save it in the NCNN format, which runs much faster on the Pi. Sani et al. (2025) measured about 57 frames per second in NCNN against about 1.5 in the default format.
5. Copy the saved model onto the Pi.

One full training run takes about 1.5 hours (Hany and Elashry, 2026), so this is quick and cheap. When we collect more footage, we just retrain from the last version rather than starting again.

## 8. Testing it

I'll test in this order:

1. **Pause test.** Run the detector on a normal print and send a pause by hand, to check the Pi can pause and resume each printer properly.
2. **Recording.** Record the live feed during about 15–20 failed prints and 15–20 normal ones. Short test prints that are designed to fail keep this quick.
3. **Comparison.** Run three detectors on the same recordings: the K2's built-in AI, the K1's AI camera and our YOLO11n. For each, count how many failures it catches, how many false alarms it raises and how quickly it stops the print.
4. **Pi performance.** Measure how fast the Pi runs the model, how much power it uses (by plugging it into a Shelly plug) and how hot it gets during a long print.

## 9. Safety rules

- The loggers only read data. They never send commands to the printers.
- Only my detector can pause a print, and one of us always confirms before anything else happens.
- Never use emergency stop, firmware restart or "Save Config & Restart" from the Pi.
- Never edit the printers' AI settings file.
- Ask Zhuolun or Abhinav before pausing printers or making prints fail on purpose.
- No passwords, keys or private links on the wiki, GitHub or group chat.

## 10. Status and next steps

**Done:**
- The overall design.
- The research behind it (see the Failure Detection page).
- The hardware choice.
- Working loggers for the K2, K1 and SL1S.

**Waiting on the Pi arriving:**
- First-time setup.
- Moving the loggers onto the Pi.
- The pause test.

**Being written now:**
- The detector script, based on Zárate's, with Moonraker pausing and replay mode.
- The Colab training notebook.

**Then:**
- Record footage and train the model.
- Run the comparison.
- Measure the Pi's performance.

As mentioned at the top, all of this is tentative. Once the Pi arrives, I'll plan the next steps properly and update this page.

If you're helping with any of these, please put your name beside the task in the 18th November meeting minutes.

## References

- Hany, H. and Elashry, A. 2026. Comparative benchmarking of the small and nano versions YOLOv8 and YOLOv11 for FDM 3D printing fault detection. *Scientific Reports*. 16, article no: 35764 [no pagination]. Available from: https://doi.org/10.1038/s41598-026-73375-0
- Sani, A.R., Kouzani, A.Z. and Zolfagharian, A. 2025. Real-time defect monitoring in material extrusion 3D printing using optimized YOLO models. *Progress in Additive Manufacturing*. 11, pp.1115-1137. Available from: https://doi.org/10.1007/s40964-025-01401-0
- The Pi Hut. no date. *Raspberry Pi 5 Starter Kit.* [Online]. [Accessed 21 November 2026]. Available from: https://thepihut.com
- wangdada. 2025. *3D printing failure detection.* [Dataset]. Roboflow Universe. CC BY 4.0. Available from: https://universe.roboflow.com/wangdada/3d-printing-failure-detection-wwufu
- Zárate, R. 2026. *Week 16: wildcard – computer vision for 3D print failure detection.* Fab Academy, Puebla. [Online]. [Accessed 21 November 2026]. Available from: https://fabacademy.org/2026/labs/puebla/students/rodrigo-zarate/assignments/week16.html

**Related:** [[Failure Detection]]