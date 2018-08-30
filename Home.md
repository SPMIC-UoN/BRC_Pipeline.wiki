# BRC Pipelines
# v1.0.0 Release Notes, Installation, and Usage

## Table of Contents

* [Release notes](#release-notes)
* [Prerequisities](#prerequisities)
* [Running the BRC Pipelines for different modalities](#running-the-brc-pipelines-for-different-modalities)
  * [Structural preprocessing](#structural-preprocessing)
  * [Diffusion preprocessing](#diffusion-preprocessing)
  * [Functional preprocessing](#functional-preprocessing)

-----

<a id="release-notes">
## Release notes
</a>

-----

<a id="prerequisities">
## Prerequisities
</a>

The BRC Pipelines have the following software requirements:

1. A 64-bit Linux Operating System

2. The FSL version 5.0.11 installed and configuration file properly sourced.

3. FreeSurfer version 6.0.0

4. Matlab

5. SPM version 

-----

<a id="running-the-brc-pipelines-for-different-modalities">
## Running the BRC Pipelines for different modalities
</a>

The current version of BRC pipeline can cover the preprocessing of the following modalities:

<a id="structural-preprocessing">
### Structural preprocessin
</a>

Structural preprocessing is subdivided into 2 parts: T1w-MRI preprocessing and T2w-MRI (if available). The preprocessing pipeline contains:
* Intensity normalization
* Bias-filed correction
* Skull stripping
* Tissue segmentation (GM, WM, and CSF)
* Subcortical segmentation
* Registration (linear/non-linear) to standard space
* Multimodal tissue segmentation
* Freesurfer analysis
* Quality control

The usage of Pipeline_T1.sh is as follows:

Pipeline_T1.sh <arguments>

* Compulsory arguments (You MUST set all of):

        -i | --input <T1W Input image>   filename of Input image (for one image only)
        --path                           output path
        -s | --subject <Subject name>    output directory is a subject name folder in output path directory

* Optional arguments (You may optionally specify one or more of):

        -t2 <T2W Input image>            optional, filename of Input T2W image (for processing of T2 data)
        --freesurfer                     turn on Freesurfer processing pipeline
        --subseg                         a flag to do subcortical segmentation by FAST
        --qc                             a flag to do quality control of T1 data
        --strongbias                     (fsl_anat arg) used for images with very strong bias fields
        --noreg                          (fsl_anat arg) turn off steps that do registration to standard (FLIRT and FNIRT)
        --noseg                          (fsl_anat arg) turn off step that does tissue-type segmentation (FAST)
        -ft | --FAST_t <type>            (fsl_anat arg) specify the type of image (choose one of T1 T2 PD - default is T1)
        --betfparam                      (fsl_anat arg) specify f parameter for BET (only used if not running non-linear reg and also wanting brain extraction done)
        -h | --help                      help


<a id="diffusion-preprocessing">
### Diffusion preprocessing
</a>

Diffusion Preprocessing 

<a id="functional-preprocessing">
### Functional preprocessing
</a>

Functional Preprocessing 
