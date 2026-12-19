# Cardiac magnetic resonance CINE images of *Sus scrofa*

This is a data set with end-systolic and end-diastolic CMR CINE images of 11 individual pigs at 4 time points. Some of them received a treatment (induced myocardial infarction), others did not (control). See [`data/metadata/measurements.tsv`](./data/metadata/measurements.tsv).

This is a [DataLad](https://handbook.datalad.org/en/latest/) repository. You can clone the repository with plain `git`, but we recommend using `datalad`. After cloning, all data files are just symlinks. Use `datalad get` to get the actual content of the files. It is downloaded from the archive at Zenodo: https://doi.org/10.5281/zenodo.7684033

```bash
git clone https://github.com/chfc-cmi/cmr-cine-sscrofa
cd cmr-cine-sscrofa
datalad get data
```

The first `datalad get` always downloads the whole archive (1.8 GB), even for a single file. The archive is kept in the repository. To free the space after getting the files, run:

```bash
git annex drop --key MD5E-s1830162454--ff56299e93b1dc0fd174d8d06ae22161.zip
datalad clean
```

Without DataLad, download `cmr-cine-sscrofa.zip` from [Zenodo](https://doi.org/10.5281/zenodo.7684033) and unpack it. The files are in `data/`.

## Data

In addition to the MR images manual segmentation of the left ventricle and myocardium are provided.

The raw data is provided in the form of DICOM files and Contour files (format used by Medis).

### Conversion to png

Both images and segmentation masks are also provided in png format with a unified naming scheme.

For reproducibility, the conversion steps are documented below.

#### DICOM to png

DICOM files are converted to png using the program [`code/dcm2pnm`](https://support.dcmtk.org/docs/dcm2pnm.html), the naming of png files is derived from the DICOM folder structure and file names. All steps are bundled in the script [`code/dcm_to_png.sh`](./code/dcm_to_png.sh).

#### Contour to png

The conversion is done in two steps. First the con files are converted to tsv files (and a resolution.tsv file is created with number of columns, rows and slices per measurement). This is done using [`code/con_to_tsv.sh`](./code/con_to_tsv.sh).
Then these tsv files are converted to png (filling implicitly missing slices but not missing timepoints/frames with empty masks) using [`code/tsv_to_png.py`](./code/tsv_to_png.py).

## Usage

This data is used in the [cmr-seg-tl-sscrofa](https://github.com/chfc-cmi/cmr-seg-tl-sscrofa) project to train a deep learning segmentation model.

## Changes

- **1.1**: Correct the end-diastolic phase of scan `A15`. The DICOM files, contour files and metadata contained phase 27, while the png images and masks contained phase 28. Now all of them contain phase 28, which is the one labelled by both observers. The png files are unchanged.
- **1.0**: Initial release

## Citation

If you use this data, please cite the corresponding publication.
