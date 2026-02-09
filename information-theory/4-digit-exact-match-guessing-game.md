

# 4-Digit Exact Match Guessing Game

## Question 
Consider a hidden 4-digit code, where each digit is chosen from 0–9. Digits may repeat, and leading zeros are allowed (so codes range from 0000 to 9999).

In each round, you may submit any 4-digit guess. After each guess, you are only told the number of positions in which your guess matches the secret code exactly (same digit, same position). No other feedback is provided (e.g., you are not told whether a digit is correct but in the wrong position).

Does there exist a smallest integer $X$ such that, regardless of what the secret code is, there is a strategy that guarantees identifying the code in at most $X$ guesses? If so, determine $X$.

## Answer

**Total Information in the Secret Code**
The entropy of a random variable is the probability-weighted average of the information content of its possible outcomes. 

一个随机事件（更准确说：随机变量）的信息熵，是对它所有可能结果的“信息量”按概率加权后的平均值。

1. **Define the code space (keyspace)**: Under the rules “4 digits, each digit in 0–9, repetition allowed, leading zeros allowed,” the set of all possible codes is

   $$
   \Omega=\{0000,0001,\dots,9999\},  |\Omega|=10^4=10000
   $$

2. **Model the secret code as a random variable**: Let $C$ be the secret code taking values in $\Omega$. If we assume no prior bias (uniform prior), then for every $c \in \Omega$,

   $$
   P(C=c)=\frac{1}{|\Omega|}=\frac{1}{10000}
   $$

3. **Define “total information” as the entropy of the code**: The total information (initial uncertainty) in the secret code is the Shannon entropy:

   $$
   H(C)=-\sum_{c\in\Omega} P(C=c)\log_2 P(C=c)
   $$

   which is the probability-weighted average of the code’s self-information $I(c)=-\log_2 P(C=c)$

4. **Compute the total information under the uniform prior**: Since all $P(C=c)$ are equal,
   $$
   H(C)=\log_2|\Omega|=\log_2(10000) \approx 13.29\ \text{bits}
   $$

**Per-Guess Feedback Entropy**

1. For a single guess, the feedback can take one of five possible values: $ 0, 1, 2, 3, 4 $ exact matches (correct digit in the correct position).
2. Treat the feedback as a random variable $R$. Let $p_k = P(R = k)$ be the probability that a guess results in $k$ exact matches.
$$
p_k=\binom{4}{k}\left(\frac{1}{10}\right)^k\left(\frac{9}{10}\right)^{4-k},\quad k=0,1,2,3,4
$$

$$
p_0 = \frac{9^4}{10^4}, \space \space
p_1 = \frac{4 \times 9^3}{10^4}, \space \space
p_2 = \frac{6 \times 9^2}{10^4}, \space \space
p_3 = \frac{4 \times 9^1}{10^4}, \space \space
p_4 = \frac{1}{10^4}
$$
1. The entropy of one round of feedback (information per guess, on average) is:
   $$
   H(R)=-\sum_{k=0}^4p_k\log_2p_k = - p_0 \log_2{p_0} - p_1 \log_2{p_1} - p_2 \log_2{p_2} - p_3 \log_2{p_3} - p_4 \log_2{p_4}\approx 1.1599531968\ \text{bits}\approx 1.160\ \text{bits}
   $$

**Final Step**
To identify one code out of $10^4$, you need at least $H(C)$ bits of information. If each guess yields at most $H(R)$ bits on average, then the number of guesses $X$ must satisfy
$$
X \ge \frac{H(C)}{H(R)} \approx \frac{13.2877}{1.160} \approx 11.46
$$
So an information-theoretic lower bound is:
$$
X \ge 12
$$