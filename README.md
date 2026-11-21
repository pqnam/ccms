# CCMSFusion: training/test partition (PET–MRI and SPECT–MRI)

This repository contains the exact training/test partition used in the manuscript

> **CCMSFusion: Coupled Cross-Modality State Space Modeling with Luma Modulation for Multimodal Medical Image Fusion**
> (manuscript under review; the full reference will be added upon publication)

It is released so that the experiments in the paper can be reproduced with the same image pairs. The
split was drawn once at random without a fixed seed, so it cannot be regenerated from a seed. The
training images were augmented offline with randomly drawn parameters, so they cannot be regenerated
either. Both are therefore provided here as files, exactly as they were used.

## Source of the images and attribution

All images are derived from the **Harvard Whole Brain Atlas** (AANLIB, RRID: SCR_005390),
<http://www.med.harvard.edu/AANLIB/home.html>, created by Keith A. Johnson and J. Alex Becker and hosted
by Harvard Medical School. The co-registered MRI–PET and MRI–SPECT pairs were obtained from the atlas
website. The atlas is an educational resource of normal and pathological brain images. To our knowledge,
it is distributed without direct personal identifiers.

The copyright of the images remains with their original owners. This repository grants no license
beyond the terms of the original source. If you use the images, please cite the Harvard Whole Brain
Atlas and comply with its terms of use. The authors of this repository are not affiliated with the
atlas creators and did not take part in the image acquisition.

## Contents

| Dataset   | Subset | Image IDs | Versions per ID | Image pairs |
|-----------|--------|----------:|----------------:|------------:|
| PET–MRI   | train  | 229       | 7               | 1603        |
| PET–MRI   | test   | 57        | 1               | 57          |
| SPECT–MRI | train  | 303       | 7               | 2121        |
| SPECT–MRI | test   | 75        | 1               | 75          |
| **Total** |        | **664**   |                 | **3856**    |

Each image pair consists of two files: one MRI and one PET or SPECT image. The repository holds
7712 image files and `Dataset.xlsx`.

```
.
├── Dataset.xlsx                 file list of every pair (see below)
├── PET-MRI/
│   ├── train/{MRI,PET}/         <ImageID>_<Augmentation>.bmp
│   └── test/{MRI,PET}/          <ImageID>.bmp
└── SPECT-MRI/
    ├── train/{MRI,SPECT}/       <ImageID>_<Augmentation>.bmp
    └── test/{MRI,SPECT}/        <ImageID>.bmp
```

The two images of a pair have the same file name in the two modality folders. For example,
`PET-MRI/test/MRI/25015.bmp` and `PET-MRI/test/PET/25015.bmp` form one pair.

**Image format.** All images are 256 × 256 pixels, stored as 24-bit BMP files. The MRI images are
grayscale, stored with three identical channels. The PET and SPECT images are pseudo-color images.

## Training/test split

- The original image pairs of each dataset were split once at random, at the level of image pairs, into
  training and test subsets (about 80:20). This gives 229/57 pairs for PET–MRI and 303/75 pairs for
  SPECT–MRI.
- No image ID occurs in both the training and the test subset of the same dataset.
- The test pairs were never used for training, augmentation, or any training decision. No validation
  subset was used.
- **Limitation:** the images are identified only by image numbers, without subject identifiers. The
  split is therefore not subject-independent: slices of the same subject may appear in both subsets.
  Results on this partition should be read as an in-distribution evaluation on this atlas.

## Augmentation of the training pairs

Each original training pair was augmented offline with six geometric transformations. Each
transformation was applied separately to the original pair; the transformations were not combined.
The parameters were drawn once per pair and applied identically to the MRI and the functional image,
so the two images stay aligned. Regions outside the transformed image are filled with zeros.

| File suffix   | Transformation                                                                  |
|---------------|---------------------------------------------------------------------------------|
| `_Original`   | none (original pair)                                                            |
| `_ReflectX`   | reflection about the horizontal axis (image flipped upside down)                |
| `_ReflectY`   | reflection about the vertical axis (image flipped left to right)                |
| `_Translated` | translation by (t_x, t_y), with t_x, t_y drawn uniformly from the integers in [−50, 50] pixels |
| `_Rotated`    | rotation about the image center by an angle drawn uniformly from [0°, 360°)     |
| `_Scaled`     | anisotropic scaling about the image origin, with s_x, s_y ~ U[0.6, 1.6]         |
| `_Sheared`    | shearing with angles φ_x, φ_y ~ U[−30°, 30°]                                    |

The test pairs are not augmented.

## `Dataset.xlsx`

- **Summary**: file counts per dataset, subset, and augmentation, and the naming conventions.
- **PET-MRI** and **SPECT-MRI**: one row per image pair, with the columns
  `Split`, `Image ID`, `Augmentation` (empty for test pairs), `MRI file`, and `PET file` / `SPECT file`.
  The paths are relative to the repository root.

## How the pairs are used in the paper

- The PET/SPECT image is converted from RGB to the luma–chroma (YCbCr) color space. Only the luminance
  (Y) channel is fused with the MRI. The chrominance channels are recombined with the fused luminance to
  form the color output.
- The images are used at 256 × 256 pixels and scaled to [0, 1].
- The network is trained without reference fused images (unsupervised), so the partition contains no
  ground-truth fusion results.

All training and implementation details are given in the paper.

## Citation

If you use this partition, please cite the paper (reference to be added upon publication) and the
Harvard Whole Brain Atlas:

```bibtex
@misc{aanlib,
  author       = {Johnson, Keith A. and Becker, J. Alex},
  title        = {The Whole Brain Atlas},
  howpublished = {\url{http://www.med.harvard.edu/AANLIB/home.html}},
  note         = {Harvard Medical School. RRID: SCR\_005390}
}
```
