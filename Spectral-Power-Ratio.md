## Problem Formulation:
Calculate the spectral power of a **2** second window of EEG, **for all channels**, using Chronux.  **Step size = 0.5 s** (this may increase to 1 s if it’s too computationally intensive for real-time); **time-bandwidth product NW = 2**; **number of tapers K = 3**.
Calculate overall power for **theta (4-8 Hz)**, **alpha (8-13 Hz)**, **beta (13-25 Hz)** bandwidths.  
Average the power for each bandwidth over the x overlapping windows that span an **interval of 5 seconds** (e.g. if your step size is 0.5 s, 10 windows; if your step size is 1 s, 5 windows).  
Every 5 seconds, output the following ratios to OSC:
* beta power / alpha power
* alpha power / theta power

## Input Processing
Everything that is in bold above is an editable variable in the GUI.So as to limit the intervention in the source code.

![](https://github.com/BIAPT/EEGsonic/blob/0aac8b0829789478487457ac505500f51d3ec737/media/spectral_power_ratio_input.png)


## Algorithm Implementation
The function header looks like this: 

`[ratio_beta_alpha,ratio_alpha_theta] = spectral_power_ratio(eeg_data,eeg_info,parameters)`

Then I setup the variables and parameters I need to calculate the spectral powers

```
   %%Setup Variables
   eeg_data = eeg_data';
   %%Create params struct for Chronux function
   params.tapers = [parameters.time_bandwith_product parameters.number_tapers];
   params.Fs = eeg_info.sampling_rate;
   params.trialave = 1;
   window_parameters = [parameters.window_size parameters.step_size];
```

I then calculate the theta rhythm, to do so I edit the variables fpass to contain the right bandwidth (Theta) and then I use the mtspecgramc function for each channel in the EEG data. I then average the spectrogram at its ith channel and I store it in the right order in the avg_spectrum_theta array.

``` 
%% Theta
avg_spectrum_theta = [];
for i = 1:eeg_info.number_channels
    params.fpass = [parameters.theta.bandwith];
    [spectrum_theta, ~, ~] = mtspecgramc(eeg_data(:,i), window_parameters, params);
    overall_spectrum_theta = mean(spectrum_theta,2);
    avg_spectrum_theta = [avg_spectrum_theta,mean(overall_spectrum_theta)];
end
```

I then do the exact same thing for the Beta rhythm
```
%% Beta
avg_spectrum_beta = [];
for i = 1:eeg_info.number_channels
   params.fpass = [parameters.beta.bandwith];
   [spectrum_beta, time_beta, frequency_beta] = mtspecgramc(eeg_data(:,i), window_parameters,params);
   overall_spectrum_beta = mean(spectrum_beta,2);
   avg_spectrum_beta = [avg_spectrum_beta,mean(overall_spectrum_beta)];
end
```

And for the alpha rhythm
```
%% Alpha
avg_spectrum_alpha = [];
for i = 1:eeg_info.number_channels
    params.fpass = [parameters.alpha.bandwith];
    [spectrum_alpha, time_alpha, frequency_alpha] = mtspecgramc(eeg_data(:,i), window_parameters,params);
    overall_spectrum_alpha = mean(spectrum_alpha,2);
    avg_spectrum_alpha = [avg_spectrum_alpha, mean(overall_spectrum_alpha)];
end
```
I then calculate the ratio that we output and terminate the function. I do an element-wise division to divide every channel spectra in one bandwidth with the spectra in the other bandwidth. 
```
%% Ratio
ratio_beta_alpha = avg_spectrum_beta./avg_spectrum_alpha;
ratio_alpha_theta = avg_spectrum_alpha./avg_spectrum_theta;
```

ratio_beta_alpha and ratio_alpha_theta are then both a 128x1 vector. This is will be the input for the OSC receivers

## OSC Output and Format
The OSC message is constructed as follows for each channels:
```
%% Create Base string
for i = 1:number_channels
   osc_base_string(i) = "/sensor_"+num2str(i)+"/spectral_power_ratio/";
end
```
So for channels number 1 we will get : /sensor_1/spectral_power_ratio/

I then construct a message for ratio beta alpha:
```
%% Beta/Alpha to OSC
   for i = 1:number_channels
   ratio_beta_alpha_osc(i) = osc_base_string(i) + "ratio_beta_alpha " + num2str(ratio_beta_alpha(i));
end
```
and for the ratio alpha theta:
```
%% Alpha/Theta to OSC
for i = 1:number_channels
    ratio_alpha_theta_osc(i) = osc_base_string(i) + "ratio_alpha_theta " + num2str(ratio_alpha_theta(i));
end
```

the final osc message for channel 1 would be: 

/sensor_1/spectral_power_ratio/ratio_beta_alpha X1

/sensor_1/spectral_power_ratio/ratio_alpha_theta X2

where X1 and X2 is some floating point number.

Each of these messages are then sent as a float individually to the OSC receivers.