#  Nebula Explorer
### Exploring the colors of the Carina and Crab Nebulae with Machine Learning

I wanted to try a beginner-friendly machine learning project using something I find interesting: **space**. I chose two telescope images — the **Carina Nebula** and the **Crab Nebula** — and used **K-Means clustering** to explore their color patterns.

This is my first experiment with **unsupervised learning** and color-based image segmentation.

![My Carina and Crab Nebula comparisons](images/carina_crab_comparison.png)

##  What I did

I loaded the two nebula images, converted their pixels into RGB numerical data, and trained a separate **K-Means** model for each image. I used **K = 5** to group each image into five representative colors.

Then I tried different numbers of clusters (**K = 3, 5, and 10**), explored inertia with the Elbow Method, and visualized the colors and regions found by my models.

##  My results

### 1. Carina Nebula: Original vs. K-Means

![Carina original compared with five-color K-Means result](images/carina_kmeans_comparison.png)

I noticed that K-Means kept the main blue and warm-colored regions but simplified many of the smaller color details.

### 2. Trying different K values

![Carina Nebula with K=3, K=5 and K=10](images/carina_k_values.png)

I noticed that **K = 3** creates a much simpler image, while **K = 10** preserves more color detail. I used **K = 5** as a reasonable middle ground for this experiment — not as a scientifically proven best value.

### 3. Comparing the two nebulae

| Carina's five-color palette | Crab's five-color palette |
|:---:|:---:|
| ![Carina learned color palette](images/carina_color_palette.png) | ![Crab learned color palette](images/crab_color_palette.png) |

I trained separate models for the two images. Their palettes were different even though I used the same algorithm and the same number of clusters. That showed me how strongly the result depends on the input data.

### 4. Exploring the color distribution

| Carina Nebula | Crab Nebula |
|:---:|:---:|
| ![Carina color distribution](images/carina_color_distribution.png) | ![Crab color distribution](images/crab_color_distribution.png) |

In my original run, **Carina's largest color cluster covered 30.53%** of its pixels, while **Crab's darkest cluster covered 46.92%**. The larger dark area in the Crab image is partly influenced by the black background and the way the image is framed. The cluster numbers themselves aren't comparable across independently trained models.

##  Tools I used

**Python** · **NumPy** · **Matplotlib** · **scikit-learn (K-Means)** · **Pillow** · **Kaggle Notebooks**

##  Explore the code

**[Open my Jupyter Notebook](nebula-explorer-ml-project (1).ipynb)** to see the code, explanations, and full workflow.

To run it locally:

```bash
pip install -r requirements.txt
```

Open `Nebula_Explorer.ipynb` in Jupyter or upload it to Kaggle. The notebook downloads the images from ESA's image sites, so internet access is required for those cells.

##  What I learned

- How to convert an image into numerical RGB features.
- How K-Means assigns pixels to clusters and learns centroids.
- How changing K affects the reconstructed image.
- How to interpret inertia, cluster percentages, and color masks.
- Why I should use separate variable names for different datasets and models.

##  Project limitations

This is a **color-clustering experiment**, not a method for identifying gases, dust, or other astronomical materials. Telescope images are processed and color-mapped, and differences between them can also reflect imaging choices, image sizes, and background regions. Lower inertia does not automatically mean a scientifically better segmentation.

##  Image sources and credits

- **Carina Nebula / Cosmic Cliffs:** [ESA/Webb — weic2205a](https://esawebb.org/images/weic2205a/). Credit: NASA, ESA, CSA, STScI.
- **Crab Nebula:** [ESA/Hubble — heic0515a](https://esahubble.org/images/heic0515a/). Please see the linked source page for the full image credit.

All charts and ML results shown here come from my Kaggle notebook experiment using these images.
