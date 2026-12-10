# ECGFounder pretraining for angiographic OMI

Reproducibility materials for manuscript **AIEMED-D-26-00098**, “Incremental value of ECG pretraining for detecting angiographically defined occlusion myocardial infarction: a retrospective single-centre matched-architecture evaluation.”

## Download and check the results

[Download the reproducibility package](./ecg-omi-pretraining-reproducibility.zip). Extract the ZIP, open the extracted repository folder, and run:

```sh
python3 scripts/check_released_results.py
```

The package contains the study code, patient split and training-subset assignments, aggregate results, and a script that recomputes the primary AUROC point estimate and checks the reported operating-point counts. Its README lists the files and explains which inputs are needed for a full rerun.

The study uses the [public Chongqing ECG dataset](https://doi.org/10.6084/m9.figshare.29925314) and the [original ECGFounder checkpoint](https://huggingface.co/PKUDigitalHealth/ECGFounder/tree/d9b1793951b2342f5f7e84f1ac03cd37f8a08724). The package provides checksums for the study-trained checkpoints. The study-trained weight files are not included.

See [SHA256SUMS.txt](./SHA256SUMS.txt) to verify the ZIP download.
