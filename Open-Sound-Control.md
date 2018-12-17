# Messages sent to registered OSC receivers
_All message are constructed in the function "send_X" located in the [EEGsonic/app/src/osc](https://github.com/BIAPT/EEGsonic/tree/master/app/src/osc) folder._
_If you want to make a custom osc messages, either raise an [issue on github](https://github.com/BIAPT/EEGsonic/issues) or manually edit the message there!_

## Spectral Power Ratio
The function that send the message is [send_spectral_power_ratio](https://github.com/BIAPT/EEGsonic/blob/master/app/src/osc/send_spectral_power_ratio.m)

The message that is sent in this function comes in two part:
1) ratio of beta/alpha
2) ratio of alpha/theta

The structure of the message is a vector containing the base address followed by X number of float where X is the number of channel used by the headset. 

The two messages looks like this:
1) **spectral_power_ratio_all_beta_over_alpha, (float for e1), (float for e2), ..., (float for eX)**
2) **spectral_power_ratio_all_alpha_over_theta, (float for e1), (float for e2), ..., (float for eX)**

## Topographic Distribution
The function that send the message is [send_topographic_distribution](https://github.com/BIAPT/EEGsonic/blob/master/app/src/osc/send_topographic_distribution.m)

The structure of the message is a vector of size two containing the base address and a float which correspond to the ratio of the power in the front and back region of the brain.

The message looks like this:
- **topographic_distribution_front_over_back, (float of ratio)**
## Phase Amplitude Coupling
The function that send the message is [send_phase_amplitude_coupling](https://github.com/BIAPT/EEGsonic/blob/master/app/src/osc/send_phase_amplitude_coupling.m)

The structure of the message is a vector of size three containing the base address and two floats: one for average peak through ratio of the frontal part of the brain and the other for the parietal part of it.

The message looks like this:
- **phase_amplitude_coupling_frontal_and_parietal, (float of ratio peak through frontal), (float of ratio peak through parietal)**
## Permutation Entropy
The function that send the message is [send_permutation_entropy](https://github.com/BIAPT/EEGsonic/blob/master/app/src/osc/send_permutation_entropy.m)

The structure of the message is a vector of size three containing the base address and two floats: one for the average permutation entropy of the frontal channels and one for the average permutation entropy for the parietal channels.

The message looks like this:
- **permutation_entropy_frontal_and_parietal, (float of permutation entropy frontal), (float of permutation entropy parietal)**

## Hub Location
The function that send the message is [send_hub_location](https://github.com/BIAPT/EEGsonic/blob/master/app/src/osc/send_hub_location.m)

The message that is sent in this function comes in two part depending if the hub graph is required:
1) hub location index
2) hub node graph

The structure of the first message is a vector of size two containing the base address followed by the index of the highest degree node. The structure of the second message is a vector of size 1 + 3*(number of connection of highest degree node).

The messages looks like this:
1) **hub_location, (int index)**
2) **hub_location_graph, (int index of highest degree node), (int index of 1st connecting node), (float weight of the connection), ..., (int index of highest degree node), (int index of nth connecting node), (float weight of that connection)**

## Frontal Parietal weighted Phase Lag Index
The function that send the message is [send_fp_wpli](https://github.com/BIAPT/EEGsonic/blob/master/app/src/osc/send_fp_wpli.m)

The structure of the message is a vector of size three with the first element being the base address, the second element being a float representing the average wPLI for the midline electrode and the last element being a float representing the average wPLI for the lateral electrodes.

The message looks like this:
- **fp_wpli_midline_and_lateral, (float midline), (float lateral)**
## Frontal Parietal directed Phase Lag Index
The function that send the message is [send_fp_dpli](https://github.com/BIAPT/EEGsonic/blob/master/app/src/osc/send_fp_dpli.m)

The structure of the message is a vector of size three with the first element being the base address, the second element being a float representing the average dPLI for the midline electrode and the last element being a float representing the average dPLI for the lateral electrodes.

The message looks like this:
- **fp_dpli_midline_and_lateral, (float midline), (float lateral)**