# Audio-Signal-Visualizer-MATLAB
An interactive MATLAB GUI for loading, visualizing, and analyzing audio signals. The application displays audio waveforms in the time domain, computes the frequency spectrum using Fast Fourier Transform (FFT), and provides playback controls for real-time analysis.
# Features
Load Audio File: Supports .wav and .mp3 files.
Time-Domain Visualization: Displays amplitude vs. time waveform.
Frequency-Domain Analysis: Computes and plots the spectrum using Fast Fourier Transform (FFT).
Audio Playback Controls: Play, pause, and resume audio from within the GUI.
User-Friendly GUI: Built using MATLAB uicontrol and axes for intuitive interaction.

#Requirements
MATLAB R2021a or later
Signal Processing Toolbox

# How to Run
Clone this repository:
bash
Copy
Edit
git clone https://github.com/<your-username>/Audio-Signal-Visualizer.git
Open the file audio_signal_visualizer.m in MATLAB.


# Use the GUI buttons to:
Load Audio File
View waveform and frequency spectrum
Play or Pause Audio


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


Shirel Zoe Ponraj– Biomedical Engineering Student | Signal Processing Enthusiast
