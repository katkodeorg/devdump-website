# Signal processing basics: sampling, the FFT and filters

Learn what survives sampling, the complex numbers behind the DFT, how bins, windows and spectrograms shape a spectrum, how the FFT gets to N log N, and how filters, correlation and resampling handle real data.

Applied AI · Core · 12 lessons · about 160 minutes · https://devdump.katkode.com/courses/signal-processing-basics

Why it matters: The FFT is a change of basis.

Prerequisites: [Linear algebra intuition: vectors, dot products and matrices](https://devdump.katkode.com/courses/study-linear-algebra-intuition-vectors-matrices-dot-products.md)

## What you will learn

- Explain aliasing and compute where a frequency above fs/2 appears after sampling
- Compute a small DFT by hand as dot products with complex sinusoids and read magnitude and phase
- Explain frequency resolution, spectral leakage and the resolution vs leakage trade-off of windows
- Explain how the FFT's butterflies reduce N squared work to N log N
- Choose between moving average, FIR, IIR and zero-phase filtering for a sensor task
- Compute spectrograms and Welch spectra, and estimate delays and periods with correlation
- Predict a filter's gain, stability and group delay from its poles and zeros
- Resample by rational factors with polyphase filters and filter long signals with overlap-add

## Lesson 1: Sampling: why a 7 Hz wave sampled at 10 Hz looks like 3 Hz

A sensor does not hand you a continuous curve. An accelerometer, microphone or power meter measures the signal once every $\Delta t$ seconds and gives you a list of numbers. The **sampling rate** is $f_s = 1/\Delta t$ samples per second (Hz). Every tool in this course (spectra, filters, the FFT) works on that list, so the first question is what the list can and cannot tell you.

Half the sampling rate, $f_s/2$, is called the **Nyquist frequency**. The **sampling theorem** (Nyquist and Shannon) says a continuous signal can be reconstructed exactly from its samples if it contains no frequencies above $f_s/2$. Steven W. Smith's *Scientist and Engineer's Guide to Digital Signal Processing* states it this way and warns that the names "Nyquist frequency" and "Nyquist rate" are used inconsistently (the Nyquist rate usually means twice the highest frequency in the signal, the lowest sampling rate the theorem allows), so always say which number you mean. To see which frequencies a list of samples contains, this course uses NumPy's `np.fft.rfft`, the fast Fourier transform for real-valued input. It returns a **spectrum**: one number per evenly spaced frequency slot, called a **bin**, and a bigger number means more of that frequency in the samples. Lesson 3 shows what it computes, and lesson 6 why it is fast.

Sampling also has an amplitude side. An analog-to-digital converter with $b$ bits rounds each value to one of $2^b$ levels. Smith (Ch. 3.1) models the rounding error as added random noise, uniform between $-\tfrac{1}{2}$ and $+\tfrac{1}{2}$ LSB (least significant bit, one level step), with a mean of 0 and a standard deviation of $1/\sqrt{12} \approx 0.29$ LSB. An 8-bit converter therefore adds RMS noise of about $0.29/256 \approx 1/900$ of full scale, and a 16-bit one about $1/227{,}000$. Unlike aliasing, this error does not turn one frequency into another; it is a small, random floor whose size the number of bits sets. The model fails when the input stays at almost the same value for many samples: the output sticks on one level and the error looks like distortion. **Dither**, a little random noise added before conversion, makes the output flicker between neighboring levels, so averaging many samples recovers values that fall between them.

**Predict:** A 7 Hz cosine is sampled at 10 Hz for one second (10 samples). You run `np.fft.rfft` on those 10 samples and look for the biggest peak. At which frequency is it?

*Answer:* The peak is at **3 Hz** (bin 3 of the 6 bins 0, 1, ..., 5 Hz), with height 5 (a cosine of amplitude 1 gives a peak of $N/2 = 10/2$, as lesson 3 shows) and every other bin 0. Nothing in the data says 7 Hz. The 10 samples of the 7 Hz cosine are identical to the samples of a 3 Hz cosine: our script finds a largest difference of about $3 \times 10^{-15}$, which is floating point rounding.

**Animation: Two different waves, the same ten samples**
1. The true signal is a 7 Hz cosine. The dots are its samples every 0.1 s: 1, -0.31, -0.81, 0.81, 0.31, -1, and so on.
2. A 3 Hz cosine passes through every one of the same dots. Between samples the waves differ, but the samples never see that.
3. Given only the dots, the simplest explanation below the 5 Hz Nyquist frequency is 3 Hz. That is aliasing: the 7 Hz wave has taken on a 3 Hz identity.

The general rule: a frequency $f$ sampled at $f_s$ shows up at the distance from $f$ to the nearest whole multiple of $f_s$. For $f_s = 10$ Hz:

- 1, 3, 5 Hz stay as they are (at or below 5 Hz)
- 7 Hz shows as 3 Hz, 9 Hz as 1 Hz
- 11 Hz as 1 Hz, 13 Hz as 3 Hz, 17 Hz as 3 Hz, 23 Hz as 3 Hz

Smith notes that aliasing can also flip the phase (the phase is where in its cycle a wave starts): the samples of a 7 Hz *sine* at 10 Hz equal the samples of a 3 Hz sine multiplied by -1.

$$
f_{\text{apparent}} = \left| f - f_s \cdot \operatorname{round}(f / f_s) \right|
$$
*Folding rule for a real sinusoid of frequency f sampled at rate f_s. The result always lies between 0 and f_s/2.*

**Animation: The folding zigzag: true frequency vs what you measure**
1. At fs = 10 Hz the line climbs to 5 Hz (fs/2), then folds back down. Read the curve at the 7 Hz line: it shows 3 Hz.
2. At fs = 8 Hz, 7 Hz sits just below 8, so it folds all the way down to 1 Hz. Lower sampling rates fold more of the spectrum.
3. At fs = 20 Hz the Nyquist frequency is 10 Hz, so 7 Hz is measured correctly. Drag the slider: anything right of the fs/2 line folds back.

To prevent aliasing, remove content above $f_s/2$ before it can fold. The tool is a **low-pass filter**, one that keeps low frequencies and removes high ones (lesson 7 builds them). Placed in front of the analog-to-digital converter, the chip that takes the samples, it is called an **anti-aliasing filter**. A common design is the Chebyshev type I: a recursive low-pass, a relative of the Butterworth filter in lesson 9, that accepts a small ripple in the kept band to get a steeper cutoff. Its order is how many past outputs its digital form feeds back (its number of poles), and a higher order cuts more sharply.

> **warn:** Aliasing cannot be undone after sampling: once 7 Hz and 3 Hz produce the same numbers, no algorithm can tell them apart. Remove content above $f_s/2$ *before* sampling (an analog anti-aliasing filter) or before you downsample. SciPy's `scipy.signal.decimate` does this for you: it applies an anti-aliasing filter (by default an order 8 Chebyshev type I) before keeping every q-th sample.

> **key:** Frequencies above $f_s/2$ do not disappear when you sample. They fold into the range 0 to $f_s/2$ and pretend to be something else.

**Quiz:** A vibration sensor samples at 100 Hz. A motor nearby vibrates at 130 Hz. Where does the motor appear in your spectrum?
A. Nowhere: it is above 50 Hz, so it is filtered out by sampling
B. At 130 Hz, beyond the last bin
C. At 30 Hz
D. At 50 Hz, piled up at the Nyquist frequency

*Answer:* C. At 30 Hz. 130 Hz is 30 Hz away from the nearest multiple of 100 Hz (which is 100), so it folds to 30 Hz. Sampling is not a filter: energy above fs/2 is not removed, it is relabeled. This is why sensors need an anti-aliasing filter before the analog-to-digital converter.

**Quiz:** You have 1000 Hz sensor data and want 100 Hz. A colleague writes `y = x[::10]`, Python slicing that keeps every 10th sample. What is the problem?
A. Nothing: keeping every 10th sample is exactly what downsampling means
B. Content between 50 and 500 Hz folds into the 0 to 50 Hz band, because nothing removed it first
C. The result has the wrong length; it should be `x[::100]`
D. Slicing shifts the phase by half a sample, which is the only error

*Answer:* B. Content between 50 and 500 Hz folds into the 0 to 50 Hz band, because nothing removed it first. Keeping every 10th sample makes the new Nyquist frequency 50 Hz. Anything in the original data between 50 and 500 Hz now aliases into 0 to 50 Hz. Low-pass filter first, or use `scipy.signal.decimate(x, 10)`, which filters then downsamples.

## Lesson 2: Complex numbers and phasors: the language the DFT is written in

The next lesson writes the DFT with complex numbers, so this lesson builds them from the 2D vectors of the linear algebra prerequisite. A **complex number** $a + bi$ is just the point $(a, b)$ in a plane: $a$ is its **real part** (the horizontal axis) and $b$ its **imaginary part** (the vertical axis). Tiny example: $3 + 4i$ is the point $(3, 4)$. Adding complex numbers adds the vectors: $(3 + 4i) + (1 - i) = 4 + 3i$. The new ingredient is the symbol $i$, defined by $i^2 = -1$, which makes multiplication do something geometric.

Like any 2D vector, a complex number has a length and a direction. The **magnitude** $|z| = \sqrt{a^2 + b^2}$ is its distance from 0, and the **phase** (or angle) is measured from the positive real axis, counterclockwise. For $3 + 4i$: magnitude 5, phase 53.13 degrees. NumPy writes $i$ as `j`: `abs(3+4j)` is `5.0` and `np.degrees(np.angle(3+4j))` is `53.13`. Smith's *Guide* calls these the rectangular form (real and imaginary parts) and the polar form (magnitude and phase) of the same number.

Multiply out $(a + bi)(c + di)$ using $i^2 = -1$ and you get $(ac - bd) + (ad + bc)i$. The pattern hiding in that formula: **multiplying complex numbers multiplies their magnitudes and adds their phases** (Smith, Eq. 30-13). Multiplying by $i$ (magnitude 1, phase 90 degrees) turns a point a quarter turn counterclockwise: $i(3 + 4i) = 3i + 4i^2 = -4 + 3i$, still magnitude 5, now at 143.13 degrees. A second check: $(1 + 2i)(3 + 4i) = -5 + 10i$, whose magnitude is $5\sqrt{5} = 11.18$ and whose phase is $63.43 + 53.13 = 116.57$ degrees.

Why write these numbers as exponentials? The point at angle $\theta$ on the **unit circle** (the circle of radius 1) is $\cos\theta + i\sin\theta$. Multiplying two such points adds their angles, which is exactly how exponents behave ($e^{\alpha}e^{\beta} = e^{\alpha + \beta}$), so it is natural to name that point $e^{i\theta}$. That is **Euler's formula**. It can be proven by expanding $e^{ix}$ as a Taylor series, but Smith advises not to spend long on the proof, and the rotation picture is all the DFT needs. Note that $e^{-i\theta}$ is the same angle measured clockwise: the DFT's basis vectors turn clockwise.

$$
e^{i\theta} = \cos\theta + i\sin\theta, \qquad z = |z|\, e^{i\varphi}, \qquad \left(r_1 e^{i\alpha}\right)\left(r_2 e^{i\beta}\right) = r_1 r_2\, e^{i(\alpha + \beta)}
$$
*Euler's formula names the point at angle theta on the unit circle. Written as magnitude times e to the i phase, 'multiply magnitudes, add angles' becomes the ordinary rule for exponents.*

**Animation: The 8th roots of unity: powers of W, one eighth of a turn apart**
1. W = e^(-2 pi i/8) is one eighth of a turn clockwise. Its powers W^0 to W^7 land on 8 evenly spaced points of the unit circle, and W^8 = 1 again. Each is an 8th root of unity: raised to the 8th power it gives 1.
2. W^2 = -i is a quarter turn clockwise (straight down) and W^6 = +i is three quarters (straight up). The entries 0.71 are cos 45 degrees = sqrt(2)/2 = 0.7071, rounded.
3. Multiply W^3 (at -135 degrees) by W^6 (at -270 degrees). The magnitudes are both 1, and the angles add to -405 degrees, which is -45 degrees after removing one full turn.
4. So W^3 x W^6 = W^9 = W^1. In numbers: (-0.7071 - 0.7071i) x i = 0.7071 - 0.7071i. Powers of W only matter modulo 8, a fact the FFT lesson relies on.

A **phasor** packs a sinusoid's amplitude and phase into one complex number. The sinusoid $A\cos(\omega n + \varphi)$, with angular frequency $\omega$ in radians per sample, is the real part of $A e^{i\varphi} e^{i\omega n}$: a point of length $A$ that starts at angle $\varphi$ and turns by $\omega$ every sample, and the cosine is its shadow on the real axis. Example: $2\cos(2\pi n/8 + \pi/3)$ has the phasor $2e^{i\pi/3} = 1 + 1.7321i$, and the real parts of $2e^{i\pi/3}e^{i2\pi n/8}$ for $n = 0$ to $7$ are 1, -0.5176, -1.7321, -1.9319, -1, 0.5176, 1.7321 and 1.9319, exactly the samples of the cosine.

**Animation: A turning phasor and its two shadows**
1. At t = 0 the phasor e^(i 2 pi t) points along the real axis: real part 1, imaginary part 0. Read both curves at the 'now' line.
2. After one eighth of a cycle it has turned 45 degrees: real part 0.71, imaginary part 0.71.
3. A quarter turn: real part 0, imaginary part 1. The real part traces a cosine and the imaginary part a sine, a quarter cycle behind it.
4. Half a turn: real part -1. One full turn per cycle, so the speed of turning is the frequency. Drag the slider to move the phasor.

Real signals have no imaginary part, so how can complex sinusoids describe them? Add a phasor turning counterclockwise to its mirror image turning clockwise: the imaginary parts cancel and the real parts add. That gives the identities below (Smith, Eq. 31-4): a real cosine is **two phasors, at frequency $+f$ and $-f$, each of half the amplitude**. In Smith's words, positive and negative frequencies have equal status, and it takes one half of each to form the complete wave.

$$
\cos\theta = \tfrac{1}{2}e^{i\theta} + \tfrac{1}{2}e^{-i\theta}, \qquad \sin\theta = \tfrac{1}{2i}e^{i\theta} - \tfrac{1}{2i}e^{-i\theta}
$$
*Every real sinusoid of amplitude A is a pair of counter-rotating phasors of size A/2.*

**Animation: Two counter-rotating phasors make one real cosine**
1. The +f phasor of size 1/2: its real part is 0.5 cos and its imaginary part 0.5 sin.
2. Its mirror turns the other way (frequency -f). Its real part is the same 0.5 cos, but its imaginary part is -0.5 sin, the exact opposite.
3. Added together, the imaginary parts cancel to 0 at every instant and the real parts add up to a full cosine of amplitude 1.

This picture explains two rules the next lessons use. First, a DFT bin measures one phasor, so a real sinusoid of amplitude $A$ shows up in two bins, at $+k$ and $-k$, each holding $N \cdot A/2$; that is why the amplitude is read as $2|X[k]|/N$. Second, the two phasors of a real signal are mirror images, **complex conjugates** of each other: the conjugate of $a + bi$ is $a - bi$ (same real part, opposite imaginary part), written $\overline{z}$ or `np.conj(z)`. So the bin at $-k$, which NumPy stores at index $N - k$, is the conjugate of the bin at $k$.

```
import numpy as np
z = 3 + 4j
print(abs(z), round(np.degrees(np.angle(z)), 2))   # 5.0 53.13
print(1j * z)                    # (-4+3j): a quarter turn
W = np.exp(-2j * np.pi * np.arange(8) / 8)  # 8th roots of unity
print(np.round(W[3] * W[6], 4), np.round(W[1], 4))  # both (0.7071-0.7071j)
n = np.arange(8)
theta = 2 * np.pi * 2 * n / 8
x = np.cos(theta)
two = 0.5 * np.exp(1j * theta) + 0.5 * np.exp(-1j * theta)
print(np.allclose(x, two))       # True: two half-size phasors
print(np.round(np.fft.fft(x)[[2, 6]].real, 6))  # [4. 4.]: N/2 in bins +2 and -2
```
*Every number in this lesson, checked with NumPy.*

**Quiz:** The +f phasor of $\sin\theta$ has the coefficient $\tfrac{1}{2i}$. Which number is that, and what does it predict for the DFT of a pure sine?
A. 1/2: a sine and a cosine look the same to the DFT
B. i/2: a sine's positive-frequency bin is positive imaginary
C. -i/2: a sine's positive-frequency bin is negative imaginary
D. -1/2: a sine is a cosine with negative amplitude

*Answer:* C. -i/2: a sine's positive-frequency bin is negative imaginary. Multiply top and bottom by i: 1/(2i) = i/(2 i^2) = -i/2. A sine's +f component is negative imaginary and its -f component is +i/2, conjugates as they must be. The next lesson's toy signal shows exactly this: a sine in bin 2 gives X[2] = -4i, where a cosine would give a real 4.

**Quiz:** You multiply a complex number $z$ by $W = e^{-2\pi i/8}$ three times. What happened to $z$?
A. It turned 135 degrees clockwise and kept its magnitude
B. Its magnitude shrank by a factor of 8 cubed
C. It turned 135 degrees counterclockwise
D. Its real and imaginary parts swapped

*Answer:* A. It turned 135 degrees clockwise and kept its magnitude. |W| = 1, so the magnitude does not change, and each multiplication adds W's angle of -45 degrees (clockwise). Three times gives -135 degrees. The minus sign in the DFT's e^(-2 pi i k n / N) is why its basis vectors turn clockwise as n grows.

## Lesson 3: The DFT: one dot product per complex sinusoid

From the linear algebra prerequisite: if the basis vectors are orthogonal, the coordinate of a vector along one basis vector is just a dot product (divided by that basis vector's squared length). The **discrete Fourier transform (DFT)** is exactly this, using sampled sinusoids as the basis. For $N$ samples there are $N$ basis vectors, one per frequency $k = 0, 1, \dots, N-1$, where frequency $k$ means $k$ whole cycles across the $N$ samples. Each basis vector is a **complex sinusoid**, a phasor from lesson 2 turning clockwise. By Euler's formula, $e^{-i\theta} = \cos\theta - i\sin\theta$, so one complex number per sample holds a cosine (the real part) and a negative sine (the imaginary part). Basis vector $k$ uses $\theta = 2\pi k n / N$ at sample $n$, which turns $k$ full circles over the $N$ samples. So $X[k]$, the coordinate for frequency $k$, is the sum over $n$ of $x[n]$ times $e^{-2\pi i k n / N}$.

$$
X[k] = \sum_{n=0}^{N-1} x[n]\, e^{-2\pi i k n / N} = \sum_{n} x[n] \cos\!\left(\tfrac{2\pi k n}{N}\right) \; - \; i \sum_{n} x[n] \sin\!\left(\tfrac{2\pi k n}{N}\right)
$$
*The DFT as NumPy defines it. The real part is a dot product with a cosine, the imaginary part a dot product with a negative sine.*

A toy signal with $N = 8$: $x = [1, 2, 1, 0, 1, 2, 1, 0]$. It is $1 + \sin(2\pi \cdot 2n/8)$: a constant 1 plus a sine that makes 2 full cycles over the 8 samples. Let us compute its DFT by hand, one row of the DFT matrix at a time. Row $k$ of the cosine matrix holds $\cos(2\pi k n / 8)$ for $n = 0..7$, and $0.71$ is $\sqrt{2}/2$ rounded.

**Animation: The 8-point DFT matrix, row by row**
1. Real part of the DFT matrix: row k is a cosine with k cycles across 8 samples. Row 0 is all ones; row 4 alternates +1, -1 (the fastest wave 8 samples can show).
2. Row 0 dot x = 1+2+1+0+1+2+1+0 = 8. That is the sum of the signal, so X[0]/N = 1 is its mean.
3. Row 1 dot x: the terms are 1, 1.41, 0, 0, -1, -1.41, 0, 0, which cancel to 0. x has no 1-cycle component.
4. Row 2 (cosine, 2 cycles) dot x: 1 + 0 - 1 + 0 + 1 + 0 - 1 + 0 = 0. The 2-cycle part of x is a sine, so the cosine misses it.
5. Now the imaginary part, -sin(2 pi k n / 8). Row 2 dot x: only n=1 and n=5 are nonzero, giving -2 + -2 = -4. So X[2] = 0 - 4i.
6. Row 6 of the sine part gives +4, so X[6] = +4i, the complex conjugate of X[2] (same real part, imaginary part with its sign flipped). Apart from cosine row 0, every other row of both matrices dots to 0.

**Animation: Magnitude |X[k]| as the rows are computed**
1. After row 0: X[0] = 8 (the constant). The magnitude |X[k]| is the length of the complex number: the square root of its real part squared plus its imaginary part squared.
2. After row 2: |X[2]| = |-4i| = 4 (the 2-cycle sine).
3. All 8 rows: |X| = [8, 0, 4, 0, 0, 0, 4, 0]. np.fft.fft(x) returns the same numbers.

Reading the result:

- **Mean**: $X[0]/N = 8/8 = 1$.
- **Amplitude** of the sinusoid in bin $k$ (for $0 < k < N/2$): $2|X[k]|/N = 2 \cdot 4 / 8 = 1$, the amplitude of our sine. Why 2 over N (lesson 2): a real sinusoid of amplitude $A$ is the sum of two complex sinusoids, one at $+k$ and one at $-k$, each of size $A/2$, and the dot product adds up $N$ samples of the matching one, so $|X[k]| = N A / 2$.
- **Phase**: $X[2] = -4i$ is purely imaginary, which says sine, not cosine.
- **Mirror**: bin 6 is really frequency $-2$ (NumPy's `fftfreq` lists bins $N/2$ to $N-1$ as negative frequencies). For real input $X[N-k]$ is the complex conjugate of $X[k]$, so `np.fft.rfft` returns only the $N/2 + 1 = 5$ non-negative bins.

$$
F_{kn} = e^{-2\pi i k n / N}, \qquad F F^{H} = N I, \qquad x = \tfrac{1}{N} F^{H} X
$$
*The rows of F are orthogonal, each with squared length N. So the inverse DFT is the conjugate transpose divided by N: a change of basis and back, with nothing lost.*

Why are the rows orthogonal? Row $k$ dotted with the conjugate of row $k'$ is $\sum_{n=0}^{N-1} W^{(k-k')n}$, a sum of powers of one root of unity (lesson 2). If $k = k'$ every term is 1 and the sum is $N$. Otherwise the geometric series formula gives $(1 - W^{(k-k')N})/(1 - W^{k-k'})$: the numerator is $1 - 1 = 0$, because a root of unity to the $N$-th power is 1, and the denominator is not 0 ([JOS](https://ccrma.stanford.edu/~jos/mdft/Orthogonality_DFT_Sinusoids.html)). In the picture, the $N$ terms are points spread evenly around the circle, and they cancel. For $N = 8$ and $k - k' = 1, 2, 3$, NumPy's sums are 0 to ten decimal places.

```
import numpy as np
N = 8
n = np.arange(N)
x = 1 + np.sin(2 * np.pi * 2 * n / N)       # [1, 2, 1, 0, 1, 2, 1, 0]
F = np.exp(-2j * np.pi * np.outer(n, n) / N)  # DFT matrix
X = F @ x                                     # 8 dot products
print(np.round(X, 6))       # [8, 0, -4j, 0, 0, 0, 4j, 0]
print(np.allclose(X, np.fft.fft(x)))          # True
print(np.allclose(F @ F.conj().T, N * np.eye(N)))  # True: orthogonal rows
print(np.round(np.fft.rfft(x), 6))  # [8, 0, -4j, 0, 0] (non-negative bins)
```
*Every number in this lesson, checked with NumPy.*

> **key:** The DFT is a matrix-vector product: $N$ dot products of the signal with orthogonal complex sinusoids. Each $X[k]$ says how much of frequency $k$ is present (magnitude) and where it starts (phase), and the inverse DFT rebuilds $x$ exactly.

**Quiz:** x is a real signal of length 8 and its DFT has X[3] = 2 + 5i. What is X[5]?
A. 2 + 5i
B. -2 - 5i
C. 0, because only one of a pair can be nonzero
D. 2 - 5i

*Answer:* D. 2 - 5i. For real input, X[N - k] is the complex conjugate of X[k]. Here N - 3 = 5, so X[5] = 2 - 5i. This symmetry is why rfft can skip the upper half of the bins without losing information.

**Quiz:** In the toy example, the cosine row k=2 dotted with x gave exactly 0 even though x clearly has a 2-cycle component. Why?
A. The 2-cycle part of x is a sine, which is orthogonal to the 2-cycle cosine; the sine row picks it up instead
B. The DFT can only detect cosines, so the sine is lost
C. Rounding 0.71 to two decimals cancelled the sum
D. Bin 2 is above the Nyquist frequency for 8 samples

*Answer:* A. The 2-cycle part of x is a sine, which is orthogonal to the 2-cycle cosine; the sine row picks it up instead. Over a whole number of cycles, a sine and a cosine of the same frequency are orthogonal. That is why each bin needs two dot products (or one complex one): the cosine part measures the in-phase component, the sine part the quadrature component (quadrature means a quarter cycle out of step). Together they give magnitude 4 and phase.

## Lesson 4: Frequency bins, resolution and spectral leakage

Bin $k$ corresponds to the frequency $k \cdot f_s / N$ Hz. The spacing between bins, the **frequency resolution**, is $\Delta f = f_s / N = 1 / (N \Delta t)$, which is one over the duration of the recording. Example: $N = 32$ samples at $f_s = 32$ Hz is one second of data, so the bins sit at 0, 1, 2, ..., 16 Hz (17 bins from `rfft`).

```
import numpy as np
fs, N = 32, 32
print(np.fft.rfftfreq(N, d=1/fs))   # [0. 1. 2. ... 16.]  17 bins, 1 Hz apart
print(fs / N)                         # 1.0 Hz resolution = 1 / (1 second)
```
*`rfftfreq(n, d)` takes the sample spacing d = 1/fs and returns bin centers in Hz.*

**Predict:** A 4 Hz cosine sampled for exactly 1 s gives a single nonzero bin at 4 Hz. Now use a 4.5 Hz cosine instead, halfway between bins 4 and 5. What do you expect the spectrum to look like?

*Answer:* Not two neat half-height bars. The energy smears across **every** bin: bins 4 and 5 are at 0.92 and 1.00 of the peak, but even bin 0 is at 0.09 and bin 12 is only 19.4 decibels (dB) below the peak. Decibels compare two amplitudes on a log scale, $20 \log_{10}$ of their ratio, so 19.4 dB below means about 0.11 of the peak, and every 20 dB is another factor of 10. This smearing is called **spectral leakage**.

**Animation: Leakage with and without a Hann window (N = 32, fs = 32 Hz)**
1. 4 Hz cosine, no window: exactly 4 cycles fit in the 32 samples, so it matches basis vector k=4 and every other bin is 0.
2. 4.5 Hz cosine, no window: 4.5 cycles do not fit. Energy leaks into every bin, from 0.09 at 0 Hz to 0.15 at 9 Hz (normalized to the peak).
3. Same 4.5 Hz signal times a Hann window (a taper that fades the block in and out, explained below): far bins collapse (0.004 at 9 Hz; bin 12 drops from -19.4 dB to -61.2 dB). Near bins 3 and 6 still hold 0.20.
4. The price: an on-bin 4 Hz cosine with a Hann window now covers three bins (0.5, 1, 0.5). The window widens the peak, so close tones are harder to separate.

Why leakage happens: the DFT basis only contains sinusoids that complete a whole number of cycles in $N$ samples. A 4.5 Hz tone is not any one of them, so its dot product with *every* basis vector is nonzero. Another view, from Smith's chapter on DFT applications: taking a finite block multiplies the endless signal by a rectangular window, and that sudden cut at both ends spreads a sharp peak into a peak with long tails.

A **window** fixes the cut by fading the block in and out. The Hann window is $w[n] = 0.5 - 0.5\cos(2\pi n / N)$, which starts at 0, peaks at 1 in the middle and falls back toward 0 at the end (this is the periodic form, used here). Multiply the samples by $w$, then take the FFT. Two side effects, both visible above: the main peak gets wider (resolution gets worse), and the peak height scales by the window's mean, $\sum w / N = 16/32 = 0.5$ here. Smith summarizes the choice of window as a trade-off between resolution (peak width) and spectral leakage (tail height). The figure below compares relatives of Hann: Hamming, a raised cosine that stops just short of 0 at the ends; Blackman and flat-top, which add more cosine terms; and Kaiser, whose parameter beta trades main lobe width for side lobe height.

**Animation: Six windows compared, measured on 32-point periodic windows**
1. Highest side lobe in dB below the main peak (taller is better): rectangular 13.2, Hann 31.5, Hamming 41.8, Blackman 58.1, flat-top 83.2, Kaiser 63.8. Side lobes decide how far leakage reaches.
2. Main lobe width, null to null, in bins (shorter is better): 2, 4, 4, 6, 10 and 5.8. A wide main lobe merges close tones; every gain in side lobes is paid for here.
3. Scalloping loss in dB: how much too low a tone halfway between two bins reads (shorter is better). Rectangular 3.92, Hann 1.42, Hamming 1.75, Blackman 1.10, flat-top 0.01, Kaiser 1.11.

> **tip:** Which window when ([Harris, 1978](https://web.mit.edu/xiphmont/Public/windows.pdf), catalogs these trade-offs): **Hann** is the everyday default. **Hamming** lowers the highest side lobe, same main lobe width. **Blackman** or **Kaiser** with a large beta when a weak tone sits near a strong one. **Flat-top** for reading amplitudes (0.01 dB scalloping), at the cost of a main lobe 10 bins wide. SciPy lists Kaiser beta 5 as similar to Hamming, 6 to Hann and 8.6 to Blackman.

> **warn:** Zero-padding does not improve resolution. Smith: padding a 256-point signal to 2048 points gives 1025 spectrum samples, but "the added zeros don't change the shape of the spectrum, they only provide more samples in the frequency domain." To separate two close frequencies you need a longer *recording*.

> **tip:** In SciPy, `scipy.signal.windows.hann(M, sym=True)` is the default symmetric window meant for filter design. For spectral analysis the docs recommend the periodic version, `sym=False`, which is what this lesson uses.

**Quiz:** You record 2 s of data at 1000 Hz and need to tell apart tones at 50.0 Hz and 50.3 Hz. What helps?
A. Zero-pad to 8 times the length before the FFT
B. Sample at 4000 Hz instead of 1000 Hz for the same 2 s
C. Record for longer: at least several seconds, since the bin spacing is 1/duration
D. Apply a Hann window, which sharpens peaks

*Answer:* C. Record for longer: at least several seconds, since the bin spacing is 1/duration. Resolution is fs/N = 1/duration. Two seconds gives 0.5 Hz bins, too coarse for a 0.3 Hz gap; you need more than 1/0.3 = 3.3 s, and more still with a window, which widens peaks. A higher fs adds bins at high frequencies but keeps the spacing at 1/duration. Zero-padding only interpolates the same blurred spectrum.

**Quiz:** Audio at 48000 Hz is analyzed with a 4096-point FFT. What is the spacing between frequency bins?
A. About 11.7 Hz
B. 4096 Hz
C. About 0.085 Hz
D. 24000 Hz

*Answer:* A. About 11.7 Hz. Bin spacing is fs/N = 48000/4096 = 11.71875 Hz. 24000 Hz is the Nyquist frequency (the last rfft bin), not the spacing. A 4096-sample block lasts about 85 ms, and the spacing is the inverse of that duration.

## Lesson 5: Spectrograms and averaged spectra: STFT and Welch

One FFT of a whole recording says which frequencies are present, but not *when*. A bird call that sweeps upward, a motor speeding up, a spoken word: their frequencies change over time, and a single spectrum blurs them together. The fix is simple. Cut the signal into short overlapping blocks, window each block (lesson 4), and take an FFT of each. The spectra side by side form the **short-time Fourier transform (STFT)**, and its magnitude drawn as an image is a **spectrogram**: time across, frequency up, brightness for magnitude.

Three numbers define an STFT. The **window length** $L$ (samples per block) sets the frequency resolution, $\Delta f = f_s / L$, exactly as in lesson 4 but for one block. The **hop** $H$ is how many samples the window moves between blocks, and the **overlap** is $L - H$. SciPy's `ShortTimeFFT` documents it this way: column $p$ of the STFT is the FFT of the window placed at time $p \cdot H / f_s$, and its bins are $f_s / L$ apart (for an FFT as long as the window). Example: at $f_s = 100$ Hz, a 0.2 s window is $L = 20$ samples, so its bins are 5 Hz apart; a 1 s window gives 1 Hz bins.

**Animation: Spectrogram of a chirp sweeping 5 to 40 Hz (fs = 100 Hz, L = 20)**
1. Each column is the Hann-windowed FFT of one 0.2 s block, normalized to the largest value; columns are block centers in seconds, 0.5 s apart (simplified: a real spectrogram overlaps its blocks). The ridge climbs with the frequency.
2. First block, centered at 0.25 s, chirp at about 6.5 Hz: energy in the 5 and 10 Hz rows. The 0 Hz cell (0.53) is where the tone's wide main lobe overlaps its negative-frequency mirror, and it changes with the block's exact start. 5 Hz bins and a 4-bin Hann main lobe show nothing finer.
3. At 3.25 s the true frequency is 24 Hz. The brightest cell is 25 Hz (0.97), with 0.66 at 20 Hz and 0.35 at 30 Hz: the ridge is about 15 Hz thick.
4. Last block, 5.75 s, true frequency 38.5 Hz: brightest at 40 Hz. A short window follows the sweep in time, but each frequency reading is only good to a few 5 Hz bins.

That is the STFT's central trade-off. A short window pins events down in time but has wide bins and a wide main lobe; a long window resolves close frequencies but averages over everything that happens inside it. The block's duration $L / f_s$ and the bin spacing $f_s / L$ multiply to 1, so you cannot shrink both. Below, the same two tones, 10 Hz and 14 Hz, are analyzed with a 0.2 s and a 1 s Hann window. Both FFTs are zero-padded to 100 points so they are drawn on the same 1 Hz grid; padding adds samples of the spectrum, not resolution.

**Animation: Two tones, 10 and 14 Hz, through a short and a long window**
1. 1 s window (1 Hz bins): two clean peaks at 10 and 14 Hz, 0.5 at each neighbor and 0 at 12 Hz. The tones are resolved, but anything shorter than 1 s is smeared across the block.
2. 0.2 s window: each main lobe is about 20 Hz wide, so the tones overlap and their phases in the block set the shape. This block gives one broad hump (0.84 to 1.0) with bumps at 8 and 16 Hz; other starts peak at 12 Hz or dip to 0.21 there. Unresolved.

```
import numpy as np
from scipy import signal
from scipy.signal import ShortTimeFFT
fs = 100
t = np.arange(600) / fs
x = signal.chirp(t, f0=5, t1=6, f1=40, method='linear')
L, hop = 64, 16
w = signal.windows.hann(L, sym=False)
SFT = ShortTimeFFT(w, hop=hop, fs=fs, phase_shift=None)
S = SFT.stft(x)                    # one column per time slice
print(SFT.delta_f, SFT.delta_t)    # 1.5625 0.16  (Hz per bin, s per hop)
# slice p is centered on sample p*hop, so it starts m_num_mid earlier
ok = True
for p in range(4, 30):             # slices fully inside the signal
    s = p * hop - SFT.m_num_mid
    mine = np.fft.rfft(x[s:s + L] * w)
    ok &= np.allclose(mine, S[:, p - SFT.p_min])
print(ok)                          # True
```
*An STFT is a loop of windowed rfft calls. phase_shift=None turns off the class's default phase reference (the window center); the magnitudes agree either way. Run with SciPy 1.13.*

The second problem is noise. To describe a random signal you want its **power spectral density (PSD)**: how its power (mean square value) is spread over frequency, in units squared per Hz. The simplest estimate is the **periodogram**, the scaled squared magnitude of one FFT of the whole record. Smith reports the surprise: a longer DFT gives finer bins but the same noise level, because the extra information is diluted across the extra bins. In the measurement below, periodogram bins of **white noise** (independent random samples, so equal power at every frequency) scatter by about 100% of their mean, at any record length.

**Predict:** White noise (standard deviation 1) plus a 12 Hz tone, sampled at 128 Hz. You compute a periodogram of 10 s, then of 100 s. How does the bin-to-bin scatter of the noise floor (standard deviation over mean, from 20 to 60 Hz) change?

*Answer:* It does not shrink. Our script (seed 3) measures **1.02** for 10 s and **0.995** for 100 s: ten times the data bought ten times finer bins (0.1 Hz down to 0.01 Hz), not a smoother floor. The tone's bin does grow relative to the floor (from about 100 to 850 times its mean), because a sinusoid's energy stays in one bin while the noise is spread over more of them.

**Welch's method** trades resolution for stability: split the record into overlapping segments of `nperseg` samples, window each one, take each segment's periodogram, and average them (JOS, *Spectral Audio Signal Processing*). Averaging $K$ independent estimates divides the scatter by about $\sqrt{K}$, which Smith states as noise falling with the square root of the number of segments. `scipy.signal.welch(x, fs, nperseg=256)` uses a periodic Hann window and, by default, `noverlap = nperseg // 2`; the docs call 50% overlap a reasonable trade-off for Hann, and with no overlap it is Bartlett's method. JOS suggests a typical starting point: segment length and segment count both near the square root of the number of samples.

**Animation: Noise-floor scatter and bin spacing, periodogram vs Welch**
1. Scatter (std / mean) of the PSD from 20 to 60 Hz. Periodograms stay near 1.0 at any length. Welch on the 100 s record: 24 segments of 1024 give 0.20, and 99 segments of 256 give 0.10, close to 1 over the square root of the count.
2. The price, in Hz between bins: 0.1 and 0.01 for the periodograms, 0.125 with 1024-sample segments, 0.5 with 256. Shorter segments give a smoother floor and coarser bins.

Two scalings answer two questions. `scaling='density'` (the default) gives units squared per Hz, the right unit for noise: white noise of variance $\sigma^2 = 1$ at 128 Hz has a one-sided density of $2\sigma^2/f_s = 0.0156$, and Welch measures 0.0155. `scaling='spectrum'` gives units squared, the right unit for a tone: a sinusoid of amplitude $A$ has power $A^2/2$, so our 0.5-amplitude tone should give 0.125. Welch reports 0.146 at 12 Hz, the tone plus the noise that lands in the same bin. To read an *amplitude* from one Hann-windowed FFT instead, divide by the window's coherent gain (its mean, 0.5, lesson 4): $A \approx 2|X[k]| / (0.5N)$.

> **key:** A spectrogram is many short FFTs: the window length sets the time vs frequency trade-off and the hop sets how often you look. A noise spectrum needs averaging (Welch), because one long periodogram never gets smoother, only finer.

> **tip:** The audio courses start here: audio-embeddings-classification and speech-to-text recall the STFT and build mel filterbanks and log scaling on top of the spectrogram.

**Quiz:** You need to locate a 50 ms click and also tell apart two hums 3 Hz apart, in the same recording. What do you do?
A. One STFT with a 1 s window, which shows both
B. One STFT with a 50 ms window, zero-padded heavily to get 3 Hz resolution
C. Welch with nperseg equal to the record length
D. Two analyses: a window not much longer than 50 ms to locate the click, and one well over 1/3 s (longer still with Hann) for the hums

*Answer:* D. Two analyses: a window not much longer than 50 ms to locate the click, and one well over 1/3 s (longer still with Hann) for the hums. Bin spacing is 1 over the window duration, so 3 Hz needs well over 0.33 s, and more with a Hann window, whose main lobe is 4 bins wide. A 50 ms event needs a window not much longer than 50 ms. No single window does both. Zero-padding only interpolates the blurred spectrum, and Welch averages the timing away.

**Quiz:** Your Welch PSD of a vibration sensor is too noisy to show a weak line. You have 60 s at 1 kHz and use nperseg = 8192 (13 segments at 50% overlap). Which change smooths the floor, and what does it cost?
A. nperseg = 1024: 116 segments to average, at the cost of bins about 8 times wider (about 1 Hz)
B. nperseg = 65536: finer bins average out the noise
C. noverlap = 0: no overlap means more independent segments
D. scaling='spectrum', which removes the noise

*Answer:* A. nperseg = 1024: 116 segments to average, at the cost of bins about 8 times wider (about 1 Hz). Scatter falls roughly as 1 over the square root of the number of segments; going from 13 to 116 segments cuts it about 3 times. The bins become 1000/1024 = 0.98 Hz wide instead of 0.12 Hz. Longer segments give fewer averages, dropping the overlap gives fewer segments, not more, and scaling only changes units.

## Lesson 6: The FFT: from N squared to N log N with butterflies

Computed directly, the DFT does $N$ dot products of length $N$: about $N^2$ complex multiply-adds. For $N = 1024$ that is 1,048,576. Smith's timings on a 100 MHz Pentium put a 1024-point DFT, computed directly, at about 25 seconds, while the **fast Fourier transform (FFT)** takes about 70 ms, over 300 times faster. The FFT computes exactly the same $X[k]$; it just reorganizes the arithmetic.

J. W. Cooley and J. W. Tukey published the algorithm in 1965 ("An algorithm for the machine calculation of complex Fourier series", *Mathematics of Computation* 19, pp. 297 to 301). Both Smith and the NumPy docs note that Gauss knew the method much earlier; it became important when digital computers made it practical.

The trick is called radix-2 decimation in time: radix-2 because it halves the problem at every step (so this version needs $N$ to be a power of 2; library FFTs such as NumPy's handle any length), decimation in time because it thins out the time samples, taking every second one. Split $x$ into its even-indexed and odd-indexed samples. Each half is a signal of length $N/2$ with its own DFT, $E$ and $O$. Every output of the full DFT is then one **butterfly**: a sum and a difference of $E[k]$ and a rotated $O[k]$. Apply the split recursively and you get $\log_2 N$ stages of $N/2$ butterflies each.

Why a sum and a difference: split the DFT sum for $X[k]$ into the even samples $x[2m]$ and the odd samples $x[2m+1]$. Every odd term carries one extra factor $W^k$, where $W = e^{-2\pi i / N}$ is one $N$-th of a turn clockwise. What is left in each half uses $W^2$, one $(N/2)$-th of a turn, so each half is exactly a DFT of length $N/2$, and $X[k] = E[k] + W^k O[k]$. For the output $N/2$ places later, $E$ and $O$ repeat (they only have $N/2$ bins), while $W^{N/2}$ is half a turn, which is $-1$, so $X[k + N/2] = E[k] - W^k O[k]$. The rotation $W^k$ is called the **twiddle factor**, and drawn as two crossing wires, the pair of outputs looks like a butterfly's wings, which is where the name comes from.

$$
X[k] = E[k] + W^{k} O[k], \qquad X[k + N/2] = E[k] - W^{k} O[k], \qquad W = e^{-2\pi i / N}, \; k = 0, \dots, N/2 - 1
$$
*One butterfly produces two outputs from two inputs with one complex multiplication by the twiddle factor W^k.*

**Animation: A 4-point FFT of x = [1, 2, 1, 0]**
1. Inputs are reordered into evens (x0, x2) and odds (x1, x3). For larger N this is Smith's bit reversal sort: reverse each index's binary digits, so for 8 points 1 = 001 goes to 100 = 4, giving 0, 4, 2, 6, 1, 5, 3, 7.
2. Stage 1: two 2-point DFTs, each a sum and a difference. E = [1+1, 1-1] = [2, 0] and O = [2+0, 2-0] = [2, 2].
3. Stage 2, first butterfly (W^0 = 1): X0 = E0 + O0 = 4 and X2 = E0 - O0 = 0.
4. Second butterfly (W^1 = -i): X1 = 0 + (-i)(2) = -2i and X3 = 0 - (-i)(2) = 2i. Result [4, -2i, 0, 2i] matches np.fft.fft([1, 2, 1, 0]).

**Animation: Complex multiplications: direct DFT vs radix-2 FFT**
1. Simplified count (multiplications only): the direct DFT grows as N squared, a straight line of slope 2 on log-log axes.
2. The FFT needs (N/2) log2 N twiddle multiplications. At N = 1024 that is 5,120 vs 1,048,576 (205x); at N = 4096, 24,576 vs 16,777,216 (683x).

```
import numpy as np

def fft(a):
    a = np.asarray(a, dtype=complex)
    N = len(a)                      # N must be a power of two here
    if N == 1:
        return a
    E = fft(a[0::2])                # DFT of even samples
    O = fft(a[1::2])                # DFT of odd samples
    W = np.exp(-2j * np.pi * np.arange(N // 2) / N)
    return np.concatenate([E + W * O, E - W * O])   # N/2 butterflies

x = np.random.default_rng(0).standard_normal(1024)
print(np.allclose(fft(x), np.fft.fft(x)))   # True
```
*A textbook recursive radix-2 FFT. Library FFTs are iterative and heavily optimized, but compute the same thing.*

**Predict:** You double N from 1024 to 2048. Roughly how much more work does the direct DFT do, and how much more does the FFT do?

*Answer:* The direct DFT does **4x** the work ($N^2$). The FFT does $2048 \cdot 11 / (1024 \cdot 10) = $ **2.2x** the work: one more stage, and twice as many butterflies per stage. This is why Smith calls the FFT important for small N and "absolutely critical" for N of 1024 and above.

> **key:** The FFT is not an approximation. It returns the same numbers as the DFT matrix product, up to floating point rounding, by sharing work through $\log_2 N$ stages of $N/2$ butterflies.

**Quiz:** How many butterflies does a radix-2 FFT of N = 8 samples perform?
A. 64
B. 24
C. 8
D. 12

*Answer:* D. 12. There are log2 8 = 3 stages and each stage has N/2 = 4 butterflies, so 12 in total. 64 is the number of multiply-adds in the direct DFT (N squared), and 24 is N log2 N, which counts outputs over all stages (8 per stage), two per butterfly.

## Lesson 7: Convolution, the convolution theorem and FIR filters

A **filter** turns an input signal into an output signal. The simplest useful kind is a **finite impulse response (FIR)** filter: each output is a weighted sum of the last few inputs. The weights $h$ are called the **kernel** or **impulse response** (feed in a single 1 and the output is $h$). The operation is **convolution**, written $y = x \ast h$, where the star means convolution, not multiplication. Each weight is also called a **tap**, so a 31-tap filter has 31 weights.

$$
y[n] = \sum_{j=0}^{M-1} h[j]\, x[n - j], \qquad \text{moving average: } h[j] = \tfrac{1}{M}
$$
*Each output is a dot product of the kernel with a sliding window of the input. M is the number of weights, and a moving average gives each of the last M inputs the weight 1/M.*

**Animation: A 3-point moving average sliding along a signal**
1. The input has a block of 3s (a step up and down) and a single spike of 6 (one bad sensor reading). Each output averages x at i-1, i, i+1 (centered, like mode='same').
2. At i = 1 the window holds 0, 0, 3, so y[1] = 1. The output starts to rise one sample before the step.
3. At i = 3 the window is 3, 3, 3, so y[3] = 3. Inside the flat block the average leaves the value unchanged.
4. At i = 7 the window is 0, 6, 0, so y[7] = 2. The spike of 6 is cut to a third of its height, and spread to i = 6, 7, 8.
5. Final output [0, 1, 2, 3, 2, 1, 2, 2, 2, 0]: noise spikes shrink, but the sharp step edges become ramps. Smoothing always trades noise for edge sharpness.

Smith's *Guide* gives the moving average a strong endorsement: for reducing random white noise (lesson 5: independent samples, equal power at every frequency) while keeping the sharpest step response, no linear filter does better. Noise falls by the square root of $M$, the number of points averaged. The reason: the variances of independent values add, so a sum of $M$ samples with standard deviation $\sigma$ has variance $M\sigma^2$, and dividing by $M$ divides that by $M^2$, leaving $\sigma^2/M$, a standard deviation of $\sigma/\sqrt{M}$. Checking with NumPy on unit-variance random noise, averaging 4, 9, 25 and 100 points leaves a standard deviation of 0.49, 0.33, 0.20 and 0.098, matching $1/\sqrt{M}$.

The **convolution theorem** links this to the previous lessons: convolution in time is multiplication in frequency. The spectrum of the output is the spectrum of the input times the filter's **frequency response** $H$ (the DFT of the kernel). So a filter's effect on each frequency is just a gain, $|H(f)|$, and the FFT gives a fast way to convolve long signals.

$$
y = x \ast h \quad \Longleftrightarrow \quad Y[k] = X[k] \cdot H[k]
$$
*Convolution in time is multiplication of spectra. With the DFT this gives circular convolution: the output's end wraps onto its start. The full output of N samples and M weights has N + M - 1 samples (n = 0 to N + M - 2), so zero-pad both to that length for ordinary (linear) convolution.*

$$
Y[k] = \sum_{n} \Big(\sum_{j} h[j]\, x[n - j]\Big) W^{kn} = \sum_{j} h[j]\, W^{kj} \sum_{m} x[m]\, W^{km} = H[k]\, X[k], \qquad m = n - j
$$
*Why it holds, with indices taken modulo N (so this is circular convolution): substitute m = n - j and split W^(kn) = W^(kj) W^(km), the 'add exponents' rule from lesson 2. The double sum factors into the two DFTs.*

> **warn:** Multiplying two N-point FFTs and inverting gives *circular* convolution: the end of the output wraps around onto the start. Zero-pad first. In the toy above, padding both to 10 + 3 - 1 = 12 points makes `ifft(fft(x, 12) * fft(h, 12))` match `np.convolve(x, h)` exactly.

**Predict:** Check it with 4 samples: $x = [1, 2, 0, -1]$ and the 3-point moving average $h = [1/3, 1/3, 1/3]$. Predict what `ifft(fft(x, 6) * fft(h, 6))` returns (padded to 4 + 3 - 1 = 6), and what the unpadded `ifft(fft(x) * fft(h, 4))` returns.

*Answer:* With 6-point FFTs: **[0.333, 1, 1, 0.333, -0.333, -0.333]**, identical to `np.convolve(x, h)`. Along the way $H = [1,\ 0.333 - 0.577i,\ 0,\ 0.333,\ 0,\ 0.333 + 0.577i]$: the zeros at bins 2 and 4 are the moving average's null at $f = 1/3$ cycles per sample (one cycle every 3 samples) and its negative-frequency mirror, $-1/3$ (bin 4 of 6). With only 4 points you get **[0, 0.667, 1, 0.333]**: the last two outputs, -0.333 and -0.333, wrapped around and were added onto the first two.

What does the moving average do to each frequency? Its frequency response (Smith, Eq. 15-2) is the formula below, with $f$ in cycles per sample (the frequency in Hz divided by $f_s$, so 0.5 is the Nyquist frequency), from 0 to 0.5. It comes from adding the $M$ equal weights as $M$ evenly spaced rotations, a geometric series. The gain is zero, a **null**, wherever $\sin(\pi f M) = 0$, that is at multiples of $1/M$, because there the $M$ rotations are spread evenly around the circle and cancel:

$$
H(f) = \frac{\sin(\pi f M)}{M \sin(\pi f)}, \qquad H(0) = 1
$$

The steps for $M = 3$. Feed in the phasor $e^{i2\pi fn}$ (lesson 2): a delay of $j$ samples multiplies it by $e^{-i2\pi fj}$, so $H(f) = \tfrac{1}{3}(1 + e^{-i2\pi f} + e^{-i4\pi f})$, the average of three unit phasors $2\pi f$ apart. At $f = 0.1$ they are $1$, $0.809 - 0.588i$ and $0.309 - 0.951i$, which average to $0.706 - 0.513i$, magnitude 0.873. At $f = 1/3$ they are $1$, $-0.5 - 0.866i$ and $-0.5 + 0.866i$: three points a third of a turn apart, which cancel exactly. That is the null. At $f = 0.5$ they are $1, -1, 1$, averaging to 0.333. Summing the geometric series $\sum_{j=0}^{M-1} e^{-i2\pi fj}$ in closed form gives the formula above for any $M$.

**Animation: Moving average frequency response: drag M**
1. M = 3: gain 0.87 at f = 0.1, a null at f = 1/3, then a bump back up to 0.33 at Nyquist. A low-pass shape, but a leaky one.
2. M = 5: gain 0.65 at f = 0.1 and nulls at f = 0.2 and 0.4. The nulls sit at multiples of 1/M.
3. M = 11: the main lobe (the central hump) narrows, but the first side lobe (the next hump) still reaches 0.22. Smith: slow roll-off (gain falls slowly past the cutoff), "ghastly" stopband (the band meant to be blocked). Great smoother, bad frequency separator.

To actually separate frequency bands, use a filter designed in the frequency domain. `scipy.signal.firwin(numtaps, cutoff, fs=...)` designs an FIR low-pass by the window method. The ideal low-pass, gain 1 below the cutoff and 0 above, has a kernel shaped like the **sinc** function $\sin(\pi t)/(\pi t)$ (the inverse Fourier transform of that rectangle), which never ends. The window method cuts it to `numtaps` weights and fades the ends with a window, by default `'hamming'`, the Hamming window from lesson 4. Its result has linear phase (every frequency is delayed by the same amount), and `cutoff` is the half-amplitude point, about -6 dB. Below, both filters run at $f_s = 100$ Hz with a 10 Hz target.

**Animation: Gain per frequency at fs = 100 Hz: moving average vs firwin**
1. 10-point moving average: a null at 10 Hz, but 0.22 of a 15 Hz signal passes, and 0.10 even at 45 Hz. It also already cuts 5 Hz to 0.64.
2. 31-tap firwin low-pass, cutoff 10 Hz: 0.99 at 5 Hz, 0.50 at the 10 Hz cutoff, 0.009 at 15 Hz, about 0.001 or less above that.

```
import numpy as np
from scipy import signal
fs = 100
taps = signal.firwin(31, 10, fs=fs)          # 31-tap low-pass, cutoff 10 Hz
f, H = signal.freqz(taps, worN=[5, 10, 15], fs=fs)
print(np.round(abs(H), 3))                    # [0.989 0.498 0.009]
y = signal.lfilter(taps, 1.0, x)              # apply: plain convolution
# delay of a linear-phase FIR is (numtaps - 1) / 2 = 15 samples
```
*Assumes x is your 100 Hz signal. `freqz` evaluates a filter's frequency response.*

From a specification to a number of taps. Say the job is: pass 0 to 10 Hz, attenuate everything from 15 Hz up by at least 60 dB, at $f_s = 100$ Hz. `scipy.signal.kaiserord(ripple, width)` turns that into a Kaiser-window design with Kaiser's empirical formulas (the [docs](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.kaiserord.html) cite Oppenheim and Schafer). `ripple` is the allowed deviation in dB (60) and `width` the transition band as a fraction of the Nyquist frequency, $5/50 = 0.1$. It returns 74 taps and $\beta = 5.653$; put the cutoff mid-transition, at 12.5 Hz. Measured with `freqz`, the stopband peaks at -59.8 dB, a hair short because the formulas are approximations, while 75 taps reach -60.4 dB. Always verify. `signal.remez` (the Parks-McClellan algorithm, minimax optimal per its docs) met the same spec with 68 taps in our test, because it minimizes the largest error across the bands.

```
import numpy as np
from scipy import signal
fs = 100
numtaps, beta = signal.kaiserord(60, (15 - 10) / (fs / 2))
print(numtaps, round(beta, 3))          # 74 5.653
taps = signal.firwin(numtaps, 12.5, window=('kaiser', beta), fs=fs)
f, H = signal.freqz(taps, worN=np.linspace(0, 50, 5001), fs=fs)
stop = abs(H[f >= 15]).max()
print(round(20 * np.log10(stop), 1))    # -59.8 (dB): check, then add a tap
```
*Design from a spec, then measure the result instead of trusting the formula.*

**Quiz:** A temperature sensor has occasional random noise and you must keep step changes (a door opening) as sharp as possible. Which filter fits best?
A. A short moving average
B. A 101-tap firwin low-pass with a very sharp cutoff
C. An FFT, zeroing all bins above a cutoff, then an inverse FFT
D. No filter: any averaging destroys steps

*Answer:* A. A short moving average. This is the job Smith says the moving average is optimal for: least noise for a given edge sharpness. Sharp frequency-domain filters have long kernels that ring (overshoot and wobble) around steps. Use firwin-style filters when the goal is separating frequency bands, not smoothing in time.

**Quiz:** You compute `ifft(fft(x) * fft(h, len(x)))` to convolve a 1000-sample signal with a 50-tap kernel, and the first 49 output samples look wrong. Why?
A. The FFT is only approximate for lengths that are not powers of two
B. The DFT product gives circular convolution, so the tail of the output wrapped around onto the start
C. The kernel must be reversed before the FFT
D. fft(h, len(x)) truncates the kernel

*Answer:* B. The DFT product gives circular convolution, so the tail of the output wrapped around onto the start. Multiplying DFTs is circular convolution. The full linear result has 1000 + 50 - 1 = 1049 samples; with only 1000 bins the last 49 wrap onto the first 49. Zero-pad both to at least 1049 (scipy.signal.fftconvolve does this for you).

## Lesson 8: Correlation: finding delays, echoes and periodicity

Two microphones hear the same clap, one a few samples later. A radar sends a known pulse and waits for its echo. Both ask: *where* does a known shape occur inside another signal? Smith's answer is **correlation**: slide the shape (the template) along the signal and, at each offset (the **lag**), take the dot product. Where the template lines up with a matching piece, the dot product peaks. Tiny example: the template $t = [1, 2, 3]$ is hidden in $r = [0, 0, 0, 1, 2, 3, 0, 0]$, starting at index 3.

**Animation: Cross-correlation as a sliding dot product**
1. Lag k places the template under r[k], r[k+1], r[k+2] and takes the dot product with [1, 2, 3]. At lag 0 the window is [0, 0, 0], so z = 0.
2. Lag 1: [0, 0, 1] dot [1, 2, 3] = 3. Only the template's last sample touches the hidden copy.
3. Lag 2: [0, 1, 2] dot [1, 2, 3] = 0 + 2 + 6 = 8.
4. Lag 3: perfect alignment, 1 + 4 + 9 = 14, the template's energy (its sum of squares). The peak says the copy starts at index 3.
5. Lags 4 and 5 give 8 and 3. The peak is symmetric although the template is not, as Smith notes: correlation detects the shape, it does not reproduce it.

$$
z[k] = \sum_{n} r[n + k]\, t[n] \quad \text{(correlation: no flip)}, \qquad y[n] = \sum_{j} h[j]\, x[n - j] \quad \text{(convolution: flipped)}
$$
*Correlation slides the template as it is; convolution (lesson 7) runs the kernel backwards. Correlating with t is the same as convolving with t reversed.*

Smith: the correlation machine and the convolution machine are identical except that convolution flips the kernel left for right, so cross-correlating $a$ with $b$ is the convolution of $a$ with $b[-n]$. For a symmetric template like [1, 2, 1] both give the same numbers, which is why they are easy to confuse. With [1, 2, 3] they differ: `np.convolve(r, t)` gives 1, 4, 10, 12, 9 around the copy, peaking one place too late, while correlation gives 3, 8, 14, 8, 3. Smith also warns that the shared math is a coincidence: convolution describes what a filter does to a signal, while correlation is a detector.

Correlation is the optimal way to find a known waveform in white noise: Smith states that no other linear system lifts the peak higher above the noise, which is why using it this way is called **matched filtering**. In SciPy, `signal.correlate(r, t)` returns all $N + M - 1$ lags and `signal.correlation_lags(len(r), len(t))` says which lag each output belongs to, so the delay is `lags[np.argmax(z)]`. The [docs](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.correlate.html) define the output as $z[k] = \sum_l r_l\, \overline{t_{l-k}}$; the conjugate only matters for complex signals.

```
import numpy as np
from scipy import signal
rng = np.random.default_rng(5)
n = np.arange(20)
tmpl = np.sin(2 * np.pi * (0.05 * n + 0.01 * n**2))  # 20-sample chirp
x = 0.5 * rng.standard_normal(400)                  # noise, std 0.5
x[137:157] += tmpl                                  # hide it at 137
z = signal.correlate(x, tmpl)
lags = signal.correlation_lags(len(x), len(tmpl))
print(lags[np.argmax(z)], round(z.max(), 2))  # 137 9.88
away = np.abs(lags - 137) > 5
print(round(z[away].max(), 2))                # 4.09: best false match
```
*The chirp's frequency rises from 0.05 to 0.43 cycles per sample. Its energy is 9.61; the peak, 9.88, is that plus noise.*

**Animation: Correlation of the noisy record with the chirp, near the peak**
1. Correlation values at selected lags. Away from the chirp they wander around 0 with a standard deviation of 1.45: random noise always resembles the template a little.
2. Lag 137 stands at 9.88, more than twice the best false match (4.09 at lag 157). A chirp's correlation peak is narrow, so the location is sharp.
3. Neighbors swing negative (-5.56 at 135): shifted by two samples, the chirp is partly out of phase with itself. Simplified: one noise draw (seed 5); another seed moves the false peaks.

Raw correlation grows with the signal's loudness, so a threshold that works at one gain fails at another. **Normalized cross-correlation** subtracts each window's mean and divides by both norms, giving a score between -1 and 1: the cosine similarity of the linear algebra prerequisite, between the template and each window. Here it peaks at 0.802 at lag 137. Multiply the record by 10 and the raw peak becomes 98.8, while the normalized peak stays 0.802. Template matching in images uses the same idea in 2D.

Delays are rarely whole samples. A common refinement fits a parabola through the peak and its two neighbors, $\alpha, \beta, \gamma$, and takes the parabola's top: the [quadratic interpolation](https://ccrma.stanford.edu/~jos/sasp/Quadratic_Interpolation_Spectral_Peaks.html) JOS describes for spectral peaks, an offset of $p = \tfrac{1}{2}(\alpha - \gamma)/(\alpha - 2\beta + \gamma)$ samples from the middle one. Test: band-limited noise at 1 kHz and a copy delayed by exactly 5.3 samples (made with an FFT phase shift). Correlation peaks at lag 5 with values 276.48, 309.61 and 301.06 at lags 4, 5 and 6, and the parabola gives $5 + 0.295 = 5.295$ samples, about 0.005 from the truth.

For long signals, compute correlation with FFTs, like convolution: $Z = R \cdot \overline{T}$ (multiplying by the conjugate spectrum replaces the flip), zero-padded to at least $N + M - 1$ points to avoid the circular wrap of lesson 7. `signal.correlate` chooses between the FFT and the direct sum automatically (`method='auto'`). **Autocorrelation** is a signal correlated with itself. A periodic signal matches itself shifted by one period, so the first peak after lag 0 reads off the period.

**Predict:** Take the periodicity example lesson 9 will use: a 1.5 Hz sine of amplitude 0.5 in noise of standard deviation 1.0, 20 s at 50 Hz; one period is 33.3 samples. Where do you expect the first autocorrelation peak after lag 0, and how tall, as a fraction of the value at lag 0?

*Answer:* Searching lags 15 to 50, our script finds the peak at lag **32** (0.64 s) with height **0.15**. (A naive first local maximum is at lag 4, height 0.12: noise puts small bumps on the falling slope near lag 0.) The period is right to about a sample, but the peak is low: the noise has 8 times the sine's power and only adds up at lag 0. On this record the FFT peak that lesson 9 finds is the sharper tool. Autocorrelation also works for periodic shapes that are not sinusoids, whose energy is spread over many harmonics (multiples of the base frequency). The time-series-forecasting course uses the autocorrelation function as a forecasting diagnostic, with confidence bounds.

> **warn:** Convolution flips, correlation does not. `np.convolve` finds a delay only for symmetric templates and puts the peak in the wrong place otherwise. Check the sign too: if b is a copy of a delayed by 12 samples, `correlate(b, a)` peaks at lag +12 and `correlate(a, b)` at -12.

> **key:** Correlation is a sliding dot product: the lag of its peak is the delay, its normalized peak is a match score between -1 and 1, and on long signals it is computed with FFTs.

**Quiz:** Sensor y records the same vibration as sensor x, 12 samples later. You compute `z = signal.correlate(x, y)` and `lags = signal.correlation_lags(len(x), len(y))`. What is `lags[np.argmax(z)]`?
A. +12
B. -12
C. 0, since it is the same vibration
D. 12 + len(y) - 1

*Answer:* B. -12. correlate(x, y) peaks at the lag k where x[n + k] lines up with y[n]. Here y[n] = x[n - 12], so x[n + k] matches y[n] for k = -12. correlate(y, x) gives +12. Test the sign convention on a known shift before trusting a delay; our check with a 12-sample shift gives exactly -12 and +12.

**Quiz:** To find a 200-sample template in a 10-million-sample recording, what is the sensible computation?
A. Direct sliding dot products in a Python loop
B. Multiply the two unpadded FFTs and invert
C. FFT-based correlation, zero-padded to at least N + M - 1 or done block by block (lesson 12)
D. Convolve with the template as it is

*Answer:* C. FFT-based correlation, zero-padded to at least N + M - 1 or done block by block (lesson 12). Direct correlation costs about N x M = 2 billion multiply-adds; FFT-based correlation costs O(N log N). Without padding, the FFT product gives circular correlation that wraps the end onto the start, and convolving without flipping computes a different quantity.

## Lesson 9: IIR filters, zero-phase filtering and real sensor data

An FIR filter only looks at inputs. A **recursive** filter also feeds back its own past outputs. Smith's simplest example, the single pole low-pass, has two coefficients: $y[n] = a_0 \cdot x[n] + b_1 \cdot y[n-1]$, with $a_0 = 1 - d$ and $b_1 = d$, where the decay $d$ between 0 and 1 (Smith calls it $x$, a different $x$ from the input signal) is the fraction of the output kept per sample. Because the feedback never fully stops, the impulse response decays forever: these are **infinite impulse response (IIR)** filters. The name single pole comes from filter theory. In the z-transform, where $z^{-1}$ stands for a one-sample delay, this filter is $a_0 / (1 - d z^{-1})$, and its denominator is zero at $z = d$: that point is called a **pole**. Each step of feedback adds one pole, and for the recursive filters here the number of poles is the filter's order (the number of past outputs it feeds back).

**Animation: Single pole low-pass with decay d = 0.8, fed an impulse**
1. Two coefficients: a0 = 0.2 scales the new input, b1 = 0.8 carries the previous output forward.
2. n = 0: the impulse arrives. y = 0.2 x 1 + 0.8 x 0 = 0.2.
3. n = 1: input is 0 now, but feedback keeps the output alive: y = 0.8 x 0.2 = 0.16.
4. Each step multiplies by 0.8: 0.128, 0.1024, 0.08192. The response never reaches exactly zero, which is what infinite impulse response means.

Why bother: recursion gets a long effective response from a handful of coefficients, so IIR filters are cheap. The cost is that their phase response is not linear (different frequencies are delayed by different amounts) and, with badly chosen coefficients, feedback can make them unstable: if the feedback multiplies the output by more than 1 each step (here, $d > 1$), the response grows forever instead of dying out. Lesson 10 gives the general rule: a recursive filter is stable only if all of its poles lie inside the unit circle.

A standard design is the **Butterworth** filter, named after Stephen Butterworth, who described it in 1930. SciPy describes it as having a maximally flat **passband**: the passband is the band of frequencies the filter is meant to keep, and maximally flat means no ripple there, the gain stays as close to 1 as possible and then falls smoothly. `scipy.signal.butter(N, Wn, fs=...)` designs an order N filter (here N is the order, not a sample count; a higher order means more poles and a steeper cutoff) whose gain at the cutoff frequency `Wn` is $1/\sqrt{2}$. That is the -3 dB point: $20\log_{10}(1/\sqrt{2}) \approx -3$, and since power goes as amplitude squared, it is where half the power gets through. Lesson 10 shows where its poles sit and the formula behind its gain.

A 4th-order Butterworth low-pass at 5 Hz for 100 Hz data, evaluated with `sosfreqz` (freqz for a filter stored as **second-order sections (SOS)**: a chain of small filters with at most two feedback terms each, so a 4th-order design is two sections): gain 1.000 at 1 Hz, 0.998 at 2.5 Hz, 0.707 at 5 Hz, 0.056 at 10 Hz and 0.002 at 20 Hz. Compare the 10-point moving average, which still passed 0.22 at 15 Hz.

> **warn:** Ask SciPy for second-order sections: `butter(..., output='sos')`, then `sosfilt` or `sosfiltfilt`. The default `output='ba'` returns polynomial coefficients for one recursion (b for inputs, a for fed-back outputs), and the SciPy docs warn that the conversion is numerically sensitive "even for N >= 4" and that high-order or narrowband designs in that form can filter incorrectly. Also note: without `fs`, `Wn` is a fraction of the Nyquist frequency, so `butter(4, 0.1)` means 5 Hz for 100 Hz data.

Causal filters (those that only use past samples) always delay the signal. Offline you can avoid that: `filtfilt` and `sosfiltfilt` run the filter forward, then backward over the result. The SciPy docs: the combined filter has **zero phase** (no delay at any frequency, because the backward pass undoes the forward pass's delay) and twice the original order. The experiment below uses a 1.5 Hz sine sampled at 100 Hz for 10 s, plus Gaussian (bell-curve, normally distributed) noise with standard deviation 0.5 (seed 42), and measures the RMS error against the clean sine: the square root of the mean of the squared differences, in the signal's own units.

**Predict:** Will the causal Butterworth filter (`sosfilt`) lower the RMS error against the clean sine, compared with doing nothing?

*Answer:* No. It removes most of the noise but delays the sine by about 8 samples (80 ms), and that shift alone makes its error **0.557**, worse than the raw data's 0.495. Running the same filter forward and backward with `sosfiltfilt` removes the delay and gets **0.158**.

**Animation: Denoising a 1.5 Hz sine: RMS error vs the clean signal**
1. Raw samples: RMS error 0.495, essentially the noise level of 0.5.
2. A centered 9-point moving average (mode='same', so no delay): 0.175.
3. 4th-order 5 Hz Butterworth, causal: 0.557. The noise is gone but the output lags by 8 samples, so it misses the clean sine everywhere.
4. Same filter forward and backward (sosfiltfilt): 0.158, the best of the four, with zero phase shift. It needs the whole signal, so it is for offline use.

One more surprise on short records: the **start-up transient**. `sosfilt` assumes the signal was 0 before its first sample, so a reading that sits at 10 looks to the filter like a sudden step from 0 to 10, and the output has to climb, overshoot and settle. `signal.sosfilt_zi(sos)` returns the filter's internal state for the steady state of a step response (per the [docs](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.sosfilt_zi.html)); multiply it by the first sample, pass it as `zi=`, and the output starts where the signal is. `sosfiltfilt` deals with its ends the same way: SciPy's source pads both ends (an odd extension by default) and starts each pass from `sosfilt_zi` times the first sample it sees.

**Animation: First samples of a 5 Hz Butterworth on 10 + sin(2 pi 1.5 t)**
1. Input at 100 Hz: a DC offset (a constant, zero-frequency part; the name comes from direct current) of 10 plus a 1.5 Hz sine of amplitude 1.
2. sosfilt from a zero state: 0 at n = 0 and 7.01 at n = 10, then an overshoot to 11.85 at n = 18 before it settles. The first few dozen samples are the filter's transient, not the signal.
3. With zi = sosfilt_zi(sos) times x[0]: the output starts at 10 and follows the signal, with the usual lag of about 8 samples.

The other everyday use is **detecting periodicity**: a heart rate, a gait cadence, a machine's rotation speed. Toy setup: a 1.5 Hz sine of amplitude 0.5 buried in noise of standard deviation 1.0 (seed 7), 20 s at 50 Hz, so $N = 1000$ and bins are $50/1000 = 0.05$ Hz apart. Subtract the mean, apply a Hann window, take `rfft`, and look for peaks. The median bin magnitude is 14.7.

**Animation: Spectrum magnitude at selected frequencies (Hann window, N = 1000)**
1. In the time domain the sine is hard to see. In the spectrum the 1.5 Hz bin stands at 111.7, about 7.6 times the median bin (14.7).
2. `scipy.signal.find_peaks(mag, height=5 * median)` returns exactly one peak: 1.5 Hz. The noise is spread over all 501 bins; the sine is concentrated in a few.

**Animation: A typical sensor preprocessing pipeline**
1. Lessons 1 and 11: filter away content above the new Nyquist frequency before reducing the rate; scipy.signal.decimate and resample_poly bundle both steps.
2. Lessons 7 and 9: smooth with a moving average or a Butterworth filter; use sosfiltfilt offline for zero phase, a causal filter for real-time use.
3. Lessons 3 to 6: window the block, take the FFT, and read features (dominant frequency, band energy) from the bins.

> **key:** Pick the filter by the job: moving average to smooth in time, windowed-sinc FIR (firwin) for clean band separation with linear phase, Butterworth IIR (as SOS) for a cheap sharp cutoff. Offline, filter forward and backward to cancel the delay.

**Quiz:** A drone's control loop needs a filtered gyro reading every 1 ms. Someone proposes `sosfiltfilt` because it has zero phase delay. What is wrong?
A. Nothing; zero phase is ideal for control
B. sosfiltfilt only works on FIR filters
C. sosfiltfilt runs the filter backward from the end of the signal, so it needs future samples and cannot run in real time
D. sosfiltfilt halves the filter order, so it filters too weakly

*Answer:* C. sosfiltfilt runs the filter backward from the end of the signal, so it needs future samples and cannot run in real time. The backward pass starts from the last sample, which a real-time loop does not have yet. Real-time systems must use a causal filter (sosfilt, or an FIR) and accept or compensate its delay. Forward-backward filtering doubles the effective order; it does not halve it.

**Quiz:** A 20 s recording at 50 Hz shows a spectral peak at 1.5 Hz. The bins are 0.05 Hz apart. A colleague suspects two rhythms 0.01 Hz apart and wants to see both peaks. What is the honest way to get finer frequency resolution?
A. Record a longer segment (100 s gives 0.01 Hz bins)
B. Raise the sampling rate to 250 Hz
C. Zero-pad to 5000 samples, which gives true 0.01 Hz resolution
D. Use a causal Butterworth filter before the FFT

*Answer:* A. Record a longer segment (100 s gives 0.01 Hz bins). Resolution is 1/duration, so 0.01 Hz needs about 100 s of data. A higher fs only extends the frequency range. Zero-padding interpolates between bins (useful to locate a single clean peak more precisely) but does not separate close frequencies, as Smith points out.

## Lesson 10: Transfer functions, poles, zeros and stability

Lesson 9 met the single pole low-pass $y[n] = 0.2\,x[n] + 0.8\,y[n-1]$ and named its pole in passing. This lesson turns that into a tool. Write $z^{-1}$ for a delay of one sample, so $y[n-1]$ becomes $z^{-1}Y$. The equation becomes $Y = 0.2X + 0.8z^{-1}Y$, and solving for the ratio of output to input gives the **transfer function** $H(z) = Y/X = 0.2/(1 - 0.8z^{-1})$. Every filter built from delays, multiplications and additions has one: a ratio of two polynomials in $z^{-1}$, $B(z)$ from the input taps over $A(z)$ from the feedback.

$$
H(z) = \frac{B(z)}{A(z)} = \frac{b_0 + b_1 z^{-1} + \dots + b_M z^{-M}}{1 + a_1 z^{-1} + \dots + a_N z^{-N}} = b_0\, \frac{\prod_{i=1}^{M} (1 - q_i z^{-1})}{\prod_{j=1}^{N} (1 - p_j z^{-1})}
$$
*The roots q_i of the numerator are the zeros, where H is 0; the roots p_j of the denominator are the poles, where H blows up. SciPy's tf2zpk converts b, a coefficients into zeros, poles and gain.*

Where is the frequency response? Feed in a complex sinusoid $x[n] = e^{i\omega n}$ (lesson 2). Delaying it by one sample multiplies it by $e^{-i\omega}$, so $z^{-1}$ acts like the number $e^{-i\omega}$, and the output is $H(e^{i\omega})$ times the input. The frequency response is $H$ evaluated on the unit circle, at angle $\omega = 2\pi f$ with $f$ in cycles per sample (Smith, ch. 33: DC at $z = 1$, the Nyquist frequency at $z = -1$). Since $|1 - p\,e^{-i\omega}| = |e^{i\omega} - p|$, each factor is a distance from the point on the circle to a pole or a zero: **near a zero the gain dips, near a pole it rises**.

Single pole, $d = 0.8$: at $f = 0$ the point $z = 1$ is 0.2 from the pole and $H = 0.2/0.2 = 1$. At $f = 0.1$, $|H| = 0.340$; at $f = 0.25$, 0.156; at $f = 0.5$ ($z = -1$, 1.8 from the pole), $0.2/1.8 = 0.111$. A low-pass, because the pole sits near the DC end of the circle. A **resonator** puts a pole pair near the circle at the frequency to boost. Poles at radius $r = 0.95$ and angles $\pm 2\pi \times 0.1$, that is $A(z) = 1 - 1.5371z^{-1} + 0.9025z^{-2}$ with $B = 1$, give gains of 2.74 at $f = 0$, 17.4 at $f = 0.1$, 0.65 at 0.25 and 0.29 at 0.5.

**Animation: A pole pair at f = 0.1: drag the pole radius r toward 1**
1. r = 0.5: the poles are far from the circle, so their two humps merge into a gentle low-pass shape (2.27 at f = 0, 0.49 at f = 0.5).
2. r = 0.8: a peak of 4.73 appears near f = 0.094, slightly below the pole angle because the mirror pole at -0.1 also pulls.
3. r = 0.95: peak 17.4 at f = 0.0997, with a -3 dB width of 0.016 cycles per sample.
4. r = 0.99: peak 85.5 and width 0.003. As a pole nears the circle the peak grows like 1 over its distance and narrows; on the circle the gain would be infinite.

Stability falls out of the same picture. JOS (*Introduction to Digital Filters*): a filter is stable if its impulse response decays to 0, and a transfer function is stable if and only if **every pole lies strictly inside the unit circle**. The reason is the one-pole case: a pole at $p$ contributes a term $p^n$ to the impulse response, which dies out when $|p| < 1$ and grows exponentially when $|p| > 1$. For the single pole that is the $d > 1$ blow-up of lesson 9. For the pole pair at radius $r$ and angle $\theta$ the impulse response is $r^n \sin((n+1)\theta)/\sin\theta$, a ringing sine inside an $r^n$ envelope. Zeros never cause instability, so an FIR filter (all zeros, no feedback) is always stable.

**Animation: Impulse response of the pole pair: decay, ring or explode**
1. r = 0.9: the ringing at 0.1 cycles per sample dies out within a few dozen samples. (Drawn as a smooth curve through the integer samples.)
2. r = 0.98: it rings far longer. A sharp resonance and a long ring are the same thing seen in frequency and in time.
3. r = 1.0: poles on the circle. The ringing never decays: an oscillator, not a filter.
4. r = 1.03: outside the circle the envelope grows as 1.03 to the n, 4.4 times larger by n = 50, and without limit after that. Unstable.

Zeros do the opposite job. A **notch filter** puts a pair of zeros *on* the circle at the frequency to remove and a pole pair just inside at the same angles, so the gain falls to 0 there and returns to about 1 elsewhere (Smith builds one from zeros at radius 1.00 and poles at 0.90). For 50 Hz mains hum on 1 kHz data, `signal.iirnotch(50, Q=30, fs=1000)`, where Q is the center frequency divided by the -3 dB bandwidth, gives zeros at radius 1 and angles of $\pm 50$ Hz, and poles at radius 0.9948. Gains: 1.000 at 0 Hz, 0.988 at 45 Hz, 0.771 at 49 Hz, 0 at 50 Hz, 0.765 at 51 Hz, 0.985 at 55 Hz and 1.000 at 100 Hz.

Back to lesson 9's Butterworth. `signal.butter(4, 5, fs=100, output='zpk')` returns 4 zeros, all at $z = -1$ (so the gain is exactly 0 at the Nyquist frequency), and 4 poles in two conjugate pairs: radius 0.888 at $\pm 4.64$ Hz and radius 0.746 at $\pm 1.97$ Hz. All are inside the circle, so it is stable. The design starts from an analog prototype (a continuous-time filter, designed first and then converted to a digital one) whose squared gain is $1/(1 + (f/f_c)^{2N})$ ([JOS](https://ccrma.stanford.edu/~jos/filters/Butterworth_Lowpass_Poles_Zeros.html)). Far above $f_c$ the gain falls like $(f_c/f)^N$, 20N dB per decade (each tenfold step in frequency), which is why a higher order is steeper: at 10 Hz, SciPy's digital designs of order 2, 4 and 8 give 0.231, 0.056 and 0.003. The bilinear transform, the conversion step, then [warps](https://ccrma.stanford.edu/~jos/filters/Frequency_Warping.html) frequency, so the digital gain follows the same formula with $\tan(\pi f/f_s)$ in place of $f$: at 10 Hz both SciPy and that formula give 0.0564, while the unwarped one says 0.0624.

Phase matters too. The **group delay** is minus the derivative of the phase response with respect to frequency; [JOS](https://ccrma.stanford.edu/~jos/filters/Group_Delay.html) reads it as the delay, in samples, of the envelope of a narrow band of frequencies. A symmetric (linear-phase) FIR filter delays every frequency by the same $(\text{numtaps} - 1)/2$ samples: `signal.group_delay` gives exactly 15.0 for lesson 7's 31-tap firwin filter at every frequency below. The 4th-order Butterworth does not. Its 8.6 samples at 1.5 Hz is the 8-sample lag seen in lesson 9's denoising test, and the spread across frequencies is why IIR filters smear sharp transients, an effect JOS calls phase dispersion.

**Animation: Group delay in samples at fs = 100 Hz: FIR vs Butterworth**
1. 31-tap firwin low-pass (cutoff 10 Hz): 15 samples at every frequency, (31 - 1)/2. A waveform passes through delayed but undistorted.
2. 4th-order Butterworth, cutoff 5 Hz: 8.3, 8.6, 10.2, 12.2, 12.0, 8.7 and 4.2 samples. Frequencies near the cutoff are held back longest, so a pulse comes out reshaped.

```
import numpy as np
from scipy import signal
z, p, k = signal.butter(4, 5, fs=100, output='zpk')
print(np.round(abs(p), 4))     # [0.888  0.7455 0.7455 0.888 ]
print(np.all(abs(p) < 1))      # True: every pole inside, stable
b, a = signal.iirnotch(50, Q=30, fs=1000)
zz, pp, kk = signal.tf2zpk(b, a)
print(np.round(abs(zz), 4), np.round(abs(pp), 4))  # [1. 1.] [0.9948 0.9948]
_, H = signal.freqz(b, a, worN=[45, 50, 55], fs=1000)
print(np.round(abs(H), 3))     # [0.988 0.    0.985]
b4, a4 = signal.butter(4, 5, fs=100)
_, gd = signal.group_delay((b4, a4), w=[0.5, 1.5, 5], fs=100)
print(np.round(gd, 1))         # [ 8.3  8.6 12. ]
```
*Poles, zeros, gains and group delays from this lesson, checked with SciPy 1.13.*

> **key:** Read a filter from its poles and zeros: the frequency response is H on the unit circle, zeros pull the gain down near their angle, poles push it up, and the filter is stable only if every pole is inside the circle.

> **warn:** A pole just inside the circle is stable on paper but fragile. Smith warns that round-off can make an implemented filter unstable even when its computed frequency response looks perfect, and that tables disagree on the sign of the feedback coefficients (in SciPy, A(z) = 1 + a1 z^-1 + ...). Second-order sections keep each pole pair in its own small recursion, which is why SciPy recommends them (lesson 9).

**Quiz:** A filter's denominator has roots 0.5 and -1.02. What happens when you run it on a long signal?
A. It is stable, because one pole is small
B. It is a notch at the Nyquist frequency
C. It is stable but has nonlinear phase
D. Its output eventually grows without bound, because a pole lies outside the unit circle

*Answer:* D. Its output eventually grows without bound, because a pole lies outside the unit circle. The pole at -1.02 contributes (-1.02) to the n to the impulse response: a term that flips sign every sample and grows 2% per sample. One pole with magnitude 1 or more is enough to break stability; poles near -1 sit at the Nyquist end of the circle.

**Quiz:** You need to remove 60 Hz hum from an ECG sampled at 500 Hz while keeping nearby frequencies. Where do the zeros and poles go?
A. Zeros on the unit circle at angles of plus and minus 2 pi x 60/500, poles just inside at the same angles
B. Poles on the unit circle at 60 Hz and zeros at the origin
C. Zeros at z = 1 and poles at z = -1
D. Zeros just outside the circle at 60 Hz, so the filter stays stable

*Answer:* A. Zeros on the unit circle at angles of plus and minus 2 pi x 60/500, poles just inside at the same angles. Zeros on the circle make the gain exactly 0 at 60 Hz. Poles just inside at the same angle pull the gain back to about 1 a few Hz away, and the closer they are to the circle, the narrower the notch. Poles on the circle would make an oscillator, zeros at z = 1 remove DC, and zeros never affect stability.

## Lesson 11: Changing the sample rate: reconstruction, images and polyphase filters

Your audio is at 44.1 kHz and the model wants 48 kHz. Your accelerometer logs at 1000 Hz and the dashboard wants 100 Hz. Changing the sample rate means asking for values *between* the samples you have, so the first question is whether those values are even defined. Lesson 1 quoted the sampling theorem's promise; this lesson uses its other half, the recipe for rebuilding the continuous signal, and then turns that recipe into filters.

Shannon's 1949 paper states it as Theorem 1: if a function contains no frequencies higher than $W$ cycles per second, it is completely determined by its values at points spaced $1/(2W)$ seconds apart. The reconstruction (JOS, *Digital Audio Resampling*) places a **sinc** pulse (lesson 7), $\operatorname{sinc}(u) = \sin(\pi u)/(\pi u)$, at every sample, scales it by the sample's value, and adds them all up. Each sinc is 1 at its own sample time and 0 at every other sample time, so the sum passes exactly through the samples, and between them it is the band-limited curve that does.

$$
x(t) = \sum_{n} x[n]\, \operatorname{sinc}\!\left(\frac{t - nT}{T}\right), \qquad \operatorname{sinc}(u) = \frac{\sin(\pi u)}{\pi u}, \qquad T = \frac{1}{f_s}
$$
*Ideal band-limited interpolation. Every sample contributes at every time, with a weight that decays only like 1 over the distance.*

**Animation: Rebuilding between samples: one sinc per sample, then add**
1. Samples x = [0, 1, 0.5, -0.5, -1, 0, 0.5, 0] at t = 0 to 7. The sinc for sample 1 is 1 at t = 1 and passes through 0 at every other sample time.
2. The sincs for samples 1 to 4, each scaled by its sample's value. Every one is 0 at the other samples, so none of them disturbs the others' dots.
3. Their sum (sample 6 included; samples 0, 5 and 7 are 0) passes through every dot. At t = 3.5 it is -0.87: terms 0.127, -0.106, -0.318, -0.637 and 0.064 from samples 1, 2, 3, 4 and 6.
4. Simplified: real resamplers cannot add infinitely many sincs. They cut the sinc short and taper it with a window, which makes it a windowed-sinc low-pass FIR filter (lesson 7).

How much does cutting the sum short cost? For a cosine at 0.15 cycles per sample, summing 4001 sincs reproduces the true value at $t = 10.5$ (-0.891) to three decimals, but the 12 nearest samples alone give -0.847. The sinc's tails decay slowly, which is why practical interpolators multiply it by a window, trading a little accuracy near the band edge for a short kernel.

Upsampling by an integer $L$ in practice: insert $L - 1$ zeros between samples, then low-pass filter. The zeros are not harmless. A 10 Hz tone at 100 Hz, zero-stuffed to 200 Hz, shows two equal peaks: 10 Hz and an **image** at 90 Hz. A sampled spectrum repeats every $f_s$ (here 100 Hz), so 10 Hz has copies at $100 \pm 10$ Hz, and the new Nyquist frequency of 100 Hz lets the 90 Hz copy show. A low-pass with its cutoff at the old Nyquist frequency, 50 Hz, deletes the image; it is the sinc interpolation above, done as an FIR filter (with gain $L$ to restore the amplitude the zeros diluted).

**Animation: Upsampling a 10 Hz tone from 100 Hz to 200 Hz**
1. Zero insertion alone: the image at 90 Hz is exactly as tall as the tone (both 1.0, normalized to the larger peak).
2. After a 61-tap firwin low-pass at 50 Hz (fs = 200 Hz): the image falls to 0.0009 of the tone, the filter's own gain at 90 Hz (measured on 10 s of tone, away from the record's ends).
3. signal.resample_poly(x, 2, 1) does both steps at once with its default Kaiser filter: the image falls to 0.0005.

A rational change by $L/M$ chains the steps: upsample by $L$, low-pass once (with the cutoff at the lower of the two Nyquist frequencies), then keep every $M$-th sample. Done literally this is wasteful: most of the filter's inputs are inserted zeros, and most of its outputs are thrown away. A **polyphase** implementation computes only the outputs it keeps, using only the products with real samples. SciPy's [upfirdn docs](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.upfirdn.html) put numbers on it: zero insertion, an $N$-tap filter and downsampling by $Q$ done directly cost $O(N \cdot Q)$ per output sample; the polyphase version costs $O(N/P)$ for upsampling by $P$.

Worked example: 44.1 kHz to 48 kHz. The greatest common divisor of 44100 and 48000 is 300, so the ratio is $48000/44100 = 160/147$: `signal.resample_poly(x, up=160, down=147)`. The docs say it upsamples, applies a zero-phase low-pass FIR filter designed with `firwin` (default window `('kaiser', 5.0)`), then downsamples, and that the filter length depends on max(up, down) // gcd(up, down). In SciPy 1.13's source the default filter has $20 \times \max(up, down) + 1$ taps, 3201 here, yet thanks to the polyphase structure each output touches only about $3201/160 \approx 20$ of them.

Downsampling is the same machine with $L = 1$. Back to lesson 1's quiz: 1000 Hz data holding a 5 Hz signal (amplitude 1) and 130 Hz interference (amplitude 0.5), reduced to 100 Hz. Plain slicing, `x[::10]`, folds 130 Hz to 30 Hz at full strength, 0.5. `signal.decimate(x, 10)` (an order 8 Chebyshev type I filter, run forward and backward by default) leaves essentially nothing at 30 Hz (its forward-backward gain at 130 Hz is about $2 \times 10^{-11}$) and `resample_poly(x, 1, 10)` leaves 0.00006, both measured away from the record's ends, while both keep the 5 Hz signal at 1.00. The gpu-image-operators course applies the same rule to shrinking images: the anti-aliasing filter must widen as the scale factor grows.

**Animation: 1000 Hz to 100 Hz: amplitude left at 5 Hz and at 30 Hz**
1. x[::10]: the signal survives (1.000), and so does the 130 Hz interference, now pretending to be 30 Hz at its full amplitude of 0.5.
2. signal.decimate(x, 10): 0.997 at 5 Hz and under 0.0000001 at 30 Hz, measured away from the record's ends (over the whole 10 s the abrupt ends leak 0.00007 into that bin). The low-pass removed 130 Hz before it could fold.
3. signal.resample_poly(x, 1, 10): 1.001 at 5 Hz and 0.00006 at 30 Hz, the 0.5 input times its Kaiser filter's gain at 130 Hz (away from the ends). Same job with a linear-phase FIR instead of an IIR filter.

`scipy.signal.resample` takes a different route: it zero-pads or truncates the FFT of the whole signal. Its docs list the advantages (an ideal anti-aliasing filter and any ratio) and the main drawback: it assumes the signal is periodic. A record whose end does not match its start, such as a ramp from 0 to 1, looks to it like a sawtooth, and the jump rings. Upsampling a 50-sample ramp by 2: `resample` is off by up to 0.139 near *both* ends; `resample_poly`, which pads with zeros by default, by 0.135 near the end, where the ramp meets the padding; and `resample_poly(..., padtype='line')` by 0.001. Away from the edges all three are within a few hundredths.

> **warn:** Every rate change needs a low-pass. Going down it prevents aliasing; going up it removes images. `x[::q]` and zero insertion without a filter are the two classic bugs, and neither raises an error: they only produce wrong frequencies.

> **key:** Band-limited samples define the signal between them (sinc interpolation). Resample by L/M as upsample, filter, downsample, computed as a polyphase filter. Use resample_poly for streams and non-periodic data, and keep FFT resampling for periodic signals.

**Quiz:** You zero-stuff a 3 kHz tone from 8 kHz to 16 kHz (one zero between samples) and forget the filter. What do you hear besides 3 kHz?
A. Nothing: zeros add no new frequencies
B. An image at 5 kHz
C. An image at 6 kHz, the second harmonic
D. An image at 11 kHz, too high for 16 kHz to hold

*Answer:* B. An image at 5 kHz. The old spectrum repeats every 8 kHz, so 3 kHz has copies at 8 - 3 = 5 kHz and 8 + 3 = 11 kHz. With the new Nyquist frequency at 8 kHz, the 5 kHz copy is in band and audible. A low-pass at 4 kHz, the old Nyquist frequency, removes it.

**Quiz:** You convert a 2-hour 48 kHz recording to 16 kHz for a speech model. Which call is right?
A. `x[::3]`
B. `resample_poly(x, up=3, down=1)`
C. `resample(x, len(x) // 3)`, since FFT resampling is the ideal filter
D. `resample_poly(x, up=1, down=3)`

*Answer:* D. `resample_poly(x, up=1, down=3)`. 48000/16000 = 3, so up=1 and down=3, and resample_poly low-passes before keeping every third sample. Slicing folds everything from 8 to 24 kHz into the speech band, up=3 goes the wrong way, and FFT resampling treats the whole 2-hour signal as one period, in one enormous FFT.

## Lesson 12: Filtering long signals fast: FFT convolution and overlap-add

Lesson 7 showed that convolution in time is multiplication of spectra. That turns into speed. Direct convolution of $N$ samples with an $M$-tap kernel costs about $N \times M$ multiply-adds. FFT convolution costs a few FFTs of length about $N + M$, each $O((N + M)\log(N + M))$ (lesson 6). For a million samples and a 1001-tap kernel, that is about a billion multiply-adds directly, against three FFTs of about a million points.

A stream has no end, though, and one giant FFT is impossible in real time. Smith's **overlap-add** method fixes this using lengths alone. Cut the input into blocks of $L$ samples. Convolve each block with the kernel, by zero-padding both to at least $L + M - 1$ points and multiplying their FFTs. Add each output block, $L + M - 1$ samples long, into the output starting at its block's position: the last $M - 1$ samples of each block overlap the start of the next one and are summed. Smith: the result is exactly the same as direct convolution.

**Animation: Overlap-add with blocks of 3 and the kernel h = [1, 1, 1]**
1. Input of 9 samples, kernel of M = 3 ones, blocks of L = 3. Each block's full convolution is L + M - 1 = 5 samples long, 2 longer than the block.
2. Block 1, [1, 2, 3], convolved with h gives [1, 3, 6, 5, 3], written at indices 0 to 4.
3. Block 2, [1, 0, 2], gives [1, 1, 3, 2, 2] at indices 3 to 7. Its first two samples overlap block 1's tail.
4. Block 3, [1, 1, 3], gives [1, 2, 5, 4, 3] at indices 6 to 10, overlapping block 2's tail at 6 and 7.
5. Add down each column: index 3 is 5 + 1 = 6, index 4 is 3 + 1 = 4, index 7 is 2 + 2 = 4. The sum [1, 3, 6, 6, 4, 3, 3, 4, 5, 4, 3] equals np.convolve(x, h) exactly.

A sibling method, **overlap-save** ([JOS](https://ccrma.stanford.edu/~jos/sasp/Overlap_Save_Method.html)), uses no zero padding. It takes overlapping input frames of length $N$, does length-$N$ FFTs, throws away the $M - 1$ output samples that the circular wrap corrupted, and keeps the other $N - M + 1$; the name comes from saving the last $M - 1$ input samples of each frame for the next. Both methods give exact linear convolution and differ only in bookkeeping. SciPy ships overlap-add as `signal.oaconvolve` and one-big-FFT convolution as `signal.fftconvolve`.

```
import numpy as np
from scipy import signal

def overlap_add(x, h, L=4096):
    M = len(h)
    nfft = 1 << int(np.ceil(np.log2(L + M - 1)))  # power of 2 >= L + M - 1
    H = np.fft.rfft(h, nfft)                       # kernel spectrum, once
    y = np.zeros(len(x) + M - 1)
    for s in range(0, len(x), L):
        blk = x[s:s + L]
        yb = np.fft.irfft(np.fft.rfft(blk, nfft) * H, nfft)
        y[s:s + len(blk) + M - 1] += yb[:len(blk) + M - 1]  # add the tail
    return y

x = np.random.default_rng(0).standard_normal(1_000_000)
h = signal.firwin(1001, 0.1)
print(np.allclose(overlap_add(x, h), np.convolve(x, h)))   # True
```
*With L = 4096 and M = 1001, each block uses FFTs of 8192 points; the kernel's spectrum is computed once.*

**Predict:** On one CPU core, for a million samples: which is faster, direct `np.convolve` or FFT-based convolution, with a 31-tap kernel? With a 1001-tap kernel?

*Answer:* Measured with one thread, best of 3 runs (other jobs possibly running): with **31 taps**, `np.convolve` 5.1 ms, `fftconvolve` 10.7 ms, `oaconvolve` 4.0 ms. With **1001 taps**, `np.convolve` 90.1 ms (about 18 times slower for 32 times the taps), `fftconvolve` 10.7 ms (unchanged), `oaconvolve` 7.9 ms and the loop above 12.2 ms. Smith found the crossover at kernels of about 40 to 80 samples on 1990s hardware. The exact point moves with the machine and the library, but the shape does not: direct cost grows with M, and FFT cost barely moves.

**Animation: Convolving 1,000,000 samples on one core (ms, lower is better)**
1. 31 taps: direct 5.1 ms, one big FFT 10.7 ms, overlap-add 4.0 ms. A short kernel makes direct convolution competitive.
2. 1001 taps: direct jumps to 90.1 ms, while fftconvolve stays at 10.7, oaconvolve takes 7.9 and the NumPy loop above 12.2. One set of runs; the shape, not the exact numbers, is the lesson.

`signal.convolve(x, h, method='auto')` and `signal.choose_conv_method` pick between the two from an estimate of which is faster: here they choose direct for 31 taps and FFT for 1001. The SciPy docs report that the estimate is about 85% accurate for 1D signals of random sizes and offer `measure=True` to time both instead. Smith's advice still holds: FFT convolution is for long kernels and lots of data, and with it the kernel can be made as long as you like at very little extra cost.

The block length $L$ is also a latency knob: overlap-add cannot output a block before it has collected $L$ input samples. Smith's example of a real-time limit is telephone audio, which cannot be delayed by more than a few hundred milliseconds, so real-time systems pick $L$ to fit their delay budget while offline jobs pick it for speed. The convolution theorem works in 2D as well: the gpu-image-operators course uses separable passes for small image kernels and points here for the FFT route for very large ones.

> **warn:** FFT convolution is exact only with enough zero padding: at least $N + M - 1$ points, or $L + M - 1$ per block. Too little padding silently gives circular convolution, with each block's tail wrapped onto its start, the bug from lesson 7's quiz.

> **key:** Direct convolution costs N x M; FFT convolution costs about N log N whatever M is. For streams, overlap-add (or overlap-save) applies the FFT block by block and produces exactly the same output as direct convolution.

**Quiz:** You filter a 10-minute 48 kHz recording with a 4097-tap FIR, by overlap-add with blocks of L = 4096 samples. What is the minimum FFT length per block?
A. 4096
B. 4097
C. 8192, since each block's output is L + M - 1 = 8192 samples long
D. 28.8 million, the whole recording

*Answer:* C. 8192, since each block's output is L + M - 1 = 8192 samples long. Each block's linear convolution is L + M - 1 = 4096 + 4097 - 1 = 8192 samples long, so the FFT must be at least that long or the tail wraps around onto the start. 8192 also happens to be a power of two, convenient for radix-2 FFTs.

**Quiz:** A real-time audio effect may add at most 10 ms of delay at 48 kHz and uses a 1024-tap FIR. Why is plain overlap-add with L = 8192 a bad choice?
A. It gives a different output from direct convolution
B. Each block must wait for 8192 input samples, about 171 ms, before any output
C. An FFT of 8192 + 1023 points is not allowed
D. Overlap-add only works offline

*Answer:* B. Each block must wait for 8192 input samples, about 171 ms, before any output. The math is exact for any L, but the latency is at least one block: 8192/48000 = 0.171 s. A 10 ms budget allows blocks of at most 480 samples, and at that size the FFT's advantage over direct convolution is much smaller, so block size is chosen against the delay budget.

## Sources

- [Smith, DSP Guide, Ch. 3: ADC and DAC (sampling theorem, aliasing)](https://www.dspguide.com/ch3.htm)
- [Smith, DSP Guide, Ch. 8: The Discrete Fourier Transform](https://www.dspguide.com/ch8.htm)
- [Smith, DSP Guide, Ch. 9: Applications of the DFT (resolution, windows, convolution)](https://www.dspguide.com/ch9.htm)
- [Smith, DSP Guide, Ch. 12: The Fast Fourier Transform](https://www.dspguide.com/ch12.htm)
- [Smith, DSP Guide, Ch. 15: Moving Average Filters](https://www.dspguide.com/ch15.htm)
- [Smith, DSP Guide, Ch. 19: Recursive Filters](https://www.dspguide.com/ch19.htm)
- [Cooley and Tukey (1965), An algorithm for the machine calculation of complex Fourier series](https://web.stanford.edu/class/cme324/classics/cooley-tukey.pdf)
- [NumPy: Discrete Fourier Transform (numpy.fft)](https://numpy.org/doc/stable/reference/routines.fft.html)
- [SciPy: scipy.signal.butter](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.butter.html)
- [SciPy: scipy.signal.filtfilt](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.filtfilt.html)
- [SciPy: scipy.signal.firwin](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.firwin.html)
- [MIT OCW 6.341 Discrete-Time Signal Processing (Oppenheim)](https://ocw.mit.edu/courses/6-341-discrete-time-signal-processing-fall-2005/)
- [Smith, DSP Guide, Ch. 30: Complex Numbers (PDF chapter)](https://www.dspguide.com/ch30.htm)
- [Smith, DSP Guide, Ch. 31: The Complex Fourier Transform](https://www.dspguide.com/ch31.htm)
- [Smith, DSP Guide, Ch. 7: Properties of Convolution (correlation)](https://www.dspguide.com/ch7.htm)
- [Smith, DSP Guide, Ch. 18: FFT Convolution (overlap-add)](https://www.dspguide.com/ch18.htm)
- [Smith, DSP Guide, Ch. 33: The z-Transform](https://www.dspguide.com/ch33.htm)
- [Harris (1978), On the use of windows for harmonic analysis with the DFT](https://web.mit.edu/xiphmont/Public/windows.pdf)
- [Shannon (1949), Communication in the presence of noise](https://fab.cba.mit.edu/classes/S62.12/docs/Shannon_noise.pdf)
- [J. O. Smith, Spectral Audio Signal Processing: Welch's method](https://ccrma.stanford.edu/~jos/sasp/Welch_s_Method.html)
- [J. O. Smith, Introduction to Digital Filters: stability and poles](https://ccrma.stanford.edu/~jos/filters/Stability_Revisited.html)
- [J. O. Smith, Digital Audio Resampling: ideal bandlimited interpolation](https://ccrma.stanford.edu/~jos/resample/Theory_Ideal_Bandlimited_Interpolation.html)
- [SciPy: scipy.signal.welch](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.welch.html)
- [SciPy: scipy.signal.resample_poly](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.resample_poly.html)
