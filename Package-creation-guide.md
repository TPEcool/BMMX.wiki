# Package creation
If the text instructions logged after the end of package generation are unclear, here is a step-by-step guide:
1. Copy the entirety of the script’s log from the beginning up until “//Compile sequence ended” and paste it into a text file called “info.txt”.
![step1_A](https://user-images.githubusercontent.com/75689188/224504414-eb97bcbb-dd7f-41fa-a2d0-2820c7130dd2.png)
![step1_B](https://user-images.githubusercontent.com/75689188/224504417-6058fe81-ef3a-4f59-a677-629f1d5fa8cc.png)
2. Create a ZIP archive and make three folders in it: **BEE2**, **music_samp** and **sound**. After this, your archive should look like this:
![step2](https://user-images.githubusercontent.com/75689188/224504469-e993543d-dcf3-4b38-a426-f7fa0ac843b8.png)
3. Place your **info.txt** in this archive. Do not place it in any of these folders.
4. In BEE2, make a folder called **music_custom**.
5. In music_samp, make a folder called **custom**.
7.1. In **music_custom**, put all the images. .PNG is advised.
7.2. In **custom**, put all the ten second-long audio samples. You can use .OGG or .WAV.
If your samples are >10 seconds, you can use Audacity or Cloudconvert.
# Sound conversion
## Instructions for Cloudconvert
1. Go to cloudconvert.com and upload your files.

![step3_A](https://user-images.githubusercontent.com/75689188/224504749-ef03ce9e-3b6a-4874-954f-3db44da49b94.png)

2. When done, select WAV to WAV and click the wrench.

![step3_B](https://user-images.githubusercontent.com/75689188/224504783-2a1e6a26-6738-4fea-957f-0d945c7be811.png)

3. Set Trim Start to 00:00:00 and Trim End to 00:00:10.

![step3_C](https://user-images.githubusercontent.com/75689188/224504848-09c11c1d-7c1e-469d-9a9e-45bd5b9eff1e.png)

4. Click Okay.
5. Click on Convert and wait until it is done. Then download the files.

![step3_D](https://user-images.githubusercontent.com/75689188/224504904-1313403e-0586-4dec-be4b-83bb3b68e5f0.png)
## Instructions for Audacity
1. Open your audio in Audacity.
2. At the bottom of the window, set the dropdown to “Start and end of selection”.
3. In the right field, set 00:00:00:00.10:

![Aud_step1](https://user-images.githubusercontent.com/75689188/224504992-562daf8d-a9c6-4dc2-b48e-0e58482e8b7a.png)
(please excuse me for Russian image)

4. Now press Ctrl+T or click this button:

![Aud_step2](https://user-images.githubusercontent.com/75689188/224505086-378f9a39-9a0f-4cc2-ad25-a662b9a2dd3e.png)

5. Go to File>Export>Export as .wav.
6. Export it however and wherever you like.
7.3. In music, put all the full audio files.
7.3.1. If your music is NOT .wav, 44100 hertz, stereo, signed 16-bit PCM, use Cloudconvert.com to change this data.
8. Place this package in your BEE2 packages/ folder.