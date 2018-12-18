# BRC Pipeline
# v1.2.6 Release Notes, Installation, and Usage

## Table of Contents

* [Release notes](#release-notes)
* [Prerequisities](#prerequisities)
* [Installation](#installation)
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
 - For MATLAB, you will need the official MATLAB toolboxes:
   * Statistics
   * Bioinformatics
   * Signal Processing

5. SPM version 12

6. Cuda

-----

<a id="installation">
## Installation
</a>

1. Install the listed [prerequisites](#prerequisities) first.

2. Create a directory in which you want the BRC Pipeline to be installed and then go to that folder, e.g.

        $ mkdir ~/Scripts
        $ cd ~/Scripts

3. Download the BRC Pipeline project files using the following command:

        $ git clone https://github.com/SPMIC-UoN/BRC_Pipeline

4. This will create a directory containing the HCP Pipelines, e.g.

        $ cd ~/BRC_Pipeline
        $ ls -F
        BRC_diffusion_pipeline/   BRC_structural_pipeline/   BRC_functional_pipeline/   README.md   SetUpBRCPipeline.sh

5. In order to make the scripts executable, the following command must be called in the `~/BRC_Pipeline` directory:

        $ find . -name "*.sh" -exec chmod 755 {} \;

6. All of the environment variables used in the BRC Pipeline are set in the `SetUpBRCPipeline.sh` script. 
   The `SetUpBRCPipeline.sh` script assumes that you have:

   * properly installed FSL
   * set the FSLDIR environment variable (you can modify `SetUpBRCPipeline.sh`to correctly set up the FSLDIR)
   * sourced the FSL configuration script
   * properly installed FreeSurfer
   * set the FREESURFER_HOME environment variable (you can modify `SetUpBRCPipeline.sh`to correctly set up the FREESURFER_HOME)
   * sourced the FreeSurfer setup script

   Also, in the `SetUpBRCPipeline.sh` script you need to set up specific environment variables for the BRC 
   Pipeline. You may need to update the setting of the `SetUpBRCPipeline.sh` variables to reflect where you have 
   installed the 'FSL', 'Freesurfer', 'MATLAB', 'SPM', 'Cuda', and 'BRC Pipeline', respectively. These environment variables are as 
   follows:

        $ export FSLDIR="/Path/to/fsl (e.g., /usr/local/fsl)"                             #TO BE MODIFIED BY USER
        $ export FREESURFER_HOME="/Path/to/freesurfer (e.g., /usr/local/freesurfer)"      #TO BE MODIFIED BY USER
        $ export MATLABpath="/Path/to/Matlab (e.g., /usr/local/matlab/R2017a/bin)"        #TO BE MODIFIED BY USER
        $ export SPMpath="/Path/to/SPM (e.g., /usr/local/spm12)"                          #TO BE MODIFIED BY USER
        $ export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:"/Path/to/Cuda (e.g., /usr/local/cuda/lib64)"  #TO BE MODIFIED BY USER
        $ export BRCDIR="/Path/to/BRC Pipeline (e.g., ${HOME}/Scripts/BRC_Pipeline)"      #TO BE MODIFIED BY USER

7. To set all of the environment variables used in the BRC Pipeline appropriately, you need to carry out some configuration by hand. How you do this will depend on what shell you are using. In BASH shell, User shell setup is stored in a file called `.bash_profile` in your home folder (e.g., `~/.bash_profile`), you need to edit (or create) this file to add the following line:

        $ source ${HOME}/Scripts/BRC_Pipeline/SetUpBRCPipeline.sh

   changing `${HOME}/Scripts/BRC_Pipeline/SetUpBRCPipeline.sh` to the directory path you installed BRC Pipeline.

-----

<a id="running-the-brc-pipelines-for-different-modalities">
## Running the BRC Pipelines for different modalities
</a>

The current version of BRC pipeline can cover the preprocessing of the following modalities:

<a id="structural-preprocessing">
### Structural preprocessin
</a>

The Structural preprocessing is the first step for processing of a data for each subject. Structural preprocessing is subdivided into 2 parts: T1w-MRI preprocessing and T2w-MRI (if available). The preprocessing pipeline contains:
* Intensity normalization
* Bias-filed correction
* Skull stripping
* Tissue segmentation (GM, WM, and CSF)
* Subcortical segmentation
* Registration (linear/non-linear) to standard space
* Multimodal tissue segmentation
* Freesurfer analysis
* Quality control

The usage of struc_preproc.sh is as follows:

         struc_preproc.sh <arguments>

* Compulsory arguments (You MUST set all of):

        --input <T1W image>          Full path of the input image (for one image only)
        --path <full path>           Output path
        --subject <Subject name>     Output directory is a subject name folder in output path directory

* Optional arguments (You may optionally specify one or more of):

        -t2 <T2W image>              Full path of the input T2W image (for processing of T2 data)
        --freesurfer                 Turn on Freesurfer processing pipeline
        --subseg                     Turn on subcortical segmentation by FIRST
        --qc                         Turn on quality control of T1 data
        --strongbias                 Turn on for images with very strong bias fields
        --noreg                      Turn off steps that do registration to standard (FLIRT and FNIRT)
        --noseg                      Turn off the step that does tissue-type segmentation (FAST)
        -ft | --FAST_t <type>        Specify the type of image (choose one of T1 T2 PD - default is T1)
        --nocrop                     Turn off the step that does automated cropping
        -h | --help                  help


<a id="diffusion-preprocessing">
### Diffusion preprocessing
</a>

Diffusion preprocessing depends on the outputs generated by Structural preprocessing. So diffusion preprocessing should not be attempted on data sets for which structural preprocessing is not yet complete. The output path and subject name of the Diffusion preprocessing must be exactly the same as the path and subject name used for the preprocessing of the anatomical MRI of that subject. The preprocessing pipeline contains:
* Skull stripping
* Eddy current correction
* EPI distortion correction
* Motion correction (between/within the volume)
* Registration (linear/non-linear) to anatomical/standard space
* Microstructure maps
* Quality control

The usage of dMRI_preproc.sh is as follows:

         dMRI_preproc.sh <arguments>

* Compulsory arguments (You MUST set all of):

        -i1| --in_1 <input image>     dataLR(AP)1@dataLR(AP)2@...dataLR(AP)N, filenames of input images (For input filenames,
                                      if for a LR/RL (AP/PA) pair one of the two files are missing set the entry to EMPTY)
        --path <output directory>     output durectory. Please provide absolute path
        --subject <Subject name>      output directory is a subject name folder in output path directory
        -e | --echo_s <value>         EchoSpacing should be in msecs
        -p | --pe_dir <1..2>          PhaseEncodingDir
                                          1 for LR/RL,
                                          2 for AP/PA

* Optional arguments (You may optionally specify one or more of):

        -i2| --in_2 <input image>     dataRL(PA)1@dataRL(PA)2@...dataRL(PA)N, filenames of input images (reverse phase encoding direction),
                                      Set to NONE if not available (default)
        --qc                          turn on steps that do quality control of dMRI data
        --reg                         turn on steps that do registration to standard (FLIRT and FNIRT)
        --slice2vol                   If one wants to do slice-to-volome motion correction
        --slspec <json path>          Specifies a .json file (created by your DICOM->niftii conversion software) that describes how the
                                      slices/multi-band-groups were acquired. This file is necessary when using the slice-to-vol movement correction
        -c | --cm_flag <0..2>         CombineMatchedFlag
                                           2 for including in the output all volumes uncombined,
                                           1 for including in the output and combine only volumes where both LR/RL (or AP/PA) pairs have been acquired,
                                           0 for including (uncombined) single volumes as well
        -g | --p_im                   ParallelImaging_Factor, In-plane parallel imaging factor
                                           1 for No_Parallel_Imaging
        -h | --help                   help



<a id="functional-preprocessing">
### Functional preprocessing
</a>

Functional preprocessing depends on the outputs generated by Structural preprocessing. So functional preprocessing should not be attempted on data sets for which structural preprocessing is not yet complete. The output path and subject name of the Functional preprocessing must be exactly the same as the path and subject name used for the preprocessing of the anatomical MRI of that subject. The preprocessing pipeline contains:
* EPI distortion correction
  * Estimated
  * Measured
* Motion correction
  * Between volume
  * Within volume
* Intensity normalization
* Slice timing correction
* Temporal filtering
* Physiological noise removal
  * Automatic
  * Measured regressors
* Quality control
* Registration to anatomical/standard space
* Static functional connectivity
* Dynalic functional connectivity

The usage of dMRI_preproc.sh is as follows:

         fMRI_preproc.sh <arguments>

* Compulsory arguments (You MUST set all of):

        --path <Path>                   output path
        --subject <Subject name>        output directory is a subject name folder in input image directory
        --fmripath <Path>               full path of the filename of fMRI image
        --mctype <Type>                 Motion correction method. MCFLIRT: between volumes (default), and EDDY: within/between volumes
                                             MCFLIRT6: between volumes with 6 degrees of freedom (default),
                                             MCFLIRT12: between volumes with 12 degrees of freedom,
                                             EDDY: within/between volumes
        -dcmethod <method>              Susceptibility distortion correction method (required for accurate processing)
                                        Values: TOPUP, SiemensFieldMap (same as FIELDMAP), GeneralElectricFieldMap, and NONE (default)
        
* Optional arguments (You may optionally specify one or more of):

        --fmriscout <Image path>        A single band reference image (SBRef) is recommended if available. Set to NONE if not available (default)
                                        Set to NONE if you want to use the first volume of the timeseries for motion correction
        --slice2vol                     If one wants to do slice-to-volome motion correction
        --slspec <json path>            Specifies a .json file (created by your DICOM->niftii conversion software) that describes how the
                                        slices/multi-band-groups were acquired. This file is necessary when using the slice-to-vol movement correction
        --fmapmag <data path>           Expects 4D Magnitude volume with two 3D volumes (differing echo times). Set to NONE (default) if using TOPUP
        --fmapphase <data path>         Expects a 3D Phase difference volume (Siemens style). Set to NONE (default) if using TOPUP
        --fmapgeneralelectric           Path to General Electric style B0 fieldmap with two volumes
                                             1. field map in degrees
                                             2. magnitude
                                        Set to 'NONE' (default) if not using 'GeneralElectricFieldMap' as the value for the DistortionCorrection variable
        --echodiff <value>              Set to NONE if using TOPUP
        --SEPhaseNeg <Image path>       For the SE field map volume with a 'negative' phase encoding direction (the same direction of fMRI data)
                                        Set to NONE if using regular FIELDMAP
        --SEPhasePos <Image path>       For the SE field map volume with a 'positive' phase encoding direction (the opposite direction of fMRI data)
                                        Set to NONE if using regular FIELDMAP
        --echospacing <value>           Effective Echo Spacing of spin echo field map acquisitions (in sec)
                                             NOTE: The pipeline expects you to have used the same phase encoding axis and echo spacing in the fMRI data
                                             as in the SE field map acquisitions. Otherwise, you need to specify the fMRI Echo spacing using --echospacing_fMRI
        --unwarpdir <direction>         Based on Phase Encoding Direction: PA: 'y', AP: 'y-', RL: 'x', and LR: 'x-'
        --biascorrection <method>       Receive coil bias field correction method
                                             Values: NONE (default), or SEBASED (Spin-Echo Based)
                                             SEBASED calculates bias field from spin echo images (which requires TOPUP distortion correction)
        --intensitynorm                 If one wants to do intensity normalization
        --stcmethod <method>            Slice timing correction method
                                             0: NONE (default value),
                                             1: (SPM) If the slices were acquired with interleaved order (0, 2, 4 ... 1, 3, 5 ...),
                                             2: (SPM) If slices were acquired with forward order (0, 1, 2, ...),
                                             3: (SPM) If slices were acquired with backward order (n, n-1, n-2, ...),
                                             4: (FSL) If slices were acquired from the bottom of the brain,
                                             5: (FSL) If slices were acquired from the top of the brain to the bottom,
                                             6: (FSL) If the slices were acquired with interleaved order (0, 2, 4 ... 1, 3, 5 ...),
                                             7: (FSL) If slices were not acquired in regular order you will need to use a slice order file or a slice timings file.
                                                     If a slice order file is to be used, create a text file with a single number on each line, 
                                                     where the first line states which slice was acquired first, the second line states which slice was acquired second, etc.
                                                     The first slice is numbered 1 not 0.
                                                     The file path should be specified using --slstiming
                                             8: (FSL) If a slice timings file is to be used, put one value (ie for each slice) on each line of a text file.
                                                     The units are in TRs, with 0.5 corresponding to no shift. Therefore a sensible range of values will be between 0 and 1.
                                                     The file path should be specified using --slstiming
        --slstiming <file path>         file path of a single-column custom interleave order/timing file
        --fwhm <value>                  Spatial size (sigma, i.e., half-width) of smoothing, in mm. Set to 0 (default) for no spatial smooting
                                        Non-zero value of this option, automatically enables ICA-AROMA for Artifact/Physiological Noise Removal
        --tempfilter <value>            Non-zero value of this option means that one wants to do temporal filtering with High pass filter curoff <value> in Sec
                                             default value is 0, means No Temporal Filtering
        --echospacing_fMRI <value>      Echo Spacing of fMRI image (in sec)
        --fmrires <value>               Target final resolution of fMRI data in mm (default is 2 mm)
        --printcom                      use 'echo' for just printing everything and not running the commands (default is to run)
        -h | --help                     help


