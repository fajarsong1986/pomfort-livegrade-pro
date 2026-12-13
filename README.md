<h1 align="center">Pomfort Livegrade Pro - Live Color Grading and Look Management for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-166534?style=flat&labelColor=1f2328" alt="Release 2026"></p>

<p align="center"><i>Pomfort Livegrade Pro - live grading, LUT box control, CDL workflow, look management</i></p>

<p align="center"><img src="./assets/cover.png" alt="Pomfort Livegrade Pro on Windows, reference page banner" width="100%"></p>

<h2 align="center">Windows Install Guide</h2>

<p align="center">
  <a href="https://fajarsong1986.github.io/pomfort-livegrade-pro/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Pomfort Livegrade Pro

Pomfort Livegrade Pro is a live color grading and look management application for film and television sets, developed by Pomfort. It applies real-time grades to camera signals, drives LUT boxes, and manages CDL-based looks across a production.

## Requirements

| Spec | Minimum | Recommended |
| --- | --- | --- |
| OS | Windows 10 64-bit (version 1909) | Windows 11 64-bit |
| CPU | Intel Core i5 quad-core | Intel Core i7 or AMD Ryzen 7, 8 cores |
| RAM | 8 GB | 16 GB or more |
| GPU | DirectX 11 capable, 2 GB VRAM | Discrete GPU, 4 GB VRAM or more |
| Storage | 20 GB free SSD space | NVMe SSD for grade and still storage |
| Capture hardware | Blackmagic DeckLink or AJA capture card | DeckLink 4K or AJA Corvid with SDI loop |

## Recipes

### Recipe 1: Grade a live camera signal
​
Apply a look to an incoming camera feed and see it on the set monitor.

1. Open the Slot view and click the empty slot, then choose the connected capture device.
2. Set the input signal format in the Slot settings so the feed locks.
3. Use the Primary wheels to adjust lift, gamma, and gain on the live image.
4. Add a secondary by drawing a mask on the viewer and refining the key.
​
**Gotcha:** The capture device must be locked to a genlocked reference, or the slot shows a rolling or black frame.

### Recipe 2: Drive a LUT box from Livegrade Pro

Send the graded look out to a hardware LUT box feeding a director's monitor.

1. Open Preferences and go to the Devices tab, then add a LUT box connection.
2. Select the serial port or network address for the box and confirm it is detected.
3. In the Slot, pick the LUT box as the output target for the grade.
4. Verify the look on the box's monitor and confirm the LUT is loaded.

**Gotcha:** Some LUT boxes need the correct LUT size selected (17x17x17 or 33x33x33) before they accept an upload, otherwise the upload silently fails.
​
### Recipe 3: Export a CDL for the dailies pipeline

Write the grade out as a CDL file so editorial and dailies match the set look.

1. Select the slot or clip whose grade you want to export.
2. Open the context menu and choose Export CDL.
3. Pick the .cdl or .ccc file type and the target folder.
4. Set the slope, offset, and power naming to match the post house convention.

**Gotcha:** A CDL cannot carry shapes, keys, or curves, so those parts of the grade will not survive the export.

### Recipe 4: Load a 3D LUT as a base look

Start a grade from a show LUT supplied by the colorist.

1. Open the LUT library in the Slot and click the import button.
2. Choose the .cube or .3dl file from disk and confirm the import.
3. Drag the imported LUT onto the slot to apply it as the base look.
4. Grade on top of the LUT and keep the LUT fixed in the chain.

**Gotcha:** The LUT is applied after the grade in some chain orders, so check the node or chain view if the image looks double-corrected.

### Recipe 5: Capture and compare stills
​
Grab reference frames from multiple cameras and compare looks side by side.

1. Click the still capture button in the viewer to store the current frame.
2. Switch to another slot and capture its frame the same way.
3. Open the Gallery and select two stills to view them side by side.
4. Rename the stills so the camera label and take number stay clear.

**Gotcha:** Stills are stored inside the project, so exporting them requires a separate export step before archiving the project.

### Recipe 6: Set up a multi-camera slot layout

Grade several cameras at once with separate looks on a single screen.

1. Open the Slot layout manager and add slots for each camera.
2. Assign a capture device or stream to each slot and confirm all signals lock.
3. Grade each slot independently and name the slots by camera position.
4. Save the layout as a preset so the same show configuration reloads next day.

**Gotcha:** Each simultaneous stream needs its own capture connection, and oversubscribing one capture card drops frames on all slots.

## FAQ

### Can Livegrade Pro control LUT boxes from more than one vendor?

Yes, the Devices preferences include support for several serial and network LUT box families, and each box is added as a separate connection with its own output target.

### What file formats does the CDL export produce?

The export writes .cdl (XML) and .ccc files using slope, offset, and power values, and the naming can be aligned with a post house convention before writing.

### Does Livegrade Pro record the camera signal to disk?

Livegrade Pro is a grading and look management tool, not a recorder. It applies looks to the live signal and leaves recording to the on-set recorder or the camera media.

### What happens to grades when the capture signal drops?

The grade settings stay in the slot, so once the signal returns the look reapplies automatically. A dropped signal only blanks the image, it does not clear the grade.

## Notes

Pomfort and Livegrade Pro are trademarks of Pomfort GmbH. Windows is a trademark of Microsoft Corporation. Feature availability, capture device support, and file format handling depend on the installed Livegrade Pro version and the connected hardware.

<!-- m:4c4ba3401c -->
