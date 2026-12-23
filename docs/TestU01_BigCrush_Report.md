## TestU01 BigCrush Report
PRNG: **Sirius64**

**Report directory:** [testu01_bigcrush/](https://github.com/matteo65/Sirius64/tree/main/testu01_bigcrush)

Number of session tests: **100** (random seeds)  
Number of big_crush runs: **300**  
Number of TestU01 statistics: **48000**  
Number of failures: **0**  
Number of anomalies: **104**  
Number of anomalies expected: **96.0**  

|Runs|high32|mid32|low32|**Total**|
|----|------|-----|-----|---------|
|With anomalies|30|29|28|**87**|
|Without anomalies|70|71|72|**213**|
|**Total**|**100**|**100**|**100**|**300**|

### Details of anomalies for each session test
| Test | high32 | mid32 | low32 |
|------|--------|--------|--------|
|00|25 ClosePairs NJumps, t = 16 (6.1e-6)|-|-|
|01|-|64 WeightDistrib, r = 26 (0.9995)|-|
|02|-|-|82 LempelZiv, r = 0 (0.9994)|
|03|84 Fourier3, r = 0 (0.9997)|-|66 MatrixRank, L=30, r=0 (0.9996)|
|04|-|62 WeightDistrib, r = 0 (4.6e-4)|-|
|05|-|-|-|
|06|-|25 ClosePairs mNP1, t = 16 (0.9998);<br>54 SampleMean, r = 10 (8.4e-4)|-|
|07|22 ClosePairs mNP2, t = 3 (6.2e-4)|-|-|
|08|11 CollisionOver, t = 21 (1.4e-5)|-|-|
|09|97 HammingIndep, L=300, r=0 (0.9997)|-|14 BirthdaySpacings, t = 3 (0.9994)|
|10|24 ClosePairs mNP, t = 9 (7.5e-4);<br>81 LinearComp, r = 29 (5.9e-4)|-|-|
|11|-|-|-|
|12|-|-|-|
|13|8 CollisionOver, t = 7 (0.9993)|-|-|
|14|36 Gap, r = 0 (6.5e-4);<br>43 Permutation, t = 10 (4.6e-4)|-|-|
|15|-|-|7 CollisionOver, t = 7 (0.9996);<br>68 MatrixRank, L=1000, r=0 (0.9991);<br>77 RandomWalk1 H (L=1000, r=20) (0.9999)|
|16|97 HammingIndep, L=300, r=0 (3.0e-4)|-|-|
|17|-|24 ClosePairs mNP2S, t = 9 (0.9995)|11 CollisionOver, t = 21 (0.9997)|
|18|-|-|-|
|19|-|-|-|
|20|-|-|-|
|21|-|12 CollisionOver, t = 21 (6.5e-4)|-|
|22|-|-|97 HammingIndep, L=300, r=0 (1.3e-4)|
|23|-|-|54 SampleMean, r = 10 (7.7e-4)|
|24|-|11 CollisionOver, t = 21 (0.9994);<br>31 CouponCollector, r = 10 (9.6e-5)|90 HammingWeight2, r = 0 (0.9998)|
|25|-|-|-|
|26|-|-|-|
|27|-|-|62 WeightDistrib, r = 0 (1 - 2.4e-5)|
|28|102 Run of bits, r = 27 (6.1e-4)|-|-|
|29|105 AutoCor, d=1, r=27 (0.9998)|-|-|
|30|-|-|-|
|31|-|-|-|
|32|-|-|24 ClosePairs mNP1, t = 9 (0.9996)|
|33|-|-|40 Permutation, t = 3 (9.7e-4)|
|34|-|41 Permutation, t = 5 (2.6e-4)|-|
|35|-|-|76 RandomWalk1 R (L=1000, r=0) (0.9995)|
|36|-|-|-|
|37|-|-|-|
|38|4 CollisionOver, t = 2 (0.9997)|-|50 SampleProd, t = 8 (0.9990);<br>83 LempelZiv, r = 15 (0.9999)|
|39|-|-|-|
|40|-|-|-|
|41|61 WeightDistrib, r = 28 (1.0e-4)|56 SampleCorr, k = 2 (0.9991)|47 MaxOft AD, t = 16 (1.4e-4)|
|42|27 SimpPoker, r = 27 (7.6e-4)|-|-|
|43|-|47 MaxOft AD, t = 16 (0.9992)|-|
|44|24 ClosePairs mNP2, t = 9 (0.9990)|35 Gap, r = 25 (0.9991);<br>56 SampleCorr, k = 2 (2.9e-5)|-|
|45|-|25 ClosePairs mNP1, t = 16 (0.9993)|-|
|46|-|22 ClosePairs mNP2, t = 3 (6.3e-4)|-|
|47|-|-|-|
|48|-|-|26 SimpPoker, r = 0 (0.9997)|
|49|78 RandomWalk1 J (L=10000, r=0) (0.9998)|24 ClosePairs mNP1, t = 9 (0.9991)|48 MaxOft AD, t = 24 (0.9993)|
|50|-|14 BirthdaySpacings, t = 3 (1.8e-4);<br>106 AutoCor, d=3, r=27 (8.7e-5)|47 MaxOft, t = 16 (7.9e-4);<br>76 RandomWalk1 H (L=1000, r=0) (0.9996);<br>88 PeriodsInStrings, r = 0 (0.9992)|
|51|-|-|-|
|52|-|-|-|
|53|11 CollisionOver, t = 21 (4.1e-4)|-|-|
|54|90 HammingWeight2, r = 0 (1.3e-4)|97 HammingIndep, L=300, r=0 (5.8e-4)|-|
|55|-|-|-|
|56|-|-|-|
|57|76 RandomWalk1 C (L=1000, r=0) (0.9992)|99 HammingIndep, L=1200, r=0 (0.9995)|-|
|58|-|-|-|
|59|-|-|-|
|60|-|55 SampleCorr, k = 1 (0.9999)|-|
|61|77 RandomWalk1 M (L=1000, r=20) (0.9993)|-|-|
|62|77 RandomWalk1 H (L=1000, r=20) (7.5e-4)|-|-|
|63|-|-|55 SampleCorr, k = 1 (1.4e-4)|
|64|81 LinearComp, r = 0 (9.3e-4)|-|-|
|65|-|69 MatrixRank, L=1000, r=26 (9.9e-4)|-|
|66|77 RandomWalk1 J (L=1000, r=20) (0.9993)|-|-|
|67|-|-|37 Gap, r = 20 (0.9991)|
|68|-|-|-|
|69|-|-|6 CollisionOver, t = 3 (2.1e-4)|
|70|-|11 CollisionOver, t = 21 (1.4e-4)|-|
|71|-|11 CollisionOver, t = 21 (0.9992)|-|
|72|-|-|-|
|73|-|-|-|
|74|-|24 ClosePairs mNP1, t = 9 (0.9996);<br>30 CouponCollector, r = 0 (0.9998)|-|
|75|-|56 SampleCorr, k = 2 (0.9998)|-|
|76|49 MaxOft, t = 32 (1.7e-4);<br>66 MatrixRank, L=30, r=0 (3.8e-4)|-|-|
|77|8 CollisionOver, t = 7 (0.9998)|78 RandomWalk1 C (L=10000, r=0) (5.5e-4);<br>103 AutoCor, d=1, r=0 (0.9991)|-|
|78|11 CollisionOver, t = 21 (1.6e-5)|-|-|
|79|36 Gap, r = 0 (0.9994)|78 RandomWalk1 R (L=10000, r=0) (0.9996)|60 WeightDistrib, r = 20 (0.9992)|
|80|-|-|-|
|81|25 ClosePairs mNP2, t = 16 (5.7e-4)|15 BirthdaySpacings, t = 4 (0.9992)|-|
|82|-|-|104 AutoCor, d=3, r=0 (0.9993)|
|83|-|74 RandomWalk1 M (L=50, r=0) (7.0e-4)|6 CollisionOver, t = 3 (3.1e-4);<br>36 Gap, r = 0 (3.2e-4)|
|84|-|-|-|
|85|-|-|-|
|86|-|-|-|
|87|-|-|-|
|88|-|-|77 RandomWalk1 R (L=1000, r=20) (6.7e-4);<br>102 Run of bits, r = 27 (4.7e-4)|
|89|58 AppearanceSpacings, r = 27 (3.7e-5)|-|-|
|90|-|12 CollisionOver, t = 21 (0.9999)|29 SimpPoker, r = 25 (0.9997)|
|91|-|9 CollisionOver, t = 14 (4.5e-4);<br>11 CollisionOver, t = 21 (9.2e-5)|-|
|92|-|-|-|
|93|-|-|74 RandomWalk1 R (L=50, r=0) (5.4e-4)|
|94|77 RandomWalk1 C (L=1000, r=20) (8.3e-5)|-|-|
|95|-|-|-|
|96|-|55 SampleCorr, k = 1 (6.7e-4)|46 MaxOft AD, t = 8 (0.9990)|
|97|-|-|-|
|98|-|-|-|
|99|-|-|55 SampleCorr, k = 1 (0.9996)|

### Ranking by frequency of anomalies
|Anomaly|high32|mid32|low32|
|-------|------|-----|-----|
|11 CollisionOver, t = 21|3|4|1|
|24 ClosePairs mNP, t = 9|2|3|1|
|77 RandomWalk1 H (L=1000, r=20)|4|0|2|
|25 ClosePairs NJumps, t = 16|2|2|0|
|97 HammingIndep, L=300, r=0|2|1|1|
|55 SampleCorr, k = 1|0|2|2|
|36 Gap, r = 0|2|0|1|
|76 RandomWalk1 R (L=1000, r=0)|1|0|2|
|56 SampleCorr, k = 2|0|3|0|
|47 MaxOft AD, t = 16|0|1|2|
|78 RandomWalk1 J (L=10000, r=0)|1|2|0|
|66 MatrixRank, L=30, r=0|1|0|1|
|62 WeightDistrib, r = 0|0|1|1|
|54 SampleMean, r = 10|0|1|1|
|22 ClosePairs mNP2, t = 3|1|1|0|
|14 BirthdaySpacings, t = 3|0|1|1|
|81 LinearComp, r = 29|2|0|0|
|8 CollisionOver, t = 7|2|0|0|
|12 CollisionOver, t = 21|0|2|0|
|90 HammingWeight2, r = 0|1|0|1|
|102 Run of bits, r = 27|1|0|1|
|6 CollisionOver, t = 3|0|0|2|
|74 RandomWalk1 M (L=50, r=0)|0|1|1|
|64 WeightDistrib, r = 26|0|1|0|
|82 LempelZiv, r = 0|0|0|1|
|84 Fourier3, r = 0|1|0|0|
|43 Permutation, t = 10|1|0|0|
|7 CollisionOver, t = 7|0|0|1|
|68 MatrixRank, L=1000, r=0|0|0|1|
|31 CouponCollector, r = 10|0|1|0|
|105 AutoCor, d=1, r=27|1|0|0|
|40 Permutation, t = 3|0|0|1|
|41 Permutation, t = 5|0|1|0|
|4 CollisionOver, t = 2|1|0|0|
|50 SampleProd, t = 8|0|0|1|
|83 LempelZiv, r = 15|0|0|1|
|61 WeightDistrib, r = 28|1|0|0|
|27 SimpPoker, r = 27|1|0|0|
|35 Gap, r = 25|0|1|0|
|26 SimpPoker, r = 0|0|0|1|
|48 MaxOft AD, t = 24|0|0|1|
|106 AutoCor, d=3, r=27|0|1|0|
|88 PeriodsInStrings, r = 0|0|0|1|
|99 HammingIndep, L=1200, r=0|0|1|0|
|69 MatrixRank, L=1000, r=26|0|1|0|
|37 Gap, r = 20|0|0|1|
|30 CouponCollector, r = 0|0|1|0|
|49 MaxOft, t = 32|1|0|0|
|103 AutoCor, d=1, r=0|0|1|0|
|60 WeightDistrib, r = 20|0|0|1|
|15 BirthdaySpacings, t = 4|0|1|0|
|104 AutoCor, d=3, r=0|0|0|1|
|58 AppearanceSpacings, r = 27|1|0|0|
|29 SimpPoker, r = 25|0|0|1|
|9 CollisionOver, t = 14|0|1|0|
|46 MaxOft AD, t = 8|0|0|1|
|**Total**|**33**|**36**|**35**|
|**Expected**|**32.0**|**32.0**|**32.0**|

### Interval p-value distribution
|p-value Interval|Found|**Expected**|
|----------------|-----|--------|
|[1.0e-4, 1.0e-3)|90|**86.4**|
|[1.0e-5, 1.0e-4)|13|**8.6**|
|[1.0e-6, 1.0e-5)|1|**0.9**|
|[1.0e-7, 1.0e-6)|0|**0.1**|
|[0,      1.0e-7)|0|**0.0**|
|**Total**       |**104**|**96.0**|

### Top/Bottom p-value distribuition
This table displays the breakdown of p-values ​​close to 1 (top) and close to 0 (bottom); in an ideal uniform distribution the values ​​should be equal.  
|    |high32 | mid32 | low32 |**Total**|
|----|-------|-------|-------|---------|
|Top |12|19|23|**54**|
|Bottom|21|17|12|**50**|
|**Total**|**33**|**36**|**35**|**104**|

### Statistical of p-values
|    |high32 | mid32 | low32 |
|----|-------|-------|-------|
|Top Average|0.9995|0.9995|0.9995|
|Top Max Value|0.9998|0.9999|1 - 2.4e-5|
|Top Min Value|0.9990|0.9991|0.9990|
|Top Standard Deviation|0.000927|0.001236|0.001379|
|Bottom Average|3.97e-4|4.36e-4|4.55e-4|
|Bottom Max Value|9.3e-4|9.9e-4|9.7e-4|
|Bottom Min Value|6.1e-6|2.9e-5|1.3e-4|
|Bottom Standard Deviation|0.001338|0.001191|0.000966|
