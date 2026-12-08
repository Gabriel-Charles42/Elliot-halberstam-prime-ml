# Elliott-Halberstam-prime-ml
In this project I used Python to measure Prime distribution error waves across the Bombieri–Vinogradov barrier (θ = 0.5) toward the Elliott–Halberstam Conjecture. The idea came to me after seeing the recent lean code breakthrough on the Riemann Hypothesis, utilising number theory with the assistance of Claude, it had me thinking - whats next? 
I was doing some research on the twin prime conjecture out of interest, when I came across the Elliott Halberstam Conjecture. The interesting thing about this is that modern scientists remain halted by the parity barrier in sieve theory, AI likes to say that it will take decades to solve. I disagree. We need to think differently, and a real solution will only arrive by deriving how to find a solution within the next 6 months. Regardless if we find a solution or not within that timeframe, we will be a hell of a lot closer than we would be compared to if we truly believed it would take decades. In essence, this is how all major breakthroughs come about. Anyway, the point of this project was to show how modern machine learning engineers have measured prime error waves on primes from 0 to 100,000, to detect whether wave cancellation holds past proven barriers.

## How this model works: 
- Prime numbers are supposed to distribute evenly across different remainders when you divide them by a number 'q' (just like rolling a fair die).
- The Error: In reality, some remainders get slightly more primes than expected, and others get slightly fewer .
- The Error Wave: Because those surpluses and deficits oscillate back and forth, they act like positive and negative waves that cancel each other out on average.
- Mathematicians have only proven that this wave cancellation stays controlled up to a strict limit (theta = 0.5). This code simulates prime errors past that limit (theta > 0.5) and uses machine learning to test if the pattern stays smooth—which, if true, would unlock huge progress toward proving the Twin Prime Conjecture.

![Results](elliott_halberstam_ml_results.png)
![Abundance](prime_image.jpeg)


