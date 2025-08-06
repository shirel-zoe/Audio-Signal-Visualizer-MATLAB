# Audio-Signal-Visualizer-MATLAB
An interactive MATLAB GUI for loading, visualizing, and analyzing audio signals. The application displays audio waveforms in the time domain, computes the frequency spectrum using Fast Fourier Transform (FFT), and provides playback controls for real-time analysis.

# Features
Load Audio File: Supports .wav and .mp3 files.
Time-Domain Visualization: Displays amplitude vs. time waveform.
Frequency-Domain Analysis: Computes and plots the spectrum using Fast Fourier Transform (FFT).
Audio Playback Controls: Play, pause, and resume audio from within the GUI.
User-Friendly GUI: Built using MATLAB uicontrol and axes for intuitive interaction.

# Use the GUI buttons to:
Load Audio File
View waveform and frequency spectrum
Play or Pause Audio

# Requirements
MATLAB R2021a or later
Signal Processing Toolbox


## How to Run
1. Open MATLAB.
2. Clone or download this repository and navigate to the project folder in MATLAB.
3. Open `Audio_Signal_Visualizer.m` in the MATLAB Editor.
4. Click **Run** (or type `Audio_Signal_Visualizer` in the Command Window).
5. In the GUI:
   - Click **Load Audio**.
     - Select a `.wav` file from your computer.
     - OR click **Cancel** to use MATLAB's built-in `handel.wav`.
6. Click **Play Audio** to play the sound.
7. Click **Pause/Play** to toggle between pause and resume.


### Default Audio Option
This project uses MATLAB's built-in sample audio `handel`.  
If you do not select your own `.wav` file when clicking **Load Audio**, the GUI will use `handel.wav` as a fallback.

To ensure `handel.wav` is available:
1. In MATLAB Command Window, type:
   ```matlab
   load handel
   audiowrite('handel.wav', y, Fs);

This will create handel.wav in your current folder.
Alternatively, you can select any .wav file of your choice when loading audio.


# Screenshots
[Audio_signal] 
https://github.com/shirel-zoe/Audio-Signal-Visualizer-MATLAB/blob/main/AUDIO%20SIGNAL%20VISUALIZER.png


Shirel Zoe Ponraj– Biomedical Engineering Student | Signal Processing Enthusiast
