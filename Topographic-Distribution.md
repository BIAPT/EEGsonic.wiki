## Problem Formulation
Using a **5 second window of EEG** for all channels:
Calculate the scalp power distribution at **10 Hz** (this will need to be an adjustable parameter) using the topoplot function.  **Divide the head anterior and posterior at Cz so that all of the electrodes in front of Cz are part of the “front” of the head and all of the electrodes along Cz and behind it are part of the “back” of the head.**  
Calculate the average power at 10 Hz for the front and the back of the head.  
Output the ratio: 
* front power / back power every 5 seconds to OSC.
## Input Processing
The window size is adjustable along with the frequency. The frontal versus posterior channels set is also a parameter that can be selected for convenience.

![](https://github.com/BIAPT/EEGsonic/blob/master/media/topographic_distribution.png)

## Algorithm Implementation
The function header looks like this:

`[ratio_front_back] = topographic_distribution(eeg_data,eeg_info,parameters,frontal_mask,posterior_mask)`

The first three parameters are standard, the last two are Boolean mask to keep only the selected channels. I then calculate the spectral topographic map using spectopo using the frequency selected by the user (parameters.frequency).
```
%% Spectral topographic map
[eegspecdB,freqs,~,~,~] = spectopo(eeg_data,length(eeg_data),...,
                          eeg_info.sampling_rate,'chanlocs',...,
                          eeg_info.channels_location,'freqfac',1,...,
                          'freq',parameters.frequency,'plot','off');
```
**No normalization is done after this step.**

Then I average the frontal and posterior topographic distribution, I use the Boolean mask to select the right channels:
```
%% Frontal Averaging
frontal_avg = mean(eegspecdB(frontal_mask==1),2);
%% Posterior Averaging
posterior_avg = mean(eegspecdB(posterior_mask==1),2); 
```
I then calculate the ratio front vs posterior:
```
%% Ratio Front and Posterior
ratio_front_back = frontal_avg/posterior_avg;
```
This singular value is then given as the input for the OSC receivers
## OSC Output and Format
The OSC message is constructed as follow:
```
osc_base_string = "/topographic_distribution/ratio_front_back ";
ratio_front_back_osc = osc_base_string + num2str(ratio_front_back);
```
Meaning that the full message will always be of the form:

/topographic_distribution/ratio_front_back X

Where X is a floating point number.