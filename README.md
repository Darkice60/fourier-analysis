# fourier-analysis
A collection of Fourier analysis implementations and applications. These include numerical approximations of the Continuous Fourier Transform, Discrete Fourier Transform, and Fast Fourier Transform, as well as a simulated frequency-shift-keying (FSK) communication system.

## Features
The program has two main parts:

- The Fourier Transform implementations.
- The simulated communication system.

The Fourier Transform implementations include a numerical approximation of the Continuous Fourier Transform using Riemann sums, a manually implemented Discrete Fourier Transform, and a radix-2 Fast Fourier Transform utilizing the Cooley-Tukey algorithm.

The communication system utilizes frequency-shift keying (FSK) to encode binary data into discrete waveforms. Messages are converted into UTF-8 bytes, then binary data, with each bit represented by a different frequency. The receiver uses frequency analysis to reconstruct the original message from the transmitted waveform.

## Process of Receiving and Sending

The actual simulated communication process occurs as follows:

### Sending

1. The string input from the user is encoded in UTF-8 using .encode("utf-8")
2. This UTF-8 encoded string is then spilt into its bytes and then bits. These bits are put in a list.
3. Each bit is assigned a frequency using Frequency-Shift Keying (FSK):
    - A binary 0 is represented by a 40 Hz sinusoidal wave.
    - A binary 1 is represented by an 80 Hz sinusoidal wave.
4. For each bit, a sinusoidal waveform is generated using $\sin(2\pi ft)$. The wave is sampled at the specified frequency for the duration of one bit. The time variable is reset each bit so that each transmitted bit has the same phase.
5. The individual waveforms of each bit are appended to a list representing the signal.
6. The signal is written to a text file, with each sample stored on a separate line. The file acts as the medium of communication.

## Receiving

## Mathematics

To be added.

# Dependencies

- Python 3
- Numpy