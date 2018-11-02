## Problem Formulation
Background
Permutation entropy (PE) measures the local dynamical changes of EEG – we want to see this in frontal and posterior channels. PE quantifies the regularity structure of a time series, based on a comparison of the order of neighboring signal values, which is conceptually simple, computationally efficient and artifact resistant (Bandt and Pompe, 2002), and has been successfully applied to the separation of wakefulness from unconsciousness (Olofsen et al 2008, Li et al 2008, Jordan et al. 2013, Ranft et al. 2016). 

The calculation of PE requires two parameters: **embedding dimension** and **time delay**. In line with previous studies, we will use d_E=5 and time_delay=4 in order to provide a sufficient deployment of the trajectories within the state space of the EEG beta activity during wakefulness and anesthesia (Jordan et al. 2013, Ranft et al. 2016).
Implementation
Using a **10-second window of EEG**, for **frontal (Fp1, Fp2, F3, F4 and Fz) and posterior (P3, P4, Pz, O1, O2 and Oz) for both EGI and DSI-24 headset**, calculate PE for each channel.  Average over all frontal channels and all parietal channels. Output these values to OSC every 10 seconds.  

## Input Processing
The embedding dimension, time delay, window size and the channels location are all variables inputs.

![](https://github.com/BIAPT/EEGsonic/blob/master/media/permutation_entropy.png)
## Algorithm Implementation (high level)
The function header looks like this:
```
[avg_pe_frontal,avg_pe_posterior] = permutation_entropy(eeg_data,eeg_info,parameters,frontal_mask,posterior_mask)
```
Where the frontal and posterior mask are Boolean mask used to select only the relevant channels. The two avg_pe values are singular and will become to the OSC receivers.

First I apply the Boolean mask to keep only the relevant channels:
```
%% Apply boolean mask
    frontal_eeg = eeg_data(frontal_mask == 1,:)';
    posterior_eeg = eeg_data(posterior_mask == 1,:)';
```
After that I extract some variables out of the parameters data structure (for convenience):
```
%% Extract parameters from data structure
    embedding_dimension = parameters.embedding_dimension;
    time_delay = parameters.time_delay;
```
I then calculate the permutation entropy for the frontal and posterior EEG sets using the permutation_entropy_mv code (provided).
```
%% Calculate permutation entropy
    % Here we use code from our collaborator (in lib/EEGsonic_function/features/helper
    [~,frontal_pe] = permutation_entropy_mv(frontal_eeg,embedding_dimension,time_delay); 
    [~,posterior_pe] = permutation_entropy_mv(posterior_eeg,embedding_dimension,time_delay);
```
Average the permutation entropy and return from the function:
```
%% Average the values received
    avg_pe_frontal = mean(frontal_pe);
    avg_pe_posterior = mean(posterior_pe);
``` 
### Algorithm Implementation (low level)
The function that calculate the permutation entropy is [permutation_entropy_mv](https://github.com/BIAPT/EEGsonic/blob/master/app/lib/EEGsonic_functions/features/helper/permutation_entropy_mv.m), which in turns uses [delayRecons](https://github.com/BIAPT/EEGsonic/blob/master/app/lib/EEGsonic_functions/features/helper/delayRecons.m).
## OSC Output and Format
The base string for the OSC message looks like this:
```
    osc_base_string = "/permutation_entropy/";
```
Which is then used to create the  frontal and posterior message:
```
    avg_pe_frontal_osc = osc_base_string + "avg_pe_frontal " + num2str(avg_pe_frontal);
    avg_pe_parietal_osc = osc_base_string + "avg_pe_parietal " + num2str(avg_pe_parietal);
```
The resulting message will look like this:

/permutation_entropy/avg_pe_frontal X1

/permutation_entropy/avg_pe_parietal X2

Where X1 and X2 are both floating point numbers