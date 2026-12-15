[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001663-blue)](https://doi.org/10.82901/nemar.nm001663)

Raw EEG subset from the motivational Go/NoGo study: 32 complete BrainVision recordings from version 1 of the Radboud source release, retained at the acquisition rate of 500 Hz.

# Frontal network dynamics reflect neurocomputational mechanisms for reducing maladaptive biases in motivated action

Source title: Frontal network dynamics reflect neurocomputational mechanisms for reducing maladaptive biases in motivated action
Dataset DOI: https://doi.org/10.34973/tdm3-2w47
Pinned source: https://data.ru.nl/collections/di/dccn/DSC_3017033.03_624/1
License: CC-BY-4.0.

The paper reports 34 participants; this release includes the 32 complete EEG recordings available in the version 1 manifest, with unavailable recordings omitted. The source manifest contains 33 header/marker pairs but only 32 EEG binaries. The unpaired pavEEG_s044.vhdr and pavEEG_s044.vmrk are omitted because pavEEG_s044.eeg is absent from that manifest. The source manifest has no raw recording for source participant 032. No signals are invented for either missing recording. The paper reports exclusion of four noisy participants from its analyses; this raw subset retains every complete deposited recording rather than recreating that analysis subset. Subject labels follow the explicit source recording identifiers without merging or splitting people.

The task label motivationalgonogo names the motivational Go/NoGo learning task in the source README and paper. Recordings contain the source experimental sequence; trials and task repetitions are not divided into invented sessions or runs. All 124913 original Stimulus marker codes, positions and sizes are retained losslessly in the BIDS events tables. Marker files retain only New Segment entries. Every event has source type Stimulus; the source zero-based sample equals round(onset * 500), and source marker size equals round(duration * 500). This avoids redundant marker storage while preserving the complete event sequence. New Segment absolute dates and header comments are removed. No acquisition dates, subject demographics or source directory crosswalk is included.

There are 64 stored channels per recording: 60 EEG and four EOG channels. Channel identifiers 1 through 64 remain exactly as deposited. The source preprocessing script identifies 61/62 as vertical EOG and 63/64 as horizontal EOG. The paper describes 65 channels including the online reference; the deposited binary contains 64 channels and does not contain a separate online-reference waveform. The online reference is the left mastoid. Source header units are microvolts and calibration is retained. Signal samples are copied without filtering, re-referencing, resampling, interpolation or channel swaps. Source preprocessing instructions describe later channel swaps for certain recordings; these are not applied to this raw conversion. The processed analysis data described in the paper are not substituted for these raw signals.

Header-measured recording duration totals 31.977533333 hours across 32 recordings. Binary SHA256 values were verified against the source manifest, and all 32 recording MD5 hashes are distinct.

Scope: 32 complete EEG/header/marker triplets from the source raw directory are converted. The other 375 manifest entries are omitted: the unpaired header/marker pair, behavioural MATLAB data and logs, analysis code and intermediate data, stimulus images and presentation files, workspace and supporting documents. Original source directories, MATLAB files, documents and images are not included. This is an EEG subset of the source release: its manifest lists 471 entries, while the catalog reports 472 files including the manifest itself. The manifest is also omitted from the BIDS tree.

Ethics, verbatim from the associated paper:
All procedures were approved by the local ethics committee (CMO/METC Arnhem Nijmegen: CMO2014/288) and performed in accordance with the Helsinki Declaration of 1975. Subjects signed informed consent prior to participation.

Quality control: derivatives/neuralreport/ contains the generated light-tier NeuralReport summary and self-contained HTML report for the converted subset.
