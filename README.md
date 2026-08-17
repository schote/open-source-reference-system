# Open Source Reference System

This repository supplies the reconstruction of quantitative data, system characterization and simulation for the Open Source Reference System using Jupyter notebooks.

## Contents

The data which is required to run the notebooks is publicly available on [zenodo](https://doi.org/10.5281/zenodo.21807140).

    Herthum, H.& Schote, D. (2026). OSI²ONE Low-field MRI Reference System Data (Version Version v1) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.21807140

You do not need to manually download it, data is obtained using `zenodo_get` within the notebook. The dataset contains low-field MRI phantom measurements using a commercial CaliberMRI phantom and the open source OSI²ONE Hello World phantom. It also contains the digital CaliberMRI phantom which is used for simulations. Addition information can be found [here](https://gitlab.com/osii/phantoms/digital-phantom/-/tree/main?ref_type=heads).

In the `src/` directory contains all the notebooks, each of which can be executed in the browser using google colab:

| Notebook | Open in Colab |
| --- | --- |
| [T1 mapping](/src/notebook_t1_mapping.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/schote/open-source-reference-system/blob/main/src/notebook_t1_mapping.ipynb) |
| [T2 mapping](/src/notebook_t2_mapping.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/schote/open-source-reference-system/blob/main/src/notebook_t2_mapping.ipynb) |
| [B0 mapping](/src/b0_mapping.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/schote/open-source-reference-system/blob/main/src/b0_mapping.ipynb) |
| [Noise level calculation](/src/noise_level_calculation.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/schote/open-source-reference-system/blob/main/src/noise_level_calculation.ipynb) |
| [Simulation of T2 mapping](/src/notebook_simulate_t2_mapping.ipynb) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/schote/open-source-reference-system/blob/main/src/notebook_simulate_t2_mapping.ipynb) |

The simulation is done with [MRzero](https://mrsources.github.io/MRzero-Core/) and all the reconstructions are implemented with [MRpro](https://www.mrpro.rocks/) which reads in ISMRMRD files and  can be found [here](/src/). 



The sequences are based on 3D spin echo acquisitions with different encoding schemes for variable inversion times (T1 mapping), echo times (T2 mapping), and echo shifts (B0 mapping). The sequences were developed in Pypulseq and are available as .seq files in the Zenodo repository. Sequence parameters are given in the .seq files. The sequences can be executed on a low-field scanner using the [Nexus Console](https://gitlab.com/osii/console/nexus-console). 

Further experimental details are given in: *TODO: link publication*.


## PyPulseq system specifications
```
system = Opts(
    rf_dead_time=20e-6,
    rf_ringdown_time=30e-6,
    grad_raster_time=1e-6,
    rf_raster_time=1e-6,
    block_duration_raster=1e-6,
    adc_raster_time=1e-6,
    max_grad= 250e3,
    max_slew=25,
    slew_unit='T/m/s',
    B0=50e-3,
    gamma=42.576e6,
    adc_dead_time=500e-6,
)
```


## Contacts
David Schote (david.schote@ptb.de, first author)
Helge Herthum (helge.herthum@charite.de, first author)  
Lukas Winter (lukas.winter@ptb.de, project lead)

To join the development...

- join us on [Matrix](https://matrix.to/#/#osii:matrix.org),  
- add an issue or  
- file a merge request directly.

## Acknowledgements
The project (22HLT02 A4IM) has received funding from the European Partnership on Metrology, co-financed by the European Union's Horizon Europe Research and Innovation Programme and by the Participating States.

This work is supported by the Open Source Imaging Initiative (OSI²), https://www.opensourceimaging.org

## License and Liability
This is an open source hardware project licensed under the CERN Open Hardware License Version 2 - Weakly Reciprocal. For more information please check [LICENSE](LICENSE) and [DISCLAIMER](DISCLAIMER.pdf).

## Project status
Finished
