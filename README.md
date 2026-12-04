# How Much of an Image Can You Throw Away?

![Original and compressed photos](figures/hero.png)

**We compressed the camera image using about 12 times fewer numbers while keeping the error at 10% or less.**

## The question
We wanted to see how much we could compress an image before losing too much detail. We also tested whether some images compress better than others.

## The idea
A grayscale image is a matrix of numbers that tell us how bright each pixel is. SVD splits this matrix into pieces, starting with the ones that keep the most information.

$$A = \sigma_1 u_1 v_1^T + \sigma_2 u_2 v_2^T + \cdots$$

We keep the first k pieces to make an approximation of the image. This stores k(m + n + 1) numbers instead of mn. The Eckart–Young theorem tells us that this gives the smallest Frobenius error for a rank-k approximation.

## Results
1. **Keeping more pieces gives a clearer image but uses more storage.** The camera image needed k = 21 to get 10% error or less, with a compression ratio of 12.18.
   ![Error and compression ratio](figures/error_vs_ratio.png)

2. **Even a small tilt can make compression harder.** Tilting the stripes by 5 degrees increased k from 1 to 69 for the same 5% error.
   ![Stripe angles and k](figures/angles.png)

## Limitations
- A small error does not always mean the image looks good. The text image had a small error at k = 5, but the words were too blurry to read.
- We counted stored numbers, not actual file sizes. The SVD numbers can take up more bytes than the original pixels.

## How to run it
Open a notebook in `notebooks/` and click "Open in Colab." Then choose Runtime → Run all.

The image loads from `data/my_photo.png`, so you do not need to upload it yourself. Our functions are in `src/compress.py`, and the package versions are in `requirements.txt`.

## Data and references
- Camera and text images: scikit-image (`skimage.data`), BSD license.
- `data/my_photo.png`: a grayscale copy of [“Cell” by Cirker on DeviantArt](https://www.deviantart.com/cirker/art/Cell-348784542).
- We made the stripes, checkerboard, disk, and noise images using NumPy.
- C. Eckart and G. Young (1936), “The approximation of one matrix by another of lower rank,” Psychometrika 1, 211–218.

## Use of AI tools
We used ChatGPT for help understanding the code and results, fixing errors, organizing the GitHub files.

## About
Mashal Shami, Jerard Austin, and Nikki Le  
MATH 344L, University of South Carolina, Fall 2026.

## About
Mashal Shami, Jerard Austin, and Nikki Le  
MATH 344L, University of South Carolina, Fall 2026.
