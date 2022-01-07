Welcome to the NOVACProgram wiki!


## Supported spectrometer models
The following is the list of spectrometers currently supported inherently by the NovacProgram.
The maximum possible intensity of a given spectrum is given by the combination of _Single readout maximum intensity_ and _Averages spectra_. If _Averages spectra_ is true the maximum possible intensity will be the same as the _Single readout maximum intensity_. If _Averages spectra_ is false the maximum possible intensity will be the number of readouts times the _Single readout maximum intensity_. 

| Name          | Pixels        | Single readout maximum intensity |  Averages spectra |
| ------------- |-------------:| -----:|-----:|
| S2000 | 2048 | 4095 | false |
| USB2000 | 2048 | 4095 | false |
| USB2000+ | 2048 | 65535 | false |
| USB4000 | 2048 | 65535 | false |
| HR2000 | 2048 | 4095 | false |
| HR4000 | 2048 | 16535 | false |
| QE65000 | 1024 | 65535 | false |
| MAYAPRO | 2048 | 65535 | false |
| AVASPEC | 2048 | 16383 | false |
| FLAME | 2048 | 65536 | true? |