<h1 align="center">Detect Bad Channels Using Maxwell Filtering</h1>

<p align="center">
  Detects noisy and flat MEG channels with MNE-Python find_bad_channels_maxwell (Signal Space Separation without applying the filter) and outputs a BIDS channels.tsv marking them bad plus an HTML report.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.494"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.494-blue.svg" alt="Run on brainlife.io"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Detects noisy and flat MEG channels with MNE-Python find_bad_channels_maxwell (Signal Space Separation without applying the filter) and outputs a BIDS channels.tsv marking them bad plus an HTML report.**

Runs `mne.preprocessing.find_bad_channels_maxwell` on a FIF recording (detection only: the data are not Maxwell-filtered), optionally using the site fine-calibration file, a cross-talk file and a head-position file, and carries over the channels already marked bad in an input `channels.tsv`. The detected noisy and flat channels are marked `bad` in a BIDS `channels.tsv` (the optional input files that are given are copied next to it), and an HTML report with score heatmaps, power spectral densities, time-domain plots and the parameters used is written; `product.json` carries success, warning and info messages. Use it before Maxwell filtering (MaxFilter/SSS) so that artefacts in bad channels do not spread. It expects Elekta/MEGIN (Neuromag) MEG data that have not already been Maxwell-filtered, and `param_return_scores` must stay `true`.

| | |
|---|---|
| **Inputs** | `neuro/meg/fif` · `neuro/meg/fif-override` (optional) |
| **Outputs** | `neuro/meg/fif-override` · `report/html` |
| **Container** | `brainlife/mne:0.23dev` |
| **Resources** | 1 CPU · 1 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.494](https://doi.org/10.25663/brainlife.app.494) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `fif` | `neuro/meg/fif` | yes | MEG recording (`.fif`) in which to find bad channels. |
| `calibration` | `neuro/meg/fif` | no | Fine-calibration coefficients (`.dat`); machine/site-specific. Passed to MNE as `calibration`. |
| `crosstalk` | `neuro/meg/fif` | no | Cross-talk compensation file (`.fif`). Passed to MNE as `cross_talk`. |
| `headshape` | `neuro/meg/fif` | no | Head-position file (`.pos`); enables movement compensation. Replaced by `headshape_override` when that file exists. |
| `channels` | `neuro/meg/fif` | no | BIDS-compliant channels table (`.tsv`) with a `status` column; the channels it marks `bad` replace the bad channels stored in the `.fif` before detection. |
| `destination` | `neuro/meg/fif` | no | Destination file (`.fif`). Read from `config.json` when present (the registration does not define it; on brainlife.io `destination_override` takes precedence); copied to the output as `destination.fif`, not used by the detection. |
| `headshape_override` | `neuro/meg/fif-override` | no | Head-position file (`.pos`) that overrides `headshape` (e.g. from a head-position App). |
| `destination_override` | `neuro/meg/fif-override` | no | Destination file (`.fif`) that overrides `destination`; copied to the output as `destination.fif`, not used by the detection. |
| `channels_override` | `neuro/meg/fif-override` | no | Channels table (`.tsv`) that overrides `channels`; copied to the output as `channels.tsv`. Read by the helper when present in `config.json`; the registration does not define it. |
| `events` | `neuro/meg/fif` | no | BIDS events table (`.tsv`). Read by the helper when present in `config.json`; copied to the output, not used by the detection. The registration does not define it. |
| `events_override` | `neuro/meg/fif-override` | no | Events table (`.tsv`) that overrides `events`. Read by the helper when present in `config.json`; the registration does not define it. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir_bad_channels` | `neuro/meg/fif-override` (tag `bads_ch`) | `channels.tsv` (BIDS) with the bad channels marked `bad` in the `status` column, plus copies of the optional input files that were given (`crosstalk_meg.fif`, `calibration_meg.dat`, `headshape.pos`, `destination.fif`, `events.tsv`). |
| `out_dir_report` | `report/html` (tag `bads_ch`) | HTML report (`report_bad_channels.html`) with score heatmaps, power spectral densities, time-domain plots of the flagged channels and the parameters used. |

<details>
<summary><b>Parameters</b> (15)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `param_origin` | string or list | `required` | Origin of the internal and external multipolar moment space, in meters: `"auto"`, or three numbers (on brainlife.io a string separated by `, `, e.g. `"0, 0, 0"`; in a local `config.json`, a list of three numbers). Example: `"auto"`. |
| `param_duration` | number | `required` | Duration (s) of the segments into which the data are sliced for processing; may be a float. Example: `5`. |
| `param_min_count` | number | `required` | Minimum number of times a channel must show up as bad in a chunk; an integer. Example: `5`. |
| `param_limit` | number | `required` | Detection limit for noisy segments; smaller values find more bad channels at increased risk of including good ones. Example: `7`. |
| `param_h_freq` | number or null | `required` | Cutoff frequency (Hz) of the low-pass filter applied before processing. Blank or `null` applies no low-pass filter (a warning is added to `product.json`). Example: `40.0`. |
| `param_return_scores` | boolean | `required` | Must be `true`; any other value stops the App with an error (MNE's own default is `false`). |
| `param_int_order` | number | `required` | Order of the internal component of the spherical expansion; an integer. Example: `8`. |
| `param_ext_order` | number | `required` | Order of the external component of the spherical expansion; an integer. Example: `3`. |
| `param_coord_frame` | enum | `required` | Coordinate frame in which the origin is specified: `meg` or `head`. Example: `head`. |
| `param_regularize` | enum | `required` | Basis regularization: `in`, or blank/`null` for none. Example: `in`. |
| `param_ignore_ref` | boolean | `required` | If `true`, do not include reference channels in compensation. Example: `false`. |
| `param_mag_scale` | number or string | `required` | Scale factor that brings the magnetometers to about the same order of magnitude as the gradiometers (T vs T/m): a number, or `"auto"`. Example: `100`. |
| `param_bad_condition` | enum | `required` | How to deal with ill-conditioned SSS matrices: `error`, `warning`, `info` or `ignore`. Example: `error`. |
| `param_skip_by_annotation` | list of strings | `required` | Annotation segments beginning with one of these strings are excluded, and the segments on either side are processed separately. A JSON list locally; on brainlife.io a bracketed string whose items are separated by `, `, e.g. `[edge, bad_acq_skip]`. May be `[]`. Example: `["edge", "bad_acq_skip"]`. |
| `param_extended_proj` | list | `required` | Empty-room projection vectors used to extend the external SSS basis (eSSS). The App only converts the empty list (`[]`, or the string `"[]"` of brainlife.io); keep it empty. |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

1. Open the App at [doi.org/10.25663/brainlife.app.494](https://doi.org/10.25663/brainlife.app.494).
2. Select a `neuro/meg/fif` dataset: it provides the input `fif` and, when present in the dataset, the optional `calibration`, `crosstalk`, `channels` and `headshape`. Optionally also select a `neuro/meg/fif-override` dataset, which provides `headshape_override` and `destination_override`.
3. Set the detection parameters (see below) or keep the pre-filled values.
4. Press **Execute**.
5. The `channels.tsv` with the bad channels marked (and the copies of the optional input files) is saved to your project as a `neuro/meg/fif-override` dataset (tag `bads_ch`), and the HTML report as a `report/html` dataset.

### Locally

You need Singularity/Apptainer, which pulls the image `brainlife/mne:0.23dev` named in `main`.

1. Clone the App with its `brainlife_apps_helper` submodule:

   ```bash
   git clone --branch v1.0 --recurse-submodules https://github.com/BrainlifeMEEG/bad-channels.git
   cd bad-channels
   ```

2. Create a `config.json` (start from `config.json.example`) with the input paths and the parameters. Optional files that you do not have are set to `null`; every `param_*` key must be present:

   ```bash
   cat > config.json <<'EOF'
   {
       "fif": "/path/to/sub-01_task-example_raw.fif",
       "calibration": "/path/to/sss_cal.dat",
       "crosstalk": null,
       "headshape": null,
       "channels": null,
       "destination": null,
       "param_origin": "auto",
       "param_return_scores": true,
       "param_limit": 7,
       "param_duration": 5,
       "param_min_count": 5,
       "param_int_order": 8,
       "param_ext_order": 3,
       "param_coord_frame": "head",
       "param_regularize": "in",
       "param_ignore_ref": false,
       "param_bad_condition": "error",
       "param_mag_scale": 100.0,
       "param_skip_by_annotation": ["edge", "bad_acq_skip"],
       "param_h_freq": 40.0,
       "param_extended_proj": []
   }
   EOF
   ```

3. Run the App:

   ```bash
   ./main
   ```

   `main` creates `out_dir_bad_channels/` and `out_dir_report/`, runs `find_bad_channels.py` in the container and removes the temporary `bids/` folder afterwards. `product.json` is written to the current directory.

## Configuration Parameters

The code applies no default: `find_bad_channels.py` reads every `param_*` key directly, so each of them must be present in `config.json` (a missing key stops the App with an error). A blank value (`""`) is converted to `None` before use; this is intended for the two optional parameters `param_h_freq` (no low-pass filter) and `param_regularize` (no regularization), so leave the others filled. The example values below are those of `config.json.example` (the values pre-filled on brainlife.io are the same, except that `param_mag_scale` is the string `"100"`, `param_skip_by_annotation` is `[edge, bad acq skip]` (with spaces, which does not match the `bad_acq_skip` annotation name used by the code and the example) and `param_extended_proj` is the string `[]`). The file inputs (`fif`, `calibration`, `crosstalk`, `headshape`, `channels`, `destination` and the `*_override` keys) are described under Inputs above.

| key | type | default | description |
|---|---|---|---|
| `param_origin` | string or list | `required` | Origin of the internal and external multipolar moment space, in meters: `"auto"`, or three numbers (on brainlife.io a string separated by `, `, e.g. `"0, 0, 0"`; in a local `config.json`, a list of three numbers). Example: `"auto"`. |
| `param_duration` | number | `required` | Duration (s) of the segments into which the data are sliced for processing; may be a float. Example: `5`. |
| `param_min_count` | number | `required` | Minimum number of times a channel must show up as bad in a chunk; an integer. Example: `5`. |
| `param_limit` | number | `required` | Detection limit for noisy segments; smaller values find more bad channels at increased risk of including good ones. Example: `7`. |
| `param_h_freq` | number or null | `required` | Cutoff frequency (Hz) of the low-pass filter applied before processing. Blank or `null` applies no low-pass filter (a warning is added to `product.json`). Example: `40.0`. |
| `param_return_scores` | boolean | `required` | Must be `true`; any other value stops the App with an error (MNE's own default is `false`). |
| `param_int_order` | number | `required` | Order of the internal component of the spherical expansion; an integer. Example: `8`. |
| `param_ext_order` | number | `required` | Order of the external component of the spherical expansion; an integer. Example: `3`. |
| `param_coord_frame` | enum | `required` | Coordinate frame in which the origin is specified: `meg` or `head`. Example: `head`. |
| `param_regularize` | enum | `required` | Basis regularization: `in`, or blank/`null` for none. Example: `in`. |
| `param_ignore_ref` | boolean | `required` | If `true`, do not include reference channels in compensation. Example: `false`. |
| `param_mag_scale` | number or string | `required` | Scale factor that brings the magnetometers to about the same order of magnitude as the gradiometers (T vs T/m): a number, or `"auto"`. Example: `100`. |
| `param_bad_condition` | enum | `required` | How to deal with ill-conditioned SSS matrices: `error`, `warning`, `info` or `ignore`. Example: `error`. |
| `param_skip_by_annotation` | list of strings | `required` | Annotation segments beginning with one of these strings are excluded, and the segments on either side are processed separately. A JSON list locally; on brainlife.io a bracketed string whose items are separated by `, `, e.g. `[edge, bad_acq_skip]`. May be `[]`. Example: `["edge", "bad_acq_skip"]`. |
| `param_extended_proj` | list | `required` | Empty-room projection vectors used to extend the external SSS basis (eSSS). The App only converts the empty list (`[]`, or the string `"[]"` of brainlife.io); keep it empty. |

This list, along with the example values, corresponds to the parameters of the MNE-Python 0.22.0 `find_bad_channels_maxwell` function (except for `return_scores`).

## Technical Details

- **Method**: `mne.preprocessing.find_bad_channels_maxwell` (SSS-based automated detection of noisy and flat channels), run on a copy of the data: the recording itself is not Maxwell-filtered.
- **Guard**: the App raises an error if the input has already been processed with Maxwell filtering (SSS/tSSS), since this detection must not be run on already-filtered data.
- **Bad channels**: a `channels.tsv` given as input must be BIDS-compliant and contain a `status` column. The channels it marks `bad` replace the bad channels stored in the `.fif`, with a warning in `product.json` when the two differ. Without a `channels.tsv`, a temporary BIDS dataset (`bids/`, written with `mne_bids.write_raw_bids`) is created only to obtain a BIDS `channels.tsv`, and removed afterwards by `main`. The automatically detected channels are then marked `bad` in that table.
- **Pass-through files**: the optional calibration, cross-talk, head-position, destination and events files that are given are copied into `out_dir_bad_channels/` so that a downstream pipeline step can pick them up. Of these, only the calibration, cross-talk and head-position files are used by the detection. The optional `events` key (and the `channels_override` and `events_override` keys) are read by the shared helper when present in `config.json`; the registration does not define them.
- **Report**: data information, noisy- and flat-channel score heatmaps (gradiometers), power spectral densities of gradiometers and magnetometers before and after removing the detected channels, time-domain plots of randomly chosen gradiometers together with the detected channels (only when some were found), and a table of the parameter values and the MNE version used.
- **`product.json`**: success, warning and info messages for the Brainlife.io UI. The info message reminds that the detection is not fully reliable and that the signals should be checked visually.

## Limitations

- The entry script is `find_bad_channels.py` (called by `main`), and the helper functions live in the `brainlife_apps_helper` git submodule. This App has not been migrated to the `main.py` / `brainlife_utils` structure of the newer Apps.
- The script uses the older `Report.add_*_to_section` and `plot_raw_psd` APIs of the MNE version shipped in the `brainlife/mne:0.23dev` image.
- The detection is not fully reliable: check the signals visually before the next preprocessing step.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Detect Bad Channels Using Maxwell Filtering. brainlife.io App. [doi:10.25663/brainlife.app.494](https://doi.org/10.25663/brainlife.app.494)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Taulu S, Kajola M. Presentation of electromagnetic multichannel data: The signal space separation method. *Journal of Applied Physics* 97 (2005). [doi:10.1063/1.1935742](https://doi.org/10.1063/1.1935742)
- Taulu S, Simola J. Spatiotemporal signal space separation method for rejecting nearby interference in MEG measurements. *Physics in Medicine and Biology* 51 (2006). [doi:10.1088/0031-9155/51/7/008](https://doi.org/10.1088/0031-9155/51/7/008)
- Appelhoff S, Sanderson M, Brooks T, et al. MNE-BIDS: Organizing electrophysiological data into the BIDS format and facilitating their analysis. *Journal of Open Source Software* 4:1896 (2019). [doi:10.21105/joss.01896](https://doi.org/10.21105/joss.01896)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Aurore Bussalb (https://github.com/abussalb)

**Contributors**

- Maximilien Chaumon (https://github.com/dnacombo)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2021 AuroreBussalb. Licensed under the MIT License, see [LICENSE](LICENSE).
