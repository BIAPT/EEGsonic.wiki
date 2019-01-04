## Replayer

This companion app is bundled with EEGsonic and serve to replay old EEGsonic's recording. The purpose of this application is to send the OSC message again using either the same parameters or tweaked parameters (either different value or different analysis techniques).

![Replayer](https://github.com/BIAPT/EEGsonic/blob/master/media/replayer.png)

## How it works?

The app is accessible by clicking the replay button on the general tab. Then after choosing a recording and clicking on the blue launch button the replayer should start. The interface consist of three slider:
1. The first one shows the index of the currently read data segment (blocks of 5 seconds).
2. The second one is where the recording started.
3. The third one is where the recording should end.

If need be you can click on the looping slider to loop back the data slider to the beginning once it hit the end. When ready to replay click play.