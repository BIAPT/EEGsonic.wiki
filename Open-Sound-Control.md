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
1) spectral_power_ratio_ba, (float for e1), (float for e2), ..., (float for eX)
2) spectral_power_ratio_at, (float for e1), (float for e2), ..., (float for eX)

## Topographic Distribution
The function that send the message is [send_topographic_distribution](https://github.com/BIAPT/EEGsonic/blob/master/app/src/osc/send_topographic_distribution.m)

The structure of the message is a vector of size two containing the base address and a float which corespond to the ratio of the power in the front and back region of the brain.

The message looks like this:
- topographic_distribution_front_back, (float of ratio)
## Phase Amplitude Coupling

## Permutation Entropy

## Hub Location

## Frontal Parietal weighted Phase Lag Index

## Frontal Parietal directed Phase Lag Index