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

### Receiving

7. The receiver reads the signal file and adds all of the numerical samples to a large list.
8. The signal is divided into chunks representing actual transmitted bits. The chunks are determined by the sample rate and time per bit specified, yielding the samples per bit.
9. The Fast Fourier Transform is applied to each chunk. The magnitudes of the selected frequency bins are compared to determine which frequency was transmitted.
    - If the magnitude at index 4 (corresponding to 40 Hz) is greater than the magnitude at index 8 (corresponding to 80 Hz), the bit is identified as a 0 and appended to a list.
    - Otherwise, the bit is identified as a 1 and appended to a list.
10. The bits are then grouped into bytes.
11. The bytes are then decoded using .decode("utf-8"), and the original message is recovered.

## Mathematics

To be added.

# Dependencies

- Python 3
- Numpy