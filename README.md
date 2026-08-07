## Name
Reconstruction of quantitative data from the Open Source Reference System.

## Description
This project supplies the reconstruction of quantitative data from the Open Source Reference System using Jupyter notebooks. T1 mapping is illustrated [here](/src/notebook_t1_mapping.ipynb). T2 mapping is illustrated [here](/src/notebook_t2_mapping.ipynb) and B0 mapping is illustrated [here](/src/b0_mapping.ipynb). In addition we created a digital phantom and used MRzero ([link](https://mrsources.github.io/MRzero-Core/)) for MRI simulations. The simulation framework with subsequent MRpro ([link](https://www.mrpro.rocks/)) can be found [here](/src/). The digital phantom is further described here ([link](https://gitlab.com/osii/phantoms/digital-phantom/-/tree/main?ref_type=heads).

Data from the phantom measurements using a commercial CaliberMRI phantom can be downloaded from Zenodo (here: link).

The sequences are based on 3D turbo spin echo acquisitions with different encoding schemes for variable inversion times (T1 mapping), echo times (T2 mapping), and echo shifts (B0 mapping). The sequences were developed in Pypulseq and are available as .seq files in the Zenodo repository. Sequence parameters are given in the .seq files. The sequences can be executed on a low-field scanner using the [Nexus Console](https://gitlab.com/osii/console/nexus-console). 

Further experimental details are given in: link to publication.

### PyPulseq system specifications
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
)
```

### Contacts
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
