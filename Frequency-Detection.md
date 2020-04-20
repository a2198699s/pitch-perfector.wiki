Pitch Perfector uses the [FFTW3](http://www.fftw.org/) (Fastest Fourier Transform in the West 3) library to perform frequency analysis of the input audio signal. Below you can see the FFT being plotted in real-time against the incoming audio signal.

![FFTW3 GUI](https://github.com/a2198699s/pitch-perfector/blob/master/Documentation/FFTW3.jpeg)

Buffer sizes: we use a buffer size of 512 samples at a sampling rate of 44100Hz. This is done to strike a balance between the frequency and temporal resolutions of PitchPerfector. This gives us a frequency resolution of ~86Hz per sample, and a maximum temporal resolution of ~0.012 seconds per buffer (not including processing time).

However, for fine tuning within a key, this often is not an adequate frequency resolution. In order to rectify this we can sacrifice our temporal resolution and operate with a buffer size of 2048 samples, for a frequency resolution of 21.5Hz. However, this decreases our temporal resolution to ~0.046s. This latency - while still small - is noticeable for a trained ear.

The frequency spectrums gathered are then analysed by our vocoder class and used to shift the incoming audio into a quantised musical key.