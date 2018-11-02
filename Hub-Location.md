## Problem Formulation
This feature will only be possible to calculate with the **EGI amplifier (e.g. 128 channels)**.  Again, we will need to see if this is feasible in real-time.  For **a window of 10 seconds of EEG data**:
-	Calculate the wPLI values of all combinations of electrodes, corrected with **10 iterations of surrogate wPLI**.  
-	Choose the **top 10% of wPLI values** (this value will also need to be adjustable).
-	Calculate the degree of each electrode.
-	Find the electrode with the highest degree. 
Every 30 seconds, output the average location (check with Florian how he wants this – MNI coordinates?) of the highest degree node to OSC.

## Input Processing
If the DSI-24 headset is selected then the Hub location analysis technique is disabled. The window size, the number of surrogates wPLI iteration and the graph threshold are editable values.

![](https://github.com/BIAPT/EEGsonic/blob/master/media/hub_location.png)
## Algorithm Implementation
The function header looks like this:
```
[hd_channel_index] = hub_location(eeg_data,eeg_info,parameters)
```
First we calculate the wPLI for all EEG channels (for more information about wpli see here: [link](https://github.com/BIAPT/EEGsonic/wiki/Frontal-Parietal-weighted-Phase-Lag-Index)):
```
% Calculate the wPLI for the full eeg
    full_wpli = wpli(eeg_data,eeg_info,parameters);
```
Then we find the values in the wPLI that correspond to our graph threshold :
```
%% Threshold the wPLI depending on the top connection threshold

% Find the threshold value
    sorted_wpli = sort(full_wpli(:));
    treshold_index = floor((1-parameters.top_connection_threshold)*length(sorted_wpli));
    treshold_value = sorted_wpli(treshold_index);
```
We then threshold the full wpli matrice depending on this value (above or equal gets a 1 and smaller get a 0). This way we get a binary graph.
```
% Here we binarized the wpli by thresholding at the value
    full_wpli(full_wpli >= treshold_value) = 1;
    full_wpli(full_wpli < treshold_value) = 0;
```
We then calculate the unweighted degree of this network:
```
%% Calculate the unweighted degree of the network
    channels_degree = degrees_und(full_wpli);
```
We then find and return the index of the channel with the highest degree:
```
%% Find the channel with the highest degree
    [~,hd_channel_index] = max(channels_degree);
```
## OSC Output and Format
This analysis technique allows us to, from the index, output coordinate in different format. Currently only the Cartesian format is supported, but you can propose a new format by raising an [issue](https://github.com/BIAPT/EEGsonic/issues).

### Cartesian
The message string will look like this:
```
    osc_base_string = "/hub_location/coordinate ";
    coordinate_osc = osc_base_string + coordinate[0] + " " + coordinate[1] + " " + coordinate[2]; 
```
which will give : /hub_location/coordinate X Y Z
    