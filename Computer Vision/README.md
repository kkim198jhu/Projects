# Computer Vision

These three assignments cover object detection, geometry across two camera views, and image classification. For an interactive example, open [Assignment 3](./HW%203/hw3.ipynb) and try changing the search phrases in Section 5.

## Assignments

| Project | What I implemented |
| --- | --- |
| [1. Object labeling and circle detection](./HW%201/homework_1.ipynb) | I used thresholding and union-find to label connected regions and estimate each object's center and orientation. To detect coins, I combined Canny edges, a circular Hough transform, and non-maximum suppression. |
| [2. Image stitching and stereo disparity](./HW%202/homework_2.ipynb) · [Notes](./HW%202/README.md) | I matched keypoints and used RANSAC to estimate a homography for stitching overlapping images. In a separate exercise, I computed a disparity map from a stereo pair. |
| [3. Image classification and text search](./HW%203/hw3.ipynb) | I trained a CNN on CIFAR-10, tested how well it transferred to QuickDraw sketches, and evaluated CLIP with text prompts and a linear classifier. |

## What changed with CLIP?

On CIFAR-10, a linear classifier trained on frozen CLIP features scored **6.06 percentage points** above zero-shot CLIP. These are the test results saved in Assignment 3.

| Method | CIFAR-10 accuracy |
| --- | ---: |
| CNN trained from scratch | 72.90% |
| Zero-shot CLIP (ViT-B/32) | 88.80% |
| Linear classifier on frozen CLIP features | **94.86%** |

I also used the same CLIP image features for search. The notebook encodes a phrase like “a fluffy pet” and ranks the test images by cosine similarity to the text. It displays the top 20 matches in a grid.

## Running the notebooks

Open the notebooks in Jupyter with Python 3. Run the cells in order from each notebook's directory so the relative data paths resolve.

- **Assignment 1** uses NumPy, Matplotlib, and OpenCV. Place `many_objects_2.png` and `coins.png` in `data/`.
- **Assignment 3** uses NumPy, Matplotlib, PyTorch, torchvision, Pillow, and OpenAI's CLIP package. The notebook downloads CIFAR-10 and the CLIP weights. The sketch sections also require `data/quickdraw_subset.npz`.
