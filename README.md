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

### Continuous Fourier Transform (CFT)

The Continuous Fourier Transform represents a continuous-time signal in the frequency domain. It decomposes a signal into its constituent frequencies using complex exponentials.

The Fourier Transform is defined as:

$$
X(f)=\int_{-\infty}^{\infty}x(t)e^{-j2\pi ft},dt
$$

Where:

$x(t)$ is the signal in the time domain.

$X(f)$ is its frequency-domain representation.

$f$ is the frequency being evaluated.

$j$ is the imaginary unit.

Since a computer cannot evaluate a continuous integral directly, the implementation approximates it using a finite Riemann sum:

$$
X(f)\approx\Delta t\sum_{n=0}^{N-1}
x(t_n)e^{-j2\pi ft_n}
$$

Here, $\Delta t$ is the sampling interval and $t_n$ represents the time of each sample.

### 2. Discrete Fourier Transform (DFT)

The Discrete Fourier Transform operates on a finite sequence of discrete samples. Unlike the CFT, it evaluates the frequency-domain representation at a finite set of discrete frequency bins.

The DFT is defined as:

$$
X[k]=\sum_{n=0}^{N-1}x[n]e^{-j2\pi kn/N}
$$

Where:

$x[n]$ is the input sequence.

$X[k]$ is the complex coefficient at frequency bin $k$.

$N$ is the number of input samples.

$n$ and $k$ are the time-domain and frequency-domain indices, respectively.

For a signal sampled at frequency $f_{s}$, the frequency corresponding to bin $k$ is:

$$
f_k=\frac{kf_s}{N}
$$

The magnitude of a coefficient, $|X[k]|$ represents the strength of that frequency component in the discrete signal.

### 3. Fast Fourier Transform (FFT)

The Fast Fourier Transform is an algorithm for efficiently computing the DFT. This project implements the radix-2 Decimation-in-Time Cooley–Tukey algorithm.

The input sequence is recursively separated into even indexed and odd indexed samples. Their respective Fourier Transforms are then combined using complex twiddle factors.

The twiddle factor is defined as:

$$
W_N^k=e^{-j2\pi k/N}
$$

Let $E[k]$ and $O[k]$ represent the Fourier Transform coefficients of the even and odd indexed subsequences. The resulting coefficients are calculated using:

$$
X[k]=E[k]+W_N^kO[k]
$$

$$
X[k+N/2]=E[k]-W_N^kO[k]
$$

This recursive decomposition reduces the computational complexity from:

$$
O(N^2)\quad\text{(DFT)}
$$

to:

$$
O(N\log_2 N)\quad\text{(radix-2 FFT)}
$$

The radix-2 implementation operates on input sequences whose lengths are powers of two.

### 4. Frequency-Shift Keying (FSK)

Frequency-Shift Keying is a digital modulation technique in which information is represented by changing the frequency of a carrier signal.

In this implementation, two frequencies are used to represent binary data:

$$
f_b=
\begin{cases}
40\text{ Hz}, & b=0
\\\\
80\text{ Hz}, & b=1
\end{cases}
$$

Each bit is represented by a sampled sinusoidal waveform:

$$
s_b[n]=\sin\left(2\pi f_b\frac{n}{f_s}\right)
$$

Where:

$f_{b}$ is the frequency assigned to the bit.

$f_{s}$ is the sampling frequency.

$n$ is the sample index within the bit.

The number of samples used to represent each bit is:

$$
N_b=\operatorname{int}(T_bf_s)
$$

Where $T_b$ is the duration of one bit.

The resulting individual waveforms are concatenated to form the transmitted signal.

# Dependencies

- Python 3
- Numpy