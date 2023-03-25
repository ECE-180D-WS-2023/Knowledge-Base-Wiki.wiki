# Discrete Fourier Transform to Fast Fourier Transform

Did you know that the Fast Fourier Transform algorithm could have stopped the nuclear arms race if it had been (re)discovered earlier? Regardless of this missed opportunity, this algorithm is still arguably one of the most powerful tools ever invented. Every form of digital signal processing you can think of, including wifi, 5G, sonar, radar, LiDar, the music you listen to, and the last YouTube video you watched, relies on FFT. In other words, FFT is the strongest bridge between the time and frequency domains that we have.

To gain a deeper appreciation for the Fast Fourier Transform (FFT), it is important to understand its advantages over other signal transforms. The Fourier Transform (FT) provides a continuous signal in both the time and frequency domains, while the Discrete-Time Fourier Transform (DTFT) offers a discrete signal in the time domain but is continuous in the frequency domain. Unfortunately, the limitation with these transforms is that they require infinite data points to perform an accurate analysis, which is impossible for our computers to handle. However, this issue can be resolved by implementing the Discrete Fourier Transform (DFT), which provides a discrete signal in both domains. Despite this, the DFT can still be computationally demanding due to the large number of calculations required. This is where the FFT shines, as it significantly reduces the amount of computations needed to perform the same analysis, making it a more efficient choice for signal processing.

## How does Discrete Fourier Transform (DFT) work?

To understand the importance of the FFT, let's first examine the amount of calculations required to perform a DFT.

Suppose we have a discrete signal x[n] of length N in the time domain. Performing the DFT on x[n] will give us its frequency domain representation X[k] of the same length, where k is an integer. The DFT of x[n] is given by 

$$X[k] = \sum_{n=0}^{N-1} x[n]e^{-jk\omega_0n}$$

where $x[n]$, $X[k]$ are of length $N$ and $\omega_0 = 2\pi/N$

$\omega_0$ is the fundamental frequency of the signal, therefore each $\omega_0k$ corresponds to a different rage of frequencies. To analyze each sample at each frequency, each $x[n]$ is multiplied by the frequency term, $e^{-jk\omega_0n}$. The resulting summation indicated how much each frequency appears in the original signal.
