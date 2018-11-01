## Problem Formulation
We are interested in how the midline frontoparietal wPLI and lateral frontoparietal wPLI change with consciousness (midline functional connectivity is more connected to internal/self awareness, while lateral functional connectivity is more connected to awareness of the external environment).  
Using a **10-second window of EEG** from these electrodes:

**Midline:**
**For the EGI system, use the EEG data from 6 electrodes around Fz (electrodes 4, 10, 11, 16, 18, 19) and 5 electrodes around Pz (electrodes 61, 62, 67, 72, 77, 78).**
**For the DSI-24 system, use the EEG data from 3 frontal electrodes (F3, Fz, F4) and 3 parietal electrodes (P3, Pz, P4).**

**Lateral:**
**For the EGI system use EEG data from electrodes: lateral frontal (27, 33, 34, 116, 122, 123) and lateral parietal (51, 58, 59, 96, 97, 101)**
**For the DSI-24 system, use the EEG data from lateral frontal (F7, F8) and lateral parietal (P7, P8).**

For each window, calculate the wPLI for all combinations of frontal to parietal electrodes for the midline, and all frontal to parietal electrodes for lateral.  
We will need to test the next part to see if it is feasible in real-time, but ideally: **shuffle the data ~10 times to develop an approximate surrogate wPLI.  Find the average surrogate wPLI, subtract it from the calculated wPLI.**  
Average surrogate-corrected frontoparietal PLI values for all midline electrodes, and lateral electrodes.  Output these two values to OSC every 10 seconds. 

## Input Processing
The window size,the channels for the midline/lateral channels and the inputs for the surrogates (number and p values) are all variable. There is also a surrogate data analysis switch that will either do p values testing (switch ticked) or only do a subtraction of the surrogates.

![](https://github.com/BIAPT/EEGsonic/blob/master/media/fp_wpli.png)
## Algorithm Implementation (high level)
The function header looks like this:
```
[avg_pli_midline,avg_pli_lateral] = fp_wpli(eeg_data,eeg_info,parameters,midline_mask,lateral_mask)
```
The midline and lateral mask are both boolean masks that are used to select only the channels we need. Both output values for avg_pli are singular value. The first part of the algorithm is about filtering the EEG data to keep only the relevant channels:
```
%% Use the boolean mask to get relevant data
    midline_eeg = eeg_data(midline_mask == 1,:);
    lateral_eeg = eeg_data(lateral_mask == 1,:);
```
After that I calculate the wPLI for the midline and lateral channels:
```
%% Calculate the wPLI
    midline_wpli = wpli(midline_eeg,eeg_info,parameters);
    lateral_wpli = wpli(lateral_eeg,eeg_info,parameters);
```
Finally I average the midline and lateral channels respectively.
```
 %% Calculate the average for the midline and lateral electrodes
    avg_pli_midline = mean2(midline_wpli);
    avg_pli_lateral = mean2(lateral_wpli);
```
These two singular values will then be outputed to the OSC receivers

## Algorithm Implementation (low level)

## OSC Output and Format