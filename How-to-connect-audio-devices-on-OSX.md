This tutorial will show you how to setup audio devices on OSX to send and recieve audio via ultragrid.

This example uses the 16 channel blackhole audio routing device, but the setup shows only 2 channels for sending and 2 channels for receiveing.


<details><summary>Create an aggregate device</summary>
 
* Install https://existential.audio/blackhole 16 channels.
* Open App "Audio-Midi-Setup"
* press 'plus' sign in the lower left
* rename the device to 'Ultragrid_16chan'
* select the audio devices according to this screen shot:

![](./media/TG_device_ultragrid_audioSetup_OSX.png)

Notice: We also include the Internal Loudspeakers and the Microphone. The Microphone won't be used in this tutorial, but the Loudspeakers allows us to output the mix from Reaper. (see setup Master Track)

</details>

The way we are going to used the aggregate device: the first 8 blackhole channels (1-8) are used for sending audio. The second 8 channels (9-16) are used for receiving, though the shown example will only send 2 channels each.

<details><summary>Configure Reaper</summary>

open Reaper (download from [here](https://www.reaper.fm/))

Setup Reaper according to this screenshot:

* Mater Track
* Two Output Tracks
* Two Input Tracks

![](./media/TG_device_ultragrid_Reaper_TrackSetup.png)

And condifgure the input , output and the routing accordingly:

   <details><summary>Preferences</summary>

   ![](./media/TG_device_ultragrid_Reaper_audioDevice.png)

   </details>

   <details><summary>Master Track</summary>

   ![](./media/TG_device_ultragrid_Reaper_MasterTrack.png)

   </details>

   <details><summary>Output Tracks</summary>

   ![](./media/TG_device_ultragrid_Reaper_outputTrack.png)
   
   You would need to repeat this for output track two, but choosing `2: Output 2 (Blackhole 16ch)`

   </details>

   <details><summary>Input Tracks</summary>
  
   Notice: The input tracks get the channels 9 and 10, as mentioned above

   You would need to repeat this for input track two, but choosing `Input 10 (Blackhole 16ch)` instead.¨

   ![](./media/TG_device_ultragrid_Reaper_inputTrack.png)

   </details>

</details>

<details><summary>Configure Gateway</summary>

1. Sending audio channels
   * Create an ultragrid device on the desired gateway channel.
        * Network: 'send to router'
        * Connection: 'send (TX) >>' | 'audio'
        * TX Audio >>: 'Coreaudio' 
        * press 'update menu' button
        * select 'Ultragrid_16Chan'

        ![](./media/TG_device_ultragrid_sendAudio_forOSX.png)

        * press 'advanced' and select the amount of channels you want to send:

        ![](./media/TG_device_ultragrid_sendAudioChannels_forOSX.png)

        for our purpose 2 channels would also suffice.

2. Receiving audio channels
   * Create an ultragrid device on the desired gateway channel.
        * Network: 'receive from router'
        * Connection: 'receive (TX) >>' | 'audio'
        * TX Audio >>: 'Coreaudio' 
        * press 'update menu' button
        * select 'Ultragrid_16Chan'

        ![](./media/TG_device_ultragrid_receiveAudio_forOSX.png)

        * press 'advanced' and adjust the mapping:

        ![](./media/TG_device_ultragrid_receiveAudioMapping_forOSX.png)

        the mapping will map the incomming channels to the device channels. In our case we want to map the incomming channel 1 and 2 to blackhole channel 9 and 10 (which we defined as receving channels, see above). While Reaper and Audio-Midi-Setup starts numbering the channels from 1, ultragrid starts numbering the channels from 0, therefore the mapping looks like this: `0:8,1:9`


</details>
