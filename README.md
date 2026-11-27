<div align="center">

<img src="docs/logo.svg" width="96" alt="VisionAnnotate logo">

# VisionAnnotate

**A self-hosted, CVAT-style image & video annotation tool for internal computer-vision teams.**

Runs locally on Windows, macOS (including Apple Silicon) and Linux, needs only Node.js, and keeps every image and label on your own machine.

![Platforms](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-4f8cff)
![Node](https://img.shields.io/badge/Node.js-%E2%89%A5%2018-339933)
![Dependencies](https://img.shields.io/badge/npm%20dependencies-0-8b5cf6)
![Deployment](https://img.shields.io/badge/deployment-local%20%2F%20LAN-22b573)

<img src="docs/screenshots/02-annotator-detection.jpg" alt="Annotation workspace with boxes, polygons and a pose skeleton" width="100%">

</div>

> **About this repository:** this is a **showcase** of VisionAnnotate, an annotation web app built for internal use.
> The source code is kept in a private repository. This page describes what the tool does and how it is built.
> All screenshots come from the running app with **demo data** (public-domain / CC0 images, see [credits](#image-credits)).

---

## Contents

- [Why VisionAnnotate](#why-visionannotate)
- [Feature tour](#feature-tour)
  - [Projects home](#projects-home)
  - [Annotation workspace](#annotation-workspace)
  - [Batch workflow board](#batch-workflow-board)
  - [Dataset browser & train / val / test split](#dataset-browser--train--val--test-split)
  - [Analytics](#analytics)
  - [Classes](#classes)
  - [Image preprocessing on upload](#image-preprocessing-on-upload)
  - [Export](#export)
  - [Video annotation](#video-annotation)
  - [Settings, sharing & desktop launcher](#settings-sharing--desktop-launcher)
  - [Light & dark mode](#light--dark-mode)
- [Supported formats](#supported-formats)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Architecture](#architecture)
- [Image credits](#image-credits)

---

## Why VisionAnnotate

Commercial and cloud labeling platforms are powerful but often **not an option for internal data**: images cannot leave the company network, servers need IT approval, and Docker-based tools are heavy to install on every workstation. VisionAnnotate was built to close that gap:

| | |
|---|---|
| 🔒 **Data stays local** | Images and annotations are plain files on your disk (or a synced folder such as Google Drive). Nothing is uploaded to a third-party service. |
| ⚡ **Zero-install backend** | A single Node.js server with **no npm dependencies**: no Docker, no database, no build step. Double-click a desktop icon and the browser opens. |
| 🧰 **All common CV tasks** | Detection, instance & semantic segmentation, keypoints / pose, image classification and video tracking in one tool. |
| 🔁 **Fits existing pipelines** | Imports and exports YOLO, COCO, Pascal VOC, CVAT, LabelMe, TFRecord, MOT and more, with train / val / test splits and offline augmentation. |
| 👥 **Team-ready on a LAN** | Share the tool with colleagues on the same network (password protected), with auto-save, version history and a batch-based workflow. |

---

## Feature tour

### Projects home

An overview of all projects: overall progress, images left to annotate, a *continue where you left off* shortcut, search and sorting. Each project card shows its cover image, status and class list. A default storage folder can be set for new projects, for example a Google Drive for Desktop folder so images are synced automatically.

<img src="docs/screenshots/01-home.png" alt="Projects home" width="100%">

### Annotation workspace

A canvas editor modelled on CVAT, built for speed with the keyboard:

- **Tools:** bounding box, polygon, polyline, points, brush **mask** + eraser, and **skeleton / pose** keypoints (COCO-17, hand-21, face-5 presets or custom skeletons).
- **Editing:** drag vertices, add vertices on edges, delete vertices, copy / paste objects across images, copy all objects from the previous image, hide / lock / mark as *occluded*.
- **Classification:** tag the whole image with one or more classes (`Shift + 1–9`).
- **Safety:** every change is saved automatically (local draft first, then the server). Each image keeps a **version history**, so any earlier state can be restored.
- **View:** zoom to cursor, pan, fit, brightness / contrast / fill-opacity controls, per-class visibility. Mac trackpad gestures (pinch to zoom, two-finger pan) are supported.

<img src="docs/screenshots/03-annotator-segmentation.png" alt="Instance segmentation with polygons" width="100%">

### Batch workflow board

Every upload becomes a **batch** that moves across a Kanban-style board: **Uploaded → Annotating → Dataset**. Cards show progress (done / in progress / not started), object counts and a one-click *Annotate / Review* action. A batch can be sent to the Dataset together with its train / val / test split in one step.

<img src="docs/screenshots/04-board.png" alt="Batch workflow board" width="100%">

### Dataset browser & train / val / test split

Browse every image with its annotations drawn on top. Filter by class (any / all), status, split or batch, search by file name, sort, and switch between grid and list views. Select many images to assign their split or delete them at once, and use **auto-split** to assign train / val / test by ratio.

<img src="docs/screenshots/05-dataset.jpg" alt="Dataset browser" width="100%">

### Analytics

Class distribution (objects per class and images per class) with warnings for under-represented classes, annotation progress, split balance, objects per image and image sizes. This helps spot imbalance **before** training.

<img src="docs/screenshots/06-analytics.png" alt="Analytics" width="100%">

### Classes

Manage classes with colors, order (which defines class ids on export) and live object counts. Any class can get a pose skeleton. **Renaming a class to the name of another class merges them**, which is handy when combining data labeled by different people.

<img src="docs/screenshots/07-classes.png" alt="Classes" width="100%">

### Image preprocessing on upload

Optionally process every image **in the browser before it is uploaded**, with a live preview and a full-screen before / after comparison slider:

| Step | Options |
|---|---|
| Crop | top / bottom / left / right in px or %. Pixel-exact (lossless PNG when only cropping). |
| Basic | grayscale (true **1-channel** 8-bit PNG), resize by longest side, output format (keep / JPEG / PNG) |
| Adjust | brightness, contrast, gamma |
| Enhance | auto levels, histogram equalization, **CLAHE** (clip limit & grid), denoise (Gaussian / median), sharpen |
| Advanced | **Sobel / Canny** edges, **Otsu** threshold, invert |

<img src="docs/screenshots/09-preprocessing.jpg" alt="Preprocessing panel with live preview" width="100%">

<img src="docs/screenshots/10-compare.jpg" alt="Before / after comparison slider" width="100%">

### Export

A guided export: pick the task and format, choose the source (all images, Dataset only, or one batch), set the split and optional **offline augmentation** (flips, 90° rotation, grayscale, brightness, contrast, saturation, hue, blur, noise, cutout). Boxes, polygons and keypoints are transformed with the image. The right panel previews the exact folder structure and class ids before downloading.

<img src="docs/screenshots/08-export.png" alt="Export" width="100%">

### Video annotation

- Upload a video and **extract frames** in the browser (presets by FPS or frame count, time range). Formats browsers cannot decode (AVI, WMV, MPG, H.265, …) are extracted on the server with OpenCV.
- **Tracks** with persistent IDs, **interpolation** between keyframes, and **auto-tracking**: annotate an object once and it follows the object to the next frames (multi-scale template matching), stopping automatically when the target is lost.
- Export to **MOTChallenge** (ByteTrack, DeepSORT, BoT-SORT) or CVAT.

### Settings, sharing & desktop launcher

- **Settings:** change the project-delete password (stored as a one-way hash), choose the default storage folder (Google Drive for Desktop is detected automatically), switch the theme, and view system information (OS / Apple Silicon, Node.js, Python + OpenCV status). A **Quit** button stops the server.
- **LAN sharing:** let colleagues open the tool from their own browser, protected by a password. Admin actions (storage, settings) stay on the host machine.
- **Desktop icon:** one script creates a launcher (Windows Desktop + Start Menu, macOS `.app`, Linux menu entry). Clicking it starts the server and opens the browser. If the tool is already running, it just opens the browser.

<img src="docs/screenshots/11-settings.png" alt="Settings" width="100%">

### Light & dark mode

<table>
<tr>
<td width="50%"><img src="docs/screenshots/13-home-light.png" alt="Home in light mode"></td>
<td width="50%"><img src="docs/screenshots/12-annotator-light.jpg" alt="Annotation workspace in light mode"></td>
</tr>
</table>

---

## Supported formats

| Task | Export | Import |
|---|---|---|
| Object detection | YOLO (v5 / v8 / v11), COCO 1.0, Pascal VOC 1.1, TFRecord | YOLO, COCO, Pascal VOC, CVAT, LabelMe |
| Segmentation | YOLO-seg, COCO (polygons + RLE masks), Mask PNG (semantic) | YOLO-seg, COCO (polygons, RLE), CVAT, LabelMe |
| Keypoints / pose | YOLO Pose, COCO Keypoints | COCO Keypoints, CVAT skeletons |
| Classification | Class folders (ImageFolder / YOLO-cls) + labels.csv | LabelMe flags, CVAT tags |
| Video tracking | MOTChallenge, CVAT | CVAT video tracks |
| Interchange / backup | CVAT for images 1.1, LabelMe JSON, VisionAnnotate JSON (full project backup) | CVAT XML, LabelMe JSON |

Datasets can be imported as a folder or a `.zip`. The format is detected automatically, classes are matched by name and train / val / test folders are preserved.

---

## Keyboard shortcuts

| Key | Action | Key | Action |
|---|---|---|---|
| `V` | Select / edit | `1 – 9` | Pick class |
| `B` | Bounding box | `Shift + 1 – 9` | Tag the whole image |
| `P` | Polygon | `C` | Image-classification panel |
| `L` | Polyline | `A` / `D` | Previous / next image |
| `O` | Points | `Ctrl + Enter` | Mark done & next image |
| `M` / `E` | Mask brush / eraser | `Ctrl + Z` / `Ctrl + Y` | Undo / redo |
| `S` | Skeleton / pose | `Ctrl + C` / `Ctrl + V` | Copy / paste objects |
| `H` | Pan | `T` | Auto-track object (video) |
| `F` | Fit to screen | `?` | Full shortcut sheet |

On macOS, `⌘` replaces `Ctrl`.

---

## Architecture

```
Browser (vanilla JS, no framework, no build step)
 ├─ Canvas annotation editor, dataset browser, analytics
 ├─ In-browser processing: video frame extraction, preprocessing, augmentation, export packaging
 └─ Talks to ──► Node.js server (≥ 18, built-in modules only, zero npm dependencies)
                  ├─ REST API + static files, LAN sharing with password
                  ├─ Plain-file storage: project.json + one JSON per image (+ version history)
                  └─ Optional ──► Python + OpenCV (video formats the browser cannot decode, auto-tracking)
```

- **Storage:** each project is a folder of JSON files and the original images. It is easy to back up, sync or move to another machine.
- **Cross-platform:** Windows, macOS (Intel & Apple Silicon) and Linux. Setup scripts check Node.js, install the optional OpenCV in a local virtual environment and create the desktop launcher.
- **Concurrency-safe:** writes are serialized on the server, and the editor keeps a local draft that re-syncs automatically if the connection drops.

---

## Image credits

Screenshots use demo data built from sample images that ship with [scikit-image](https://scikit-image.org/docs/stable/api/skimage.data.html):

| Image | Source / license |
|---|---|
| Astronaut (Eileen Collins) | NASA, public domain |
| Coffee | Rachel Michetti, CC0 |
| Cat ("Chelsea") | Stefan van der Walt, CC0 |
| Rocket launch pad | SpaceX, public domain |
| Hubble Deep Field | NASA, public domain |
| Greek coins | No known copyright restrictions |

---

<div align="center">
<sub>VisionAnnotate is an internal tool. The source code is not public. For questions or access, contact the maintainer through GitHub.</sub>
</div>
