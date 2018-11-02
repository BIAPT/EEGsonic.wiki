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

## Algorithm Implementation (low level)
### directed Phase Lag Index
The function header looks like this:
```
[corrected_dpli] = dpli(eeg_data,eeg_info,parameters)
```
In a first step I setup my variables:
```
%% Seting up variables
    number_surrogates = parameters.number_surrogates;
    number_channels = size(eeg_data,1);
    surrogates_dpli = zeros(number_surrogates,number_channels,number_channels);
    eeg_data = eeg_data';
```
I then calculate the dPLI using another d_PhaseLagIndex that is provided (see EEGapp):
```
%% Calculate dPLI
    uncorrected_dpli = d_PhaseLagIndex(eeg_data); % uncorrected
    uncorrected_dpli(isnan(uncorrected_dpli)) = 0.5; %Have to do this otherwise NaN break the code
```
I then generate the necessary amount of surrogates dPLI using d_PhaseLagIndex_surrogate (see EEGapp):
```
%% Generate Surrogates
    for index = 1:number_surrogates
        surrogates_dpli(index,:,:) = d_PhaseLagIndex_surrogate(eeg_data);
    end
```
Finally I generate the corrected dPLI using another low level function:
```
%% Correct the dPLI
    corrected_dpli = get_corrected_dpli(uncorrected_dpli,surrogates_dpli,parameters);
```
### Get Corrected dPLI
The function header looks like this:
```
[corrected_dpli] = get_corrected_dpli(uncorrected_dpli,surrogates_dpli,parameters);
```
Now if the surrogate box was checked we will threshold using the p value , otherwise we simply subtracts the surrogate data from the uncorrected dPLI:
```
    is_surrogates = parameters.is_surrogates;
    if(is_surrogates)
        p_value = parameters.p_value;
        corrected_dpli = zeros(size(uncorrected_dpli));
            %Here we compare the calculated dPLI versus the surrogate
            %and test for significance

            ***DO SOMETHING***
    else
        % Here we simply substract the surrogates dPLI from the uncorrected
        % dPLi
        corrected_dpli = uncorrected_dpli - squeeze(mean(surrogates_dpli,1));
        corrected_dpli(corrected_dpli<0) = 0;
    end
``` 
The DO SOMETHING part was left out for clarity and will be discussed here. If we want to test for significance we will use the code snippet used in EEGapp to check if a p value is significant and if we should not set the value of the uncorrected dPLI to 0.5:
```
            %if the result is significant then 4 conditions are possible
            %1.dPLI value is greater than 0.5 and the median of the surrogate
            %is greater than 0.5
            %2.dPLI value is smaller than 0.5 and the median of the surrogate
            %is smaller than 0.5
            %3.dPLI is greater than 0.5 and median of surrogate is smaller
            %than 0.5
            %4.dPLI is smaller than 0.5 and median of surrogate is greater
            %than 0.5

            for m = 1:length(uncorrected_dpli)
                for n = 1:length(uncorrected_dpli)
                    test = surrogates_dpli(:,m,n);
                    p = signrank(test, uncorrected_dpli(m,n)); 
                    disp(p);
                    if p < p_value % 4 Conditions 
                        if uncorrected_dpli(m,n) > 0.5 && median(test) > 0.5
                            gap = uncorrected_dpli(m,n) - median(test);
                                if(gap < 0)
                                    corrected_dpli(m,n) = 0.5; 
                                else
                                    corrected_dpli(m,n) = gap + 0.5; %Gap is positive here
                                end  
                        elseif uncorrected_dpli(m,n) < 0.5 && median(test) < 0.5 % CASE 2
                            gap = uncorrected_dpli(m,n) - median(test);
                            if(gap > 0)
                                corrected_dpli(m,n) = 0.5; 
                            else
                                corrected_dpli(m,n) = gap + 0.5; %Gap is negative here
                            end
                        elseif uncorrected_dpli(m,n) > 0.5 && median(test) < 0.5 %CASE 3
                            extra = 0.5 - median(test);
                            corrected_dpli(m,n) = uncorrected_dpli(m,n) + extra;
                        elseif uncorrected_dpli(m,n) < 0.5 && median(test) > 0.5 %CASE 4
                            extra = median(test) - 0.5;
                            corrected_dpli(m,n) = uncorrected_dpli(m,n) - extra;
                        end
                    else
                        corrected_dpli(m,n) = 0.5;
                    end
                end
            end
```
The corrected dPLI will then be returned to the dPLI function which will return to the fp_wpli function.
## OSC Output and Format
The OSC message for dPLI is very similar than the one for wPLI. 
The base message for the OSC receivers is the following:
```
osc_base_string = "/fp_dpli/";
```
Then we append the singular values for the midline and lateral wPLI:
```
    avg_dpli_midline_osc = osc_base_string + "avg_dpli_midline " + num2str(avg_dpli_midline);
    avg_dpli_lateral_osc = osc_base_string + "avg_dpli_lateral " + num2str(avg_dpli_lateral);
```
This translate to the following two messages:

/fp_dpli/avg_dpli_midline X1

/fp_dpli/avg_dpli_lateral X2

Where X1 and X2 are both floating point numbers.