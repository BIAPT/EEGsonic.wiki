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

## Frontal Parietal weighted Phase Lag Index

## Frontal Parietal directed Phase Lag Index