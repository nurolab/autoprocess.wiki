# SBM (Surface Based Morphometry) analysis
- The toolkit contains 2 scripts
- *sheller.sh* - Sheller file is used for opening of several shell terminals to run the analysis using parallel processing.
- *freeview_batch.sh* - This script is used for manual visual inspection of a batch of processed neuroimaging datasets.

## How to perform SBM analysis using FreeSurfer?

### Usage of *sheller.sh*

- This script performs automated SBM analysis using FreeSurfer powered `recon-all` processing pipelines.
- The script checks the number of CPU cores available and uses them altogether at once to achieve parallel processing to fasten the processing.
- It requires `.nii` files as input if you need to process `.nii.gz` files, you need to replace `.nii` with `.nii.gz` in *sheller.sh* file.
- It opens individual Linux terminal (shell) using `gnome-terminal` to process each individual dataset in it.
- Total number of shells are decided based on number of CPU cores available.
- Make sure total number of files present inside working directory is less than total processor cores available.
- To run the *sheller.sh*, put this script in your working directory which also includes all the structural (T1) `.nii/.nii.gz` files to be processed.
- Running the script with `./sheller.sh` will open several gnome-terminals and starts processing each dataset in individual shell.
- For more information read inline documentation available as comments in the *sheller.sh* script

## How to perform data quality control using visual inspection?

### Usage of *freeview_batch.sh*

- The `recon-all` processing pipelines create several neuroimaging datasets which can be utilized to check the data/processing quality
- It is powered by FreeSurfer's `freeview` utility in the background.
- This script provides a typical overlay template to display Brain's structural image, overlayed with brain extracted image, segmented and parcellated brain along with surfaces like pial and white matter surfaces.
- It may require expertise in neuroanatomy to identify the perfection achieved in estimating morphometry performed using `recon-all`.
- First it shows brain's morphometry as 2 dimensional images and then 3d brain volumes for ease in visualization of processed brain datasets.
- If you observed major anomalies in morphometry, you may rerun the processing for that individual dataset, discard or edit the surface manually.
- The script loads several datasets from `mri/` directory and surfaces from `surf/` directory.
- For more information read inline documentation available as comments in the *freeview_batch.sh* script