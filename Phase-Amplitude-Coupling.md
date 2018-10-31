## Problem Formulation
Using a **30-second window of EEG** from these electrodes:
**-	For the EGI system, use the EEG data from 6 electrodes around Fz (electrodes 4, 10, 11, 16, 18, 19) and 5 electrodes around Pz (electrodes 61, 62, 67, 72, 77, 78).  **
**-	For the DSI-24 system, use the EEG data from 3 frontal electrodes (F3, Fz, F4) and 3 parietal electrodes (P3, Pz, P4).  **
Extract the **extra low-frequency (0.1 to 1 Hz)** and **alpha (8-13 Hz) oscillations**.  Use a Hilbert transform to calculate instantaneous phase and amplitude within each bandwidth.  Use the PAC code you have implemented in EEGapp to construct a phase-amplitude modulgram, assigning each temporal sample to one of n = 18 equally spaced phase bins.  
In order to determine if we have “trough-max” or “peak-max” coupling, for each of the 11 electrodes, calculate the ratio of the PAC from the trough (-π/2 to π/2) and from the peak (-2 π to -3 π/2 PLUS 3 π/2 to 2 π).  
Average the peak / trough ratio for all frontal electrodes, and for all parietal electrodes.
Output the 2 averages every 30 seconds to OSC.
## Input Processing
The window size and the two frequencies are editable as well as the electrodes for the frontal and parietal region.

![](https://github.com/BIAPT/EEGsonic/blob/master/media/phase_amplitude_coupling.png)

## Algorithm Implementation (high level)
The header look like this:

`[rpt_frontal,rpt_parietal] = phase_amplitude_coupling(eeg_data,eeg_info,parameters,frontal_mask,parietal_mask)`

Where the frontal and parietal mask are used to select the right channels.
First I set up the variables:
```
%%  Setting the variables
number_bins = 18;
sampling_rate = eeg_info.sampling_rate;
low_frequency_bandwith = parameters.extra_low_frequency.bandwith;
high_frequency_bandwith = parameters.high_frequency.bandwith;
```
Then I calculate the modulogram for both the frontal and parietal channels. To simplify the code I use helper functions (see the low level implementation). In a first step I extract the low and high frequency oscillation using extract_lfo_hfo and then I calculate the modulogram.
```
%% Calculate Modulogram (Frontal)
    frontal_eeg = eeg_data(frontal_mask == 1,:);
    number_channels_frontal = size(frontal_eeg,1);
    [lfo_phase_frontal,hfo_amplitude_frontal] = extract_lfo_hfo(frontal_eeg,sampling_rate,...,
                                                low_frequency_bandwith,high_frequency_bandwith);
    [modulogram_frontal] = calculate_modulogram(number_bins,lfo_phase_frontal,hfo_amplitude_frontal,...,
                                                number_channels_frontal);
 
```
I do the same for the Parietal channels
```
%% Calculate Modulogram (Parietal)
    parietal_eeg = eeg_data(parietal_mask == 1,:);
    number_channels_parietal = size(parietal_eeg,1);
    [lfo_phase_parietal,hfo_amplitude_parietal] = extract_lfo_hfo(parietal_eeg,sampling_rate,...,
                                                  low_frequency_bandwith,high_frequency_bandwith);
    [modulogram_parietal] = calculate_modulogram(number_bins,lfo_phase_parietal,hfo_amplitude_parietal,...,
                                                 number_channels_parietal);
```
## Algorithm Implementation (low level)
## OSC Output and Format