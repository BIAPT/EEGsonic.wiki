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
Then I find the through and peak region in the modulogram and I store their indices:
```
%% Find the through and peak
    % calculate start index and stop index for peak and through
    start_index_peak = floor(number_bins/4);
    stop_index_peak = floor(3*number_bins/4);
    
    start_index_through = [1,stop_index_peak+1];
    stop_index_through = [start_index_peak-1,number_bins];
```
Once the start/stop indices for the peak and through are found I find them in the modulogram and average those region. Because there is two region associated with the through the averaging will include both of these regions.
```
    % Get the peak and through out of the modulogram for frontal and
    % parietal channels and average them
    peak_frontal = mean(modulogram_frontal(start_index_peak:stop_index_peak));
    through_frontal = mean([modulogram_frontal(start_index_through(1):stop_index_through(1));
                       modulogram_frontal(start_index_through(2):stop_index_through(2))]);

    peak_parietal = mean(modulogram_parietal(start_index_peak:stop_index_peak));
    through_parietal = mean([modulogram_parietal(start_index_through(1):stop_index_through(1));
                        modulogram_parietal(start_index_through(2):stop_index_through(2))]);
    
```
Finally I calculate the ratio peak through and return from the function:
```
%% Calulate the ratio peak through
    rpt_frontal = peak_frontal/through_frontal;
    rpt_parietal = peak_parietal/through_parietal;
```
These two singular values will be sent as inputs for the OSC receivers
## Algorithm Implementation (low level)
There are three function that are used by the main program to simplify the code. 
### Extract LFO and HFO
The first one is **extract_lfo_hfo**:
```
[low_frequency_phase,high_frequency_amplitude] = extract_lfo_hfo(eeg_data,sampling_rate,low_frequency_bandwith,high_frequency_bandwith)
```
It return low frequency phase and high frequency amplitude as used by the phase amplitude coupling code. First the low frequency and high frequency components are filtered and then a Hilbert Transform is used to extract either the phase or the amplitude:
```
    %LFO filtering
    eeg_low_frequency = bpfilter(low_frequency_bandwith(1),low_frequency_bandwith(2),sampling_rate,double(eeg_data'));
    eeg_low_frequency = eeg_low_frequency';
    
    %HFO filtering
    eeg_high_frequency = bpfilter(high_frequency_bandwith(1),high_frequency_bandwith(2),sampling_rate,double(eeg_data'));
    eeg_high_frequency = eeg_high_frequency';
    
    % Calculate the LFO phase and HFO amplitude 
    low_frequency_phase = angle(hilbert(eeg_low_frequency)); %Take the angle of the Hilbert to get the phase
    high_frequency_amplitude = abs(hilbert(eeg_high_frequency)); %calculating the amplitude by taking absolute value of hilber

```
### Is Phase in Range?
The second low level function is **is_phase_in_range**:
```
[is_in_range] = is_phase_in_range(channel_phase,point_index,bin,bin_size)
```
This function will return 1 or 0 depending if at that particular point the channel_phase is within the acceptable range for a particular bin **(is used in calculate modulogram)**
```
is_in_range = channel_phase(point_index) > -pi + (bin-1)*bin_size && channel_phase(point_index) < -pi + (bin)*bin_size;
```
### Calculate Modulogram
The last and most important low level function is **calculate_modulogram**:
```
[modulogram] = calculate_modulogram(number_bins,low_frequency_phase,high_frequency_amplitude,number_channels)
```
This function will calculate and return a modulogram given the number of bins (18) the lfo-phase, the hfo-amplitude and the number of channels. First I initialize some variables:
```
    bin_size = (2*pi)/number_bins;
    sorted_amplitude = zeros(number_bins,2);
```
I then sort the amplitude according to their respective phases:
```
%% Bin Sorting
    % Here we sort amplitude according to the phase
    for channel = 1:number_channels
        channel_phase = low_frequency_phase(channel,:);
        channel_amplitude = high_frequency_amplitude(channel,:);
        
        for point_index = 1:length(channel_phase)
            % Incrementing the amplitude and putting in the right bin
            for bin = 1:number_bins
                if(is_phase_in_range(channel_phase,point_index,bin,bin_size))
                    sorted_amplitude(bin,1) = sorted_amplitude(bin) + channel_amplitude(point_index);
                    sorted_amplitude(bin,2) = sorted_amplitude(bin,2) + 1;
                end
            end
        end
    end
```
At the end of these for loops a sorted_amplitude matrix is made. In the first column we have the amplitude for a particular bin accumulated and in the second column we have the number of amplitude added to that bin. I then average the sorted amplitude and get a average amplitude across the sorted ones:
```
%% Averaging
    % Calculate the average amplitude
    avg_sorted_amplitude = zeros(number_bins,1);
    for bin = 1:number_bins
            if sorted_amplitude(bin,2) == 0
                avg_sorted_amplitude(bin) = 0;
            else
                avg_sorted_amplitude(bin) = (sorted_amplitude(bin,1)/sorted_amplitude(bin,2));
            end
    end   
    avg_amplitude = mean(avg_sorted_amplitude);
```
After that I create the modulogram by normalizing each bin's average by the average across amplitudes:
```
%% Create Modulogram
    % For each bins set the value at that position
    modulogram = zeros(number_bins,1);
    for bin = 1:number_bins
        modulogram(bin) = ((avg_sorted_amplitude(bin)-avg_amplitude)/avg_amplitude) + 1;
    end  
```
I then filter the modulogram before returning it:
```
%% Filtering
    % Filter the modulogram
    modulogram = modulogram - 1;            % Do this because median filter assumes 0 on each side
    modulogram = medfilt1(modulogram, 2);   % January 16, 2014
    modulogram = modulogram + 1;
```
## OSC Output and Format
The message string sent to the OSC receivers is constructed as follows:

`osc_base_string = "/phase_amplitude_coupling/";`

Then I add the ratio peak through part of the message for the frontal region and the parietal region
```
rpt_frontal_osc = osc_base_string + "rpt_frontal " + num2str(rpt_frontal);
rpt_parietal_osc = osc_base_string + "rpt_parietal " + num2str(rpt_parietal);
```
Meaning that the messages would look like this:

/phase_amplitude_coupling/rpt_frontal X1

/phase_amplitude_coupling/rpt_parietal X2

Where X1 and X2 are both floating points numbers.