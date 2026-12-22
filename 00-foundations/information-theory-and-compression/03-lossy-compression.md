# Lossy Compression: Throwing Away What You Will Not Miss

**Prerequisites:** [Information and entropy](01-entropy-and-information.md), [Lossless compression](02-lossless-compression.md). The experiments use numpy (`pip install numpy`); everything else is standard library.

## 1. In plain words

Lossless methods cannot go below entropy, and photos, audio and video have high entropy at full precision (sensor noise, tiny variations). **Lossy** compression changes the problem: it first throws away detail people barely notice, which lowers the entropy, and *then* uses lossless coding on what is left.

Everyday analogy: telling a friend about a film. You keep the plot and drop the colour of every chair. They get what matters, but they cannot rebuild the film from your summary.

The standard recipe has three steps:

| Step | What happens | Loses information? |
|------|--------------|--------------------|
| **Transform** | rewrite the data so that important and unimportant parts separate (for example into frequencies) | no (apart from tiny rounding) |
| **Quantise** | round values to a coarser grid | **yes** |
| **Entropy code** | pack the result losslessly (Huffman or arithmetic coding, run-length tricks) | no |

## 2. Quantisation: the step that loses

We "store" a signal with 8, 4 and 2 bits per sample and measure the root-mean-square (RMS) error against the original.

```python
import numpy as np

t = np.linspace(0, 1, 200, endpoint=False)
signal = np.sin(2 * np.pi * 3 * t) + 0.3 * np.sin(2 * np.pi * 11 * t)

def quantise(x, bits):
    levels = 2 ** bits
    lo, hi = x.min(), x.max()
    step = (hi - lo) / (levels - 1)
    return np.round((x - lo) / step) * step + lo         # snap each value to the nearest of `levels` steps

for bits in (8, 4, 2):
    q = quantise(signal, bits)
    err = float(np.sqrt(np.mean((signal - q) ** 2)))
    print(bits, round(err, 4), 16 // bits)
# 8 0.0029 2
# 4 0.046 4
# 2 0.2487 8
q4 = quantise(signal, 4)
print(len(np.unique(q4)) <= 16)
# True
```

The columns are bits per sample, error, and shrink factor against 16-bit samples. Each bit removed roughly doubles the step size and so the error; in return the data shrinks. The process is **one way**: once rounded, the original values cannot be recovered.

```python
print(np.array_equal(q4, signal), np.array_equal(quantise(q4, 8), signal))
# False False
```

Asking for more bits afterwards does not bring anything back.

## 3. Lower precision means lower entropy

Quantisation does not only need fewer bits per value on paper. It also makes values repeat, which the lossless stage can use.

```python
import zlib
from collections import Counter
from math import log2

def symbol_entropy(values):
    c = Counter(values)
    return sum(n / len(values) * log2(len(values) / n) for n in c.values())

noisy = np.random.default_rng(0).normal(128, 20, 4000).round().astype(int)
for step in (1, 4, 16, 64):
    q = (noisy // step).tolist()
    worst = int(np.abs(noisy - (np.array(q) * step + step // 2)).max())
    print(step, round(symbol_entropy(q), 2), worst)
# 1 6.34 0
# 4 4.36 2
# 16 2.4 8
# 64 1.01 32
```

Columns: step size, entropy in bits per value, worst error. Quadrupling the step removes about 2 bits of entropy (at the finer steps), while the worst error stays at most half a step.

## 4. Transform first: the discrete cosine transform

Rounding raw samples treats all detail alike. Better: change the description so that most values are nearly zero. JPEG splits an image into 8 by 8 blocks and applies a **discrete cosine transform (DCT)**, which rewrites pixel values as "how much of each smooth or fine wave". Here is the one-dimensional version on 8 pixels.

```python
N = 8
basis = np.array([[np.sqrt((1 if k == 0 else 2) / N) * np.cos(np.pi * (2 * n + 1) * k / (2 * N))
                   for n in range(N)] for k in range(N)])

def dct(x):
    return basis @ x

def idct(c):
    return basis.T @ c

row = np.array([52, 55, 61, 66, 70, 61, 64, 73], dtype=float)
coeffs = dct(row)
print(coeffs.round(1).tolist())
# [177.5, -14.4, -5.7, -6.7, 7.1, -3.1, -0.7, 2.4]
print(np.allclose(idct(coeffs), row))
# True
```

The first coefficient (the average, scaled) is large and the rest are small. The transform alone loses nothing: the inverse gives the row back. Now keep only the few largest coefficients:

```python
def keep_largest(c, k):
    out = np.zeros_like(c)
    idx = np.argsort(-np.abs(c))[:k]
    out[idx] = c[idx]
    return out

for k in (1, 3, 5, 8):
    back = idct(keep_largest(coeffs, k))
    print(k, back.round().astype(int).tolist(), round(float(np.sqrt(np.mean((back - row) ** 2))), 2))
# 1 [63, 63, 63, 63, 63, 63, 63, 63] 6.63
# 3 [58, 54, 56, 64, 67, 64, 66, 72] 3.41
# 5 [53, 54, 61, 68, 67, 62, 65, 73] 1.41
# 8 [52, 55, 61, 66, 70, 61, 64, 73] 0.0
```

One number gives a flat row at the average brightness. A few more recover the shape.

### Quantisation tables

Real codecs do not drop coefficients outright. They divide each by a step size and round, with **bigger steps for fine detail**, which the eye notices less.

```python
steps = np.array([4, 4, 6, 8, 12, 16, 24, 32])
stored = np.round(coeffs / steps).astype(int)
print(stored.tolist())
# [44, -4, -1, -1, 1, 0, 0, 0]
print(idct(stored * steps).round().astype(int).tolist())
# [53, 51, 59, 70, 69, 60, 63, 75]
```

The stored numbers are small and several are zero: ideal food for run-length and Huffman coding. A "quality" slider mostly scales the step table.

## 5. Prediction: store the difference

Video adds one more idea: most of a frame equals the previous frame, so codecs store **motion-compensated differences** (a block moved this way, plus a small correction) instead of every frame in full. A toy version with one line of pixels that shifts right:

```python
frame1 = np.array([0, 0, 10, 80, 200, 80, 10, 0, 0, 0, 0, 0])
frame2 = np.roll(frame1, 3)
frame2[5] += 2

def best_shift(prev, cur):
    return min(range(-5, 6), key=lambda s: (int(np.abs(cur - np.roll(prev, s)).sum()), abs(s)))

s = best_shift(frame1, frame2)
residual = frame2 - np.roll(frame1, s)
print(s, residual.tolist())
# 3 [0, 0, 0, 0, 0, 2, 0, 0, 0, 0, 0, 0]
print(int(np.abs(frame2 - frame1).sum()), int(np.abs(residual).sum()))
# 718 2
```

Sending "shift by 3, then this almost-all-zero correction" is far cheaper than sending the frame. A naive difference without the motion search is large.

Audio codecs such as MP3 use related frequency transforms plus a **psychoacoustic model** that spends fewer bits on sounds a louder neighbouring sound would mask.

## 6. Throwing away whole channels: chroma subsampling

The eye sees brightness in finer detail than colour. So images and video are often split into one brightness channel (luma) and two colour channels, and the colour channels are stored at lower resolution. In the common **4:2:0** scheme each 2 by 2 block of pixels shares one value of each colour channel.

```python
width, height = 1920, 1080
full = 3 * width * height
sub = width * height + 2 * (width // 2) * (height // 2)
print(full, sub, full / sub)
# 6220800 3110400 2.0
```

Half the bytes before any other compression. It is invisible on most photos and visible on sharp coloured text, which is why screenshots are better stored losslessly.

## 7. What changes in real systems

- **Codecs pick the trade-off per region.** Flat sky gets coarse steps, faces and edges finer ones.
- **Generation loss.** Decoding, editing and re-encoding rounds again. Rounding with the same grid twice changes nothing, but any change to the grid, crop or content adds new error:

```python
def requantise(x, step):
    return np.round(x / step) * step

x = np.array(noisy, dtype=float)
once = requantise(x, 10)
print(np.array_equal(requantise(once, 10), once))
# True
again = requantise(requantise(once, 13), 10)
for name, y in (("once", once), ("after re-encoding", again)):
    print(name, round(float(np.sqrt(np.mean((y - x) ** 2))), 2))
# once 2.93
# after re-encoding 5.6
```

- **Quality is judged by people.** RMS error (or the related PSNR) is easy to compute but does not match perception well, so codec work also uses perceptual metrics and human tests.
- **Keep the original.** Masters are stored losslessly; lossy copies are made from them.
- **Not every file may be lossy.** JPEG and WebP (which also has a lossless mode), MP3, AAC and common video codecs trade detail for size. PNG and FLAC are lossless.

## 8. Common mistakes

1. **Using lossy compression for data you must reproduce exactly**, such as source code, financial records or scientific measurements.
2. **Re-saving a JPEG repeatedly**, so errors accumulate.
3. **Keeping only lossy copies** of originals you may need later.
4. **Saving screenshots or line art as JPEG**, which blurs sharp edges.
5. **Believing converting to a higher quality or a lossless format restores detail.** It only preserves what is left, in a bigger file.
6. **Comparing codecs by file size alone**, without fixing the quality.

## 9. Two real-world examples

**Example 1: A photo archive that keeps getting softer.** A volunteer group opens scanned photos, adds a caption and saves over the JPEG, year after year. Edges gradually smear. They switch to keeping a lossless master for every scan, editing from the master and exporting a JPEG only for sharing.

**Example 2: A video call on a weak connection.** As bandwidth drops, the call software raises the quantisation step and lowers resolution, so the picture turns blocky but the conversation continues. Static backgrounds cost almost nothing thanks to differences between frames; a waving hand or a camera pan costs more. Audio is usually protected first, because people forgive a blurry face sooner than broken speech.

## 10. Practice

1. A 16-bit mono recording at 44,100 samples per second lasts 60 seconds. How many bytes raw, and at 4 bits per sample?
2. Quantise the values `[3, 14, 15, 92, 65]` with a step of 10 (round to the nearest multiple). What is the largest error, and what bound does it obey?
3. Which of the three recipe steps loses information, and why are the others kept?
4. Using `dct` above, transform a flat row of eight 50s. Predict the result first.
5. Why does PNG, which is lossless, still "predict" pixels from neighbours?
6. A product photo and a company's invoice scan archive: lossy or lossless for each, and why?

<details>
<summary>Solutions</summary>

1. ```python
   samples = 44_100 * 60
   print(samples * 16 // 8, samples * 4 // 8)
   # 5292000 1323000
   ```
   About 5.3 MB against 1.3 MB, before any lossless stage.
2. ```python
   v = np.array([3, 14, 15, 92, 65])
   q = np.round(v / 10) * 10
   print(q.astype(int).tolist(), int(np.abs(v - q).max()))
   # [0, 10, 20, 90, 60] 5
   ```
   The error is at most half the step (5). Note that numpy rounds exact halves to the even neighbour, so 15 goes to 20 and 65 goes to 60.
3. Only quantisation. The transform puts the data in a form where rounding hurts less, and entropy coding turns the many small values into few bits; both can be undone.
4. A flat row has no waves, so only the first coefficient is non-zero: 50 times the square root of 8.
   ```python
   c = dct(np.full(8, 50.0))
   print(round(float(c[0]), 2), bool(np.allclose(c[1:], 0)))
   # 141.42 True
   ```
5. Prediction is reversible. It only changes the numbers into small differences that DEFLATE compresses better.
6. The product photo can be lossy: a smaller page loads faster and tiny differences are unnoticed (keep the master). Invoices are records: use lossless, since a changed digit would matter. Some aggressive scan compression has been known to substitute similar-looking characters, so check the settings.

</details>

## 11. Check yourself

1. What are the three typical steps of lossy compression, and which one loses information?
2. Why does lossy compression lower entropy?
3. What does the DCT do, and why does it help?
4. Why are fine-detail coefficients quantised more coarsely?
5. What does motion compensation store instead of a whole frame?
6. What is chroma subsampling and why does it work?
7. Why does repeated re-saving degrade an image?

<details>
<summary>Answers</summary>

1. Transform, quantise, entropy code. Only quantisation loses information.
2. Rounding merges many different values into few, so symbols become more predictable.
3. It rewrites a block as amounts of smooth and fine waves. Natural images put most of their energy in a few coefficients, so the rest can be stored cheaply.
4. People notice errors in fine detail less than errors in smooth areas.
5. Where a block moved, plus a small correction.
6. Storing colour at lower resolution than brightness, because the eye resolves brightness detail better.
7. Each save can round again on a slightly different basis, adding error to the previous error.

</details>

[Back to Foundations](../README.md)
