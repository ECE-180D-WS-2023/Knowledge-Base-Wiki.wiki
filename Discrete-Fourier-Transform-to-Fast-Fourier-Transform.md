# Discrete Fourier Transform to Fast Fourier Transform

Did you know that the Fast Fourier Transform algorithm could have stopped the nuclear arms race if it had been (re)discovered earlier? Regardless of this missed opportunity, this algorithm is still arguably one of the most powerful tools ever invented. Every form of digital signal processing you can think of, including wifi, 5G, sonar, radar, LiDar, the music you listen to, and the last YouTube video you watched, relies on FFT. In other words, FFT is the strongest bridge between the time and frequency domains that we have.

To gain a deeper appreciation for the Fast Fourier Transform (FFT), it is important to understand its advantages over other signal transforms. The Fourier Transform (FT) provides a continuous signal in both the time and frequency domains, while the Discrete-Time Fourier Transform (DTFT) offers a discrete signal in the time domain but is continuous in the frequency domain. Unfortunately, the limitation of these transforms is that they require infinite data points to perform an accurate analysis, which is impossible for our computers to handle. However, this issue can be resolved by implementing the Discrete Fourier Transform (DFT), which provides a discrete signal in both domains. Despite this, the DFT can still be computationally demanding due to the large number of calculations required. This is where the FFT shines, as it significantly reduces the number of computations needed to perform the same analysis, making it a more efficient choice for signal processing.

## How does Discrete Fourier Transform (DFT) work?

To understand the importance of the FFT, let's first examine the number of calculations required to perform a DFT.

Suppose we have a discrete signal x[n] of length N in the time domain. Performing the DFT on x[n] will give us its frequency domain representation X[k] of the same length, where k is an integer. The DFT of x[n] is given by 

$$X[k] = \sum_{n=0}^{N-1} x[n]e^{-jk\omega_0n}$$

where $x[n]$, $X[k]$ are of length $N$ and $\omega_0 = 2\pi/N$

$\omega_0$ is the fundamental frequency of the signal, therefore each $\omega_0k$ corresponds to a different rage of frequencies. To analyze each sample at each frequency, each $x[n]$ is multiplied by the frequency term, $e^{-jk\omega_0n}$. The resulting summation indicated how much each frequency appears in the original signal.

For a better understanding, let's look at an example. Suppose we have $x[n] = u[n] - u[n-10]$

<!-- figure 1 -->

The graph shows that these sample points form a line, which can be intuitively interpreted as having zero frequencies. Let's verify if our DFT aligns with this intuition.
$$X[k] = \sum_{n=0}^{9}x[n]e^{-jk\frac{2\pi}{10}n} = \sum_{n=0}^{9} (u[n] - u[n-10])e^{-jk\frac{2\pi}{10}n} = \sum_{n=0}^{9}(e^{-jk\frac{2\pi}{10}})^n = \frac{1-e^{-jk\frac{2\pi}{10}(10)}}{1-e^{-jk\frac{2\pi}{10}}}$$

$$X[0] = lim_{k\to\infty} \frac{1-e^{-j2\pi k}}{1-e^{-jk\frac{2\pi}{10}}} = 10$$

$$X[1] = X[2] = X[3] = \dots = X[9] = 0$$
The result confirms our intuition, as $X[0] = 10$ indicates that all ten samples have a frequency of zero.

Let's consider the complexity of the DFT. For instance, in the example we just explored, there are 10 distinct frequencies. The expression $$\sum_{n=0}^{9}x[n]e^{-jk\frac{2\pi}{10}n}$$ shows that each frequency is multiplied by all 10 samples, resulting in 10 x 10 = 100 complex multiplications. Therefore, the complexity of DFT is $O(n^2)$. Processing one thousand samples would require one million operations. In the early days of the nuclear arms race, DFT was used for detecting underground nuclear testing. Detecting a day's worth of testing would take three years.

## How fast is FAST Fourier Transform?

Suppose we have a signal $x[n]$ of length $2^p$. According to the DFT equation, we need to multiply our time domain signal $x[n]$ with a complex exponential $e^{-jk\omega_0n}$, which can be split into a sine and cosine wave at different frequencies depending on the value of $k$. The FFT algorithm reduces the number of computations by eliminating all the redundant operations. This is done by observing the cosine and sine behaviors at even and odd indexes separately.

 
