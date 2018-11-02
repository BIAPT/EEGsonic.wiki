## Problem Formulation
Same instructions as fp_wpli, but using dPLI instead of PLI.  Same output to OSC every 10 seconds. 
> We are interested in how the midline frontoparietal wPLI and lateral frontoparietal wPLI change with consciousness (midline functional connectivity is more connected to internal/self awareness, while lateral functional connectivity is more connected to awareness of the external environment).  
> Using a **10-second window of EEG** from these electrodes:

> **Midline:**
> **For the EGI system, use the EEG data from 6 electrodes around Fz (electrodes 4, 10, 11, 16, 18, 19) and 5 electrodes around Pz (electrodes 61, 62, 67, 72, 77, 78).**
> **For the DSI-24 system, use the EEG data from 3 frontal electrodes (F3, Fz, F4) and 3 parietal electrodes (P3, Pz, P4).**

> **Lateral:**
> **For the EGI system use EEG data from electrodes: lateral frontal (27, 33, 34, 116, 122, 123) and lateral parietal (51, 58, 59, 96, 97, 101)**
> **For the DSI-24 system, use the EEG data from lateral frontal (F7, F8) and lateral parietal (P7, P8).**

> We will need to test the next part to see if it is feasible in real-time, but ideally: **shuffle the data ~10 times to develop an approximate surrogate wPLI.  Find the average surrogate wPLI, subtract it from the calculated wPLI.**  
> Average surrogate-corrected frontoparietal PLI values for all midline electrodes, and lateral electrodes.  Output these two values to OSC every 10 seconds. 
 
## Input Processing
This analysis technique is highly similar to the frontoparietal_wPLI one. For a detailed over view please see here: [fp_wpli](https://github.com/BIAPT/EEGsonic/wiki/Frontal-Parietal-weighted-Phase-Lag-Index).
The window size,the channels for the midline/lateral channels and the inputs for the surrogates (number and p values) are all variable. There is also a surrogate data analysis switch that will either do p values testing (switch ticked) or only do a subtraction of the surrogates.

![](https://github.com/BIAPT/EEGsonic/blob/master/media/fp_dpli.png)
## Algorithm Implementation (high level)
The analysis technique header looks like this:
```
[avg_dpli_midline,avg_dpli_lateral] = fp_dpli(eeg_data,eeg_info,parameters,midline_mask,lateral_mask)
```
where midline and lateral mask are boolean masks used to select only the relevant channels.
Both avg_dpli values are singular and will serve as the input for the OSC receivers.

In a first step I use the masks to select only the right channels:
```
%% Use the boolean mask to get relevant data
    midline_eeg = eeg_data(midline_mask == 1,:);
    lateral_eeg = eeg_data(lateral_mask == 1,:);
```
Then I calculate the dPLI for the midline and lateral channels:
```
%% Calculate dPLI
    midline_dpli = dpli(midline_eeg,eeg_info,parameters);
    lateral_dpli = dpli(lateral_eeg,eeg_info,parameters);
```
I finally average the values and return from this function:
```
%% Calculate the average for the midline and lateral electrodes
    avg_dpli_midline = mean2(midline_dpli);
    avg_dpli_lateral = mean2(lateral_dpli);
```

### Algorithm Implementation (low level)

## OSC Output and Format