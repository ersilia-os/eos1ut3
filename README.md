# USR descriptors with pharmacophoric constraints

Describes molecular shape together with pharmacophoric character in 60 numbers, extending Ultrafast Shape Recognition so that atoms are no longer treated as interchangeable. Schreyer and Blundell noted that plain USR can screen millions of compounds but cannot tell apart molecules of similar shape bearing different functionality, so they added twelve further moments each for hydrophobic, aromatic, hydrogen bond donor and acceptor atoms, which gave the best enrichment of all methods tested on DUD-E. Values follow the single energy-minimised conformer generated here from the input structure.

This model was incorporated on 2023-11-28.
Last packaged on 2026-08-31.

## Information
### Identifiers
- **Ersilia Identifier:** `eos1ut3`
- **Slug:** `molfeat-usrcat`

### Domain
- **Task:** `Representation`
- **Subtask:** `Featurization`
- **Biomedical Area:** `Any`
- **Target Organism:** `Any`
- **Tags:** `Descriptor`, `Embedding`

### Input
- **Input:** `Compound`
- **Input Dimension:** `1`

### Output
- **Output Dimension:** `60`
- **Output Consistency:** `Fixed`
- **Interpretation:** 60 shape and pharmacophore moments computed from a single energy-minimised conformer generated from the input structure.

Below are the **Output Columns** of the model:
| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| feat_00 | float | high | USRCAT feature index 0 |
| feat_01 | float | high | USRCAT feature index 1 |
| feat_02 | float | high | USRCAT feature index 2 |
| feat_03 | float | high | USRCAT feature index 3 |
| feat_04 | float | high | USRCAT feature index 4 |
| feat_05 | float | high | USRCAT feature index 5 |
| feat_06 | float | high | USRCAT feature index 6 |
| feat_07 | float | high | USRCAT feature index 7 |
| feat_08 | float | high | USRCAT feature index 8 |
| feat_09 | float | high | USRCAT feature index 9 |

_10 of 60 columns are shown_
### Source and Deployment
- **Source:** `Local`
- **Source Type:** `External`
- **DockerHub**: [https://hub.docker.com/r/ersiliaos/eos1ut3](https://hub.docker.com/r/ersiliaos/eos1ut3)
- **Docker Architecture:** `AMD64`, `ARM64`
- **S3 Storage**: [https://ersilia-models-zipped.s3.eu-central-1.amazonaws.com/eos1ut3.zip](https://ersilia-models-zipped.s3.eu-central-1.amazonaws.com/eos1ut3.zip)
- **Apptainer**: [https://models-sif.s3.eu-north-1.amazonaws.com/eos1ut3_v2.sif](https://models-sif.s3.eu-north-1.amazonaws.com/eos1ut3_v2.sif)

### Resource Consumption
- **Model Size (Mb):** `1`
- **Environment Size (Mb):** `6425`
- **Image Size (Mb):** `5639.48`

**Computational Performance (seconds):**
- 10 inputs: `38.57`
- 100 inputs: `39.91`
- 10000 inputs: `911.02`

### References
- **Source Code**: [https://molfeat.datamol.io/featurizers/usrcat](https://molfeat.datamol.io/featurizers/usrcat)
- **Publication**: [https://doi.org/10.1186/1758-2946-4-27](https://doi.org/10.1186/1758-2946-4-27)
- **Publication Type:** `Peer reviewed`
- **Publication Year:** `2012`
- **Ersilia Contributor:** [GemmaTuron](https://github.com/GemmaTuron)

### License
This package is licensed under a [GPL-3.0](https://github.com/ersilia-os/ersilia/blob/master/LICENSE) license. The model contained within this package is licensed under a [Apache-2.0](LICENSE) license.

**Notice**: Ersilia grants access to models _as is_, directly from the original authors, please refer to the original code repository and/or publication if you use the model in your research.


## Use
To use this model locally, you need to have the [Ersilia CLI](https://github.com/ersilia-os/ersilia) installed.
The model can be **fetched** using the following command:
```bash
# fetch model from the Ersilia Model Hub
ersilia fetch eos1ut3
```
Then, you can **serve**, **run** and **close** the model as follows:
```bash
# serve the model
ersilia serve eos1ut3
# generate an example file
ersilia example -n 3 -f my_input.csv
# run the model
ersilia run -i my_input.csv -o my_output.csv
# close the model
ersilia close
```

## About Ersilia
The [Ersilia Open Source Initiative](https://ersilia.io) is a tech non-profit organization fueling sustainable research in the Global South.
Please [cite](https://github.com/ersilia-os/ersilia/blob/master/CITATION.cff) the Ersilia Model Hub if you've found this model to be useful. Always [let us know](https://github.com/ersilia-os/ersilia/issues) if you experience any issues while trying to run it.
If you want to contribute to our mission, consider [donating](https://www.ersilia.io/donate) to Ersilia!
