# Augmented Reality and Image Stitching with Planar Homographies

Computer Vision Assignment 2 exploring how planar homographies can map points and images between different views. The project contains two applications: placing video frames onto a planar book cover to create an augmented-reality sequence, and aligning overlapping photographs to build image mosaics.

The implementation and visualizations are provided as Jupyter notebooks. The accompanying [assignment report](Report_Assignment2.pdf) describes the goals, assumptions, and methods in more detail.

## What’s covered

### Augmented reality

[`ar.ipynb`](ar.ipynb) follows the book-cover overlay workflow:

1. Detect SIFT features in the cover and a video frame.
2. Match descriptors with a brute-force K-nearest-neighbor matcher and filter matches with a ratio test.
3. Estimate a homography from corresponding points and map the cover corners into the video frame.
4. Warp and overlay source-video frames onto the book footage.

The homography maps a point between image planes as `p' ~ H p`, where `H` is a 3 × 3 projective transformation matrix.

### Image mosaics

[`mosaics-final.ipynb`](mosaics-final.ipynb) applies feature matching and homography-based warping to align photographs. It explores creating a two-image mosaic and extending the process to three images. The notebook includes keypoint and match visualizations, coordinate warping, interpolation, and mosaic composition.

[`ComputeHomographySVD.ipynb`](ComputeHomographySVD.ipynb) provides a focused implementation and visualization of homography estimation using SVD.

## Repository contents

| Path | Description |
| --- | --- |
| [`ar.ipynb`](ar.ipynb) | Feature matching, homography estimation, and book-cover AR overlay |
| [`mosaics-final.ipynb`](mosaics-final.ipynb) | Image matching, warping, and two-/three-image mosaic experiments |
| [`ComputeHomographySVD.ipynb`](ComputeHomographySVD.ipynb) | Standalone homography estimation and verification |
| [`assets/assets/`](assets/assets/) | Building, mountain, and villa photographs used for mosaic experiments |
| [`Assignment 2 - 2024.pdf`](Assignment%202%20-%202024.pdf) | Assignment handout |
| [`Report_Assignment2.pdf`](Report_Assignment2.pdf) | Project report |
| `1a.png`, `1b.png`, `testa.jpg`, `testb.jpg` | Additional image inputs |
| `part1 final video.mp4`, `familyguy.mp4` | Video files included with the project |

## Getting started

You’ll need Python, Jupyter, NumPy, Matplotlib, and OpenCV. OpenCV’s contrib distribution is recommended for broad feature support.

```bash
python -m venv .venv
```

Activate the environment, then install the packages:

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate

python -m pip install jupyter numpy matplotlib opencv-contrib-python
jupyter lab
```

Open a notebook and run its cells from top to bottom. Start with `ComputeHomographySVD.ipynb` to explore homography estimation, then use `ar.ipynb` or `mosaics-final.ipynb` for the corresponding application.

## Input files and paths

Some notebook cells refer to files that are not included in this repository. In particular, `ar.ipynb` expects `cv_cover.jpg`, `book.mov`, and `ar_source.mov` in its working directory. Supply the assignment media and update the paths in the notebook before running those cells.

The mosaic notebook uses Kaggle-specific paths such as `/kaggle/input/newassets/assets/BuildingView1.jpg`. The matching images are included under `assets/assets/`; update the notebook paths to point to the local files, for example:

```python
image1 = cv2.imread("assets/assets/BuildingView1.jpg")
image2 = cv2.imread("assets/assets/BuildingView2.jpg")
```

The same applies to the villa and mountain examples. If `cv2.imread` returns `None`, check the notebook’s current working directory and the image path.

## Authors

- Saifallah Mohamed Seddik
- Akram Essam
- Rana Mohamed Zayed
