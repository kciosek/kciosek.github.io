<!--
function tutorialMarkdownSource() { /*
-->
<!-- Edit this file in any text editor. Separate slides with --- on its own line.
Use # for a section, ## for a slide title, **bold**, numbered lists, links,
> for a takeaway, and ^ for a small technical note. Blank lines separate blocks.
Write LaTeX inside $...$ for inline math or $$...$$ for display equations.
For example, $\hat{\eta}(t)$ is inline and $$ \frac{1}{\sqrt{n}} $$ is displayed
when it occupies its own paragraph. Use a blank line before and after displays.
![caption](figure:name) places a built-in vector illustration.
Keep the two files together. Open tutorial.html in Chrome, edit this file,
save, then refresh the browser. Keep the first and last wrapper comments
intact. Avoid a literal asterisk immediately followed by a forward slash
in slide text because that pair closes the wrapper. -->
# First-order calibration
## First-order calibration

---

## A classifier that predicts rain

Probabilities predicted by a classifier should be anchored in reality. 

Specifically, among days given a **70% rain forecast**, it should rain about seven times in ten over the long run. One rainy day tells us very little. Many days with the same forecast tell us how well the forecast is anchored in reality.

![Seven rainy days out of ten illustrate the long-run frequency of a 70% forecast.](figure:rain)

We’ll use this idea to measure the calibration of a predictor whose output we deliberately vary a little.

---

## The overall average can fool us

Imagine a town with two equally common forecasts. In this example the real long-run rain frequency is 70% in **both** groups.

![Both averages are 70%. Each forecast misses its own rain frequency by 20 percentage points.](figure:groups)

First-order calibration asks whether the forecast matches the outcome frequency **at each score the model issues**.

---

## The calibration function and the calibration error

Write $\eta(s)$ for the fraction of positive outcomes among cases with score s. For rain, a positive outcome means a rainy day.

$$ \eta(s) = \Pr(Y=1 \mid S=s) $$

$$ \mathrm{CE} = \mathbb{E}\!\left[\left|\eta(S)-S\right|\right] $$

Take the absolute gap at each score, then average the gaps according to how often each score occurs. In our town, both gaps are 0.20, so **CE is 0.20**. Perfect calibration means CE is zero.


---

## When a forecast changes a decision

An ad earns £0.1 per click and costs £0.06 to show. At a predicted click probability of 70%, showing it looks profitable. If the actual click rate in that group is 50%, showing it loses **£0.01 per impression**. Someone who knew that group’s click rate would skip the ad.

Let $a$ be the action chosen using the forecast and $a^*$ the best action given the true click rate at that same score. Write $\ell(a,Y)$ for the loss when action $a$ meets outcome $Y$. Mean regret $R$ is the extra loss averaged over cases:

$$ R = \mathbb{E}\!\left[\ell(a,Y)-\ell(a^*,Y)\right] $$

More generally, suppose changing the probability by $c$ on the 0-1 scale changes each action’s expected loss by at most $L c$. In other words, the expected loss is $L$-Lipschitz. Choosing the best action under the forecast then gives

$$ R \le 2L\,\mathrm{CE} $$

The comparison inside the regret is with the best policy that sees **the same score**. 

---

## But don't proper scoring rules guarantee calibration?

Brier loss and binary cross-entropy are examples of proper scoring rules that reward honest probabilities. If a model can represent the true probabilities and minimizes either loss over the deployment population, its predictions are calibrated.

However, training gives us a finite sample and a limited model. Sampling choices matter too in that an imbalanced dataset can cause mis-calibration relative to the original population: suppose clicks occur on 1% of impressions, but we keep every click and discard most non-clicks. 

---

## Why measuring the raw error is hard

Imagine a model that gives a different score almost every day. Say a given day scored 0.701, it is the only day that has scored that and so we see one outcome. To estimate the frequency there, we would like to "borrow" observations from nearby scores.

That only works if nearby scores have related outcome rates. A tiny interval might contain alternating high and low rates. Pooling them can make large errors disappear.

In fact, with unrestricted score distributions and calibration curves, no estimator has a finite-sample error guarantee that shrinks uniformly to zero. While the population error is well-defined, the obstacle is learning it from finite data.

---

## Change the score we actually issue

Call the original score **S**. Draw a fresh score **T** near S using a bell-shaped **sech** (hyperbolic secant) density. Keep the outcome label. We can perform the same draw whenever we issue a future forecast.

![Density of the issued score for an original forecast of 0.70. Try two bandwidths.](figure:kernel)

The new calibration curve is $\eta_h(t) = \Pr(Y=1 \mid T=t)$, where we condition on the perturbed score $t$. 

The bandwidth **h** controls the spread of the perturbation. More spread mixes more scores and can change their ranking. In practice, this changes AUROC minimally.

^ The density on [0, 1] is proportional to $\operatorname{sech}\!\left((t-s)/h\right)$, normalized separately for each s. This samples within the interval, including near the boundaries.

---

## Why a polynomial can follow the curve

For an issued score t, several original forecasts could have produced it. Their rain rates contribute in proportion to how often those forecasts occur and how likely each was to produce t.

![The two original rain rates and their smooth mixture after perturbation.](figure:mixture)

The sech kernel makes this new curve **analytic**, ie. a function that is well approximated by a polynomial. For fixed h, the required degree grows only logarithmically with the sample size.

---

## The algorithm for measuring first order calibration

1. **Collect** independent (score, outcome) pairs from the deployment population. Use fresh cases, separate from training the classifier (or choosing h).
2. **Perturb** each score independently with the fixed sech kernel. Pair the issued score T with the original outcome Y.
3. **Fit** a low-degree polynomial curve to predict Y from T by least squares. Call the fitted curve $\hat{\eta}$.
4. **Average** the absolute difference between each fitted probability and the issued score.

$$ \widehat{\mathrm{CE}} = \frac{1}{n}\sum_{i=1}^{n}\left|\hat{\eta}(T_i)-T_i\right| $$

^ The [formal guarantee](https://arxiv.org/pdf/2605.07808#page=6) uses a constrained polynomial class. The experiments use ridge regression and clipping as a practical alternative.

---

## What the estimate tells you

We have measured how far the **issued probabilities** are from their own outcome frequencies. Adding noise made this quantity easier to estimate.

For fixed perturbation bandwidth h, the paper bounds the **expected absolute estimation error** at the following rate, where n is the number of independent cases:

$$ O_h\!\left(\frac{(\log n)^{3/2}}{\sqrt{n}}\right) $$

Up to logarithmic factors, this is the familiar one-over-square-root-of-n rate. The constant depends on h. A smaller h keeps forecasts closer to the originals but can require more data. 

---

# Second-order calibration
## Second-order calibration

---

## Will the next toss from this box be heads?

**All coins in a given box are the same type.** The classifier predicts the chance of heads on the next toss from that box. It can use the results of earlier tosses from the same box.

**Aleatoric uncertainty.** One box is known to contain fair coins. Even after a thousand tosses, the chance of heads on the next toss is still 50%.

**Epistemic uncertainty.** Now choose a sealed box at random from two equally likely types: one holds only double-headed coins, the other only double-tailed coins. Before seeing a toss, the classifier predicts 50%. Toss one coin and show it the result. Heads reveals a double-headed box. Tails reveals a double-tailed box.

The classifier can now predict the next toss from this box with certainty, even if you draw a different coin.

---

## One picture, two interpretations

Look at the centre of the picture. Can you see a vase? Now look at the two profiles facing each other. Imagine asking independent viewers, “What did you see first?” Count “vase” as 1.

![Rubin’s vase.](figure:rubin)

Suppose half the viewers say “vase” **on each showing of the same image**. The label varies even with the image fixed. Compare a collection of unambiguous images, half vases and half faces. The overall vase rate is still 50%, but everyone agrees on each image.


---

## Ask twice about the same input

A **2-snapshot** is one input with two labels drawn independently under the same conditions. Let $p$ be the chance that a randomly sampled viewer calls this particular image a vase.

$$ \Pr(Y_1\ne Y_2\mid X)=2p(1-p) $$

![Expected label pairs in the two examples. For a fair ambiguous image, either viewer can give either answer. Clear images give matching pairs.](figure:pairs)

Across many such pairs sharing a score, **half the disagreement rate** estimates the average aleatoric variance. One pair gives one observation. 

Caveat: Experts who confer, copy each other or follow different labeling rules need not satisfy this sampling model.

---

## What must the two numbers get right?

The model reports $S=(m,u)$: a probability $m$ and an epistemic variance $u$. Every conditional average below groups by **both numbers together**. The two targets are the average true probability and the average squared true probability:

$$ \eta_1=\mathbb E[p\mid S],\qquad \eta_2=\mathbb E[p^2\mid S] $$

$$ \mathrm{CE}_2=\mathbb E\!\left[|\eta_1-m|\right]\allowbreak+\mathbb E\!\left[|\eta_2-(m^2+u)|\right]. $$

Why the square? The variance of the true probabilities within a score group is $\eta_2-\eta_1^2$. At zero error, this equals the model’s $u$. The remaining variance, $m(1-m)-u$, is aleatoric. Therefore zero calibration error allows us to interpret u as epistemic uncertainty.

---

## Perturb both coordinates

Start with the model’s original probability and variance. Draw a new probability from a sech kernel on $[0,1]$. Independently draw a new variance score from a sech kernel on $[0,1/4]$. Both kernels are centred on their original coordinate and normalized on their own interval.

Use this same rule when issuing scores. With fixed bandwidth $h$, the two conditional moment functions of the **issued pair** are analytic, so we can approximate each with a low-degree polynomial in two variables.

---

## Algorithm for measuring second-order calibration error

1. **Collect** fresh independent inputs, each with a pair of independent labels from that input. Fix the model and bandwidth before this audit.
2. **Perturb** both output coordinates once per input. Keep the same issued pair $(m,u)$ for both labels.
3. **Fit** two polynomial surfaces by least squares on $(m,u)$. Use $Y_1$ as the target for the first and $Y_1Y_2$ for the second. $Y_1Y_2$ is 1 with probability $p^2$ given the input.
4. **Measure** the two gaps. At each issued pair, compare the first fit with $m$ and the second with $m^2+u$. Add their absolute gaps, then average across inputs.

^ The [formal guarantee](https://arxiv.org/pdf/2605.07808#page=5) uses the paper’s constrained, clipped polynomial class and a degree growing logarithmically with sample size for fixed bandwidth. The experiments use ridge regression and clipping.

---

## What a calibrated uncertainty score buys you

**A repeated label reveals ambiguity.** Disagreement across independent pairs estimates how much label variation remains when the input is fixed.

**A calibrated pair explains the rest.** For a group sharing $(m,u)$, total variance is $m(1-m)$ and the epistemic part is $u$ under perfect second-order calibration. Their difference is the aleatoric part.

**Perturbation makes the audit tractable.** At fixed $h$, using $n$ independent 2-snapshots, the expected absolute error in estimating the issued predictor’s $\mathrm{CE}_2$ is bounded at rate

$$ O_h\!\left(\frac{(\log n)^{3/2}}{\sqrt n}\right). $$

The rate describes the accuracy of the measurement. The model’s calibration error itself can still be large.

---

# Further reading
## Read the papers

[The Minimax Rate of Perturbed Second-Order Calibration](https://arxiv.org/pdf/2605.07808)

K. Ciosek, B. Rafiee, S. Ghiassian and N. Felicioni. 

This is the main reference that includes the proof that using a sech kernel leads to an analytic calibration function.

[Measuring Uncertainty Calibration](https://arxiv.org/pdf/2512.13872)

Ciosek, K, Felicioni, N., Ghiassian, S., Litwin, J.E., Tonolini, F., Gustafsson, D, Garcia-Martin, E., Gonzalez, C.B., Bertrand-Lalo, R. 

This is an earlier piece of work, showing slower rates. See sections 3 and 5 for an explanation why assumptions matter and how perturbation supports finite-sample bounds. Section 7 tests the effect on ranking performance.
<!--
*/ }
// -->
