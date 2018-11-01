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
The high level code is calling upon the wpli function to calculate the weighted pli. 
### Weighted Phase Lag Index
This function header looks like this:
```
[corrected_wpli] = wpli(eeg_data,eeg_info,parameters)
```
In a first step I setup the variables I need for the calculations:
```
%% Seting up variables
    number_surrogates = parameters.number_surrogates;
    number_channels = size(eeg_data,1);
   
    surrogates_wpli = zeros(number_surrogates,number_channels,number_channels);
    eeg_data = eeg_data';
```
Then I calculated the uncorrected wPLI with the function w_PhaseLagIndex:
```
%% Calculate wPLI
    uncorrected_wpli = w_PhaseLagIndex(eeg_data); % uncorrected
    uncorrected_wpli(isnan(uncorrected_wpli)) = 0; %Have to do this otherwise NaN break the code 
```
After that I generate a number of surrogates wPLI using the w_PhaseLagIndex_surrogate function:
```
%% Generate Surrogates
    for index = 1:number_surrogates
        surrogates_wpli(index,:,:) = w_PhaseLagIndex_surrogate(eeg_data);
    end
```
Finally I acquire and return the corrected wPLI using the get_corrected_wpli function that follows:
```
%% Correct the wPLI (either by substracting or doing a p test)
    corrected_wpli = get_corrected_wpli(uncorrected_wpli,surrogates_wpli,parameters);
```
### Get Corrected Weighted Phase Lag Index
The function header looks like this:
```
[corrected_wpli] = get_corrected_wpli(uncorrected_wpli,surrogates_wpli,parameters)
```
This function is divided into two flow; either the user wants to correct the wPLI with p values or with a simple substraction. This is given by parameters.is_surrogates.
```
    is_surrogates = parameters.is_surrogates;
```
Once this is known we enterr the if statements:
```
    if(is_surrogates)
      ***DO P VALUES THRESHOLDING***
    else
        % Here we simply substract the surrogates wPLI from the uncorrected
        % wPLi
        corrected_wpli = uncorrected_wpli - squeeze(mean(surrogates_wpli,1));
        corrected_wpli(corrected_wpli<0) = 0;
    end
```
For clarity I removed the code in the if statement and will present it now. We test each cell in the uncorrected matrix with the X surrogates by using signrank. If the p value is smaller than our threshold then we set this part of the matrix to be the uncorrected wPLI - the median of the uncorrected wPLI. Otherwise we leave that cell to 0.:
```
            p_value = parameters.p_value;
            %Here we compare the calculated dPLI versus the surrogate
            %and test for significance

            corrected_wpli = zeros(size(uncorrected_wpli));
            for m = 1:length(uncorrected_wpli)
                for n = 1:length(uncorrected_wpli)
                    test = surrogates_wpli(:,m,n);
                    p = signrank(test, uncorrected_wpli(m,n));       
                    if p < p_value
                        if uncorrected_wpli(m,n) - median(test) > 0 %Special case to make sure no PLI is below 0
                            corrected_wpli(m,n) = uncorrected_wpli(m,n) - median(test);
                        end
                    end          
                end
            end

```
## OSC Output and Format
The base message for the OSC receivers is the following:
```
osc_base_string = "/fp_wpli/";
```
Then we append the singular values for the midline and lateral wPLI:
```
    avg_pli_midline_osc = osc_base_string + "avg_pli_midline " + num2str(avg_pli_midline);
    avg_pli_lateral_osc = osc_base_string + "avg_pli_lateral " + num2str(avg_pli_lateral);
```
This translate to the following two messages:

/fp_wpli/avg_pli_midline X1

/fp_wpli/avg_pli_lateral X2

Where X1 and X2 are both floating point numbers.