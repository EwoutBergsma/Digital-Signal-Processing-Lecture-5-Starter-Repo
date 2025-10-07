# Details
One can find the slides of lecture 5 `Lecture 5.pdf`.
 
Below one can find the first exercises for the Digital Signal Processing part of Introduction to Smart Systems Engineering course at the Hanze University of Applied Sciences.


# Exercises

1. Download and load an .mp3 file of your choice, in Python. Plot a spectrogram, using the following documentation: https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.spectrogram.html
     - Challenge: Can you implement the spectrogram yourself? Is yours different than Scipy’s?

1. Create 11000 Hz and 11120 Hz sinusoids, both sampled at 44100 Hz and at a total duration of 5 second. Combine the two sinusoids into one waveform.

1. Design and plot a spectrogram in which the two frequencies are distinctly visible.
    - Hint 1: you need to design a window for this, including its size and type. For more information regarding windowing: https://download.ni.com/evaluation/pxi/Understanding%20FFTs%20and%20Windowing.pdf 
    - Hint 2: Scipy has implemented many window types: https://docs.scipy.org/doc/scipy/reference/signal.windows.html 
