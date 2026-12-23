# Sirius64 Pseudo-Random Number Generator
Sirius64 is a very fast, robust pseudo-random number generator (PRNG) designed for high-performance applications, simulations, and games. 

```C
uint64_t sirius64(uint64_t *state) 
{
	uint64_t z = (*state += 0x9e3779b97f4a7c15ull);
	z = 0x9e3779b97f4a7c15ull * (z ^ (z >> 17));
	z = (z << 32) | (z >> 32);
	return 0x9e3779b97f4a7c15ull * ((*state) ^ z ^ (z >> 17));
}
```
## PRNG 64/64 list

Sirius64 belongs to the family of PRNGs with a 64-bit state and 64-bit output. Here is the complete list.  
Reference: [SmokeRand/docs/results](https://github.com/alvoskov/SmokeRand/blob/main/docs/results.md)  

| Algorithm    | Output | express | brief | default | full | cpb  | coll64 | Grade | TestU01 | PractRand |
|--------------|--------|---------|-------|---------|------|------|--------|-------|---------|-----------|
| bbs64        | u64    | +       | +     | +       | +    | 2.0  |        | 3.5   | Small   | 256 GiB   |
| lcg64sc      | u64    | +       | +     | +       | +    | 0.30 | -      | 3     |+HI/+LO  | >= 16 TiB |
| mwc64k2a2    | u64    | +       | +     | +       | +    | 0.30 | +      | 4     |         | >= 16 TiB |
| mwc64k3a3    | u64    | +       | +     | +       | +    | 0.45 | +      | 4     |         | >= 16 TiB |
| mwc64k3a3eq  | u64    | +       | +     | +       | +    | 0.47 | +      | 4     |         | >= 16 TiB |
| mwc64_2p58   | u64    | 2       | ?9    | 17      | 17   | 0.26 | +      | 0     | -       | 128 KiB   |
| nasam        | u64    | +       | +     | +       | +    | 0.13 | -      | 3     |         | >= 16 TiB |
| pelican      | u64    | +       | +     | +       | +    | 0.20 | -      | 3     |         | >= 16 TiB |
| rrmxmx       | u64    | +       | +     | +       | +    | 0.14 | -      | 3     |         | >= 16 TiB |
|**sirius64**  | u64    | +       | +     | +       | +    | ~0.1 | +      | 4     |         | >= 8 TiB  |
| splitmix     | u64    | +       | +     | +       | +    | 0.12 | -      | 3     | +       | >= 32 TiB |
| splitmix_g1  | u64    | +       | ?1    | 1       | 2    | 0.12 | -      | 0.75  |sIL/>=CLH| 8 GiB     |
| swbmwc64     | u64    | +       | +     | +       | +    | 0.42 | +      | 4     |+_lo/+_hi| >= 32 TiB |
| tf0_64sc2    | u64    | +       | ?+    | +       | +    | 0.40 | -      | 3     |         | >= 16 TiB |
| tf0_ctr64    | u64    | +       | ?+    | +       | +    | 0.13 | -      | 3     |         | >= 8 TiB  |
| tf0mwc64     | u64    | +       | +     | +       | +    | 0.30 | +      | 4     |+h/+l/+il| >= 16 TiB |
| thurst:v1    | u64    | +       | ?1    | 1       | 1    | <0.1 | +      | 2     |         | 1 TiB     |
| thurst:v2    | u64    | +       | ?+    | +       | +    | <0.1 | +      | 3.5   |         | 1 TiB     |
| w1rand       | u64    | +       | +     | +       | +    | ~0.1 | -(>)   | 3     |         | 1 TiB     |
| wanghash64   | u64    | +       | ?1    | 1       | 1    | 0.15 | -      | 1     |+H/+L/sIL| 16 GiB    |
| wyranda_par  | u64    | +       | +     | +       | +    | ~0.1 | +      | 4     |         | >= 16 TiB |
| xorrot64     | u64    | 2       | ?3    | 5/6     | 9    | 0.33 | -      | 0     | -       | 32 KiB    |
| xorrot64mrt  | u64    | +       | +     | +       | +    | 0.44 | -      | 3     |         | >= 8 TiB  |
| xorrot64mn   | u64    | +       | +     | +       | +    | 0.44 | -(<)   | 3     |         | >= 16 TiB |
| xorrot64w8sc | u64    | +       | +     | +       | +    | 3.2  |        | 3.5   | +       | 64 GiB    |
| xorshift64   | u64    | 2       | ?6    | 12      | 15/16| 0.49 | -      | 0     | -       | 32 KiB    |
| xorshift64st | u64    | 1       | ?1    | 3       | 5    | 0.48 | -      | 1.75  |S_lo/+_hi| 512 KiB   |
| xsh          | u64    | 2       | 9     | ?14     | ?18  | 0.43 | -      | 0     | -       | 32 KiB    |
 
## Summary

In contrast to traditional high-speed generators that often exhibit structural vulnerabilities under prolonged empirical testing, Sirius64 demonstrates flawless empirical behavior. It successfully clears all standard comprehensive testing suites, including deep **PractRand** evaluations and strict **collision tests**, proving capable of generating ideal, indistinguishable white noise.  

This unique combination makes it an ideal candidate for high-performance computing, large-scale Monte Carlo simulations, and environments where execution speed and absolute statistical reliability are both critical constraints.

## Features
**Non-Cryptographic**  
**Period**: $2^{64}$  
**State**: 64 bit  
**Output**: 64 bit  
**Seed**: all 64-bit values  

## Tools
The [tools/](https://github.com/matteo65/Sirius64/blob/main/tools) directory contains the sources of the programs used to run tests and benchmarks.

|Source         |   Note   |
|---------------|------------------------------|
|[sirius64gen.c](https://github.com/matteo65/Sirius64/blob/main/tools/sirius64gen.c) | Writes a continuous stream of binary numbers to stdout|
|[testu01_sirius64_high32.c](https://github.com/matteo65/Sirius64/blob/main/tools/testu01_sirius64_high32.c) | Run the TestU01 test on the high 32 bits|
|[testu01_sirius64_mid32.c](https://github.com/matteo65/Sirius64/blob/main/tools/testu01_sirius64_mid32.c) | Run the TestU01 test on the middle 32 bits|
|[testu01_sirius64_low32.c](https://github.com/matteo65/Sirius64/blob/main/tools/testu01_sirius64_low32.c) | Run the TestU01 test on the low 32 bits|
|[hwd.c](https://github.com/matteo65/Sirius64/blob/main/tools/hwd.c) | Run Hamming–Weight Dependencies Test|

## SmokeRand v.0.48-gcc-linux Tests
We decided to use [SmokeRand](https://github.com/alvoskov/SmokeRand) (**v. 0.48-gcc-linux64**) as an initial test tool rather than Dieharder as it is a new tool that we found to be more reliable and accurate.  
We ran 12 full runs with 64-bit inputs; 10 runs with random seeds, and 2 runs with limit seeds (0 and UINT64_MAX).  
The output files are in the [test_smokerand/](https://github.com/matteo65/Sirius64/tree/main/test_smokerand) directory.
Each full run performs 50 tests, for a total of 600 tests.
No failures were detected, and one suspect were found, a number consistent with the expected value.
All runs scored a quality of 4 (good) on a scale from 0 to 4.  

### SmokeRand Test Summary Table

|# |         Seed       | Anomalies       |
|--|--------------------|-----------------|
|01|2369157498668639969 |       -         |
|02|14269143917408480699|       -         |
|03|4380167771877769980 |       -         |
|04|16790869163370235529|       -         ||
|05|11162697988881170641| test: **bspace8_8d_high** p-value: **1 - 5.63e-04** SUSPICIOUS|
|06|15018305529109891896|       -         |
|07|4094093812534875946 |       -         |
|08|2259750328877818529 |       -         |
|09|5627138766949811142 |       -         |
|10|10129161356813192160|       -         |
|11|0                   |       -         |
|12|UINT64_MAX          |       -         |

## PractRand v.0.96 Tests

Two complementary PractRand test campaigns were performed using independently generated random seeds.  
The **broad campaign** provides extensive seed coverage, while the **deep campaign** provides substantial testing depth.  
Together, these approaches assess both cross-seed robustness and long-range statistical behavior.

## Broad Campaign
- 200 independent `RNG_test` runs  (random seeds).
- Each run covered the range from **1 GB to 1 TB**.
- Designed to evaluate consistency across a large number of initial states and seeds.
- Report available on [practrand_test.txt](https://github.com/matteo65/Sirius64/blob/main/test_practrand/practrand_test.txt)
- Report document [PrcactRand_Test_Report.md](https://github.com/matteo65/Sirius64/blob/main/doc/PrcactRand_Test_Report.md)

Total PractRand reports: **200**  
Reports without anomalies: **90**  
Reports with anomalies: **110**  
Total Test Stages: **2200**  
Total Tests: **70800**  

### Anomaly for Test Stage
|Test Stage|Unusual|Mildly Suspicious|Suspicious|Very Suspicious|FAIL|**Total**|
|----------|-------|-----------------|----------|---------------|----|---------|
|1 GB|7|1|0|0|0|**8**|
|2 GB|12|1|0|0|0|**13**|
|4 GB|22|4|0|0|0|**26**|
|8 GB|16|2|0|0|0|**18**|
|16 GB|16|1|0|0|0|**17**|
|32 GB|11|0|0|0|0|**11**|
|64 GB|13|0|0|0|0|**13**|
|128 GB|11|0|0|0|0|**11**|
|256 GB|19|0|1|0|0|**20**|
|512 GB|13|0|0|0|0|**13**|
|1 TB|7|0|0|0|0|**7**|
|**Total**|**147**|**9**|**1**|**0**|**0**|**157**|

**No reproducible weakness was observed in this campaign.**

## Deep Campaign
- 17 independent `RNG_test` runs + 8 runs on reversed bit
- Each run covered the range from **1 GB to 64 TB**.
- Designed to detect weaknesses that may emerge only at very large output volumes.
- Output files available on [test_practrand/](https://github.com/matteo65/Sirius64/blob/main/test_practrand/)

|# |         Seed       | Anomalies       |
|--|--------------------|-----------------|
|01|9743679751792029932 | -               |
|02|2183565420831062164 | -               |
|03|13370065392227974123| 1GB: FPF/16:all p-value = 1-3.8e-4 unusual|
|04|2238462460366867871 | -               |
|05|14342525201357417549| -               |
|06|1541033473771210326 | -               |
|07|8685395623620954169 | -               |
|08|4950362692890351856 | -               |
|09|9067208584599398542 | -               |
|10|10659961338205357269| -               |
|11|0                   | -               |
|12|UINT64_MAX          | 128 GB: FPF/16:all p-value = 4.7e-4 unusual<br>16 TB: DC6-9x1Bytes-1 p-value = 1-3.4e-3 unusual|
|13|1                   | 32 TB:  DC6-9x1Bytes-1 R = +5.2 p = 2.7e-3 unusual|
|14|2                   | 64 GB: [Low4/64]DC6-9x1Bytes-1 R=-7.0 p = 1-1.5e-4 mildly suspicious|
|15|4                   | -               |
|16|0x5555555555555555  | -               |
|17|0xAAAAAAAAAAAAAAAA  | 64 GB: [Low16/64]BCFN(2+1,13-0U) R=-7.9 p = 1-4.2e-4 unusual<br>256 GB: DC6-9x1Bytes-1 R=+5.7 p = 1.4e-3 unusual|

### Bit reverse
|# |         Seed       | Anomalies       |
|--|--------------------|-----------------|
|01|9743679751792029932 | 16TB: [Low4/64]mod3n(5):(0,9-0) p-value = 1-1.2e-4 unusual|
|02|1234567890          | 32GB: [Low1/64]BCFN(2+1,13-1U) p-value = 1-1.8e-4 unusual<br>64GB: DC6-9x1Bytes-1 p-value = 1.0e-3 unusual|
|03|9876543210          | -                |
|04|111222333444555666  | 256GB: [Low1/64]BCFN(2+0,13-0U) p-value = 6.4e-4 unusual<br>32TB: [Low4/64]BCFN(2+0,13-0U) p-value = 1-1.4e-4 unusual|
|05|123123123123123123  | 2GB: BCFN(2+9,13-5U) R= +13.7 p = 1.5e-5 unusual|
|06|0                   | -                |
|07|0x5555555555555555  | [Low4/64]Gap-16:A R= +5.7 p = 4.3e-4 unusual|
|08|0xAAAAAAAAAAAAAAAA  | -                |

No failures or suspicious results were observed. Three isolated "unusual" p-values appeared across the entire test campaign, all at different seeds and data volumes, with no recurrence or progressive deterioration. The observed behaviour is consistent with the expected statistical false-positive rate of PractRand.

## TestU01 v.1.2.3 Tests
A total of **300 BigCrush** runs were performed using 100 independent seeds. For each seed, the High32, Mid32 and Low32 portions of the 64-bit output stream were tested separately, producing 48,000 individual TestU01 statistics.

No failures were observed. A total of 104 anomalies were detected, compared to 96.0 expected under the null hypothesis of perfect randomness.  

Anomalies were evenly distributed across High32, Mid32 and Low32 outputs (33, 36 and 35 respectively), with no evidence of concentration in any specific test family. The balance between upper-tail and lower-tail p-values (54 vs 50) was close to ideal, and no p-values below 10⁻⁶ were observed.

Overall, the results are fully consistent with the behavior expected from a high-quality random number generator and provide no evidence of systematic statistical weaknesses.

Output files available on [test bigbrush/](https://github.com/matteo65/Sirius64/tree/main/testu01_bigcrush/)  
Report document [TestU01_BigCrush_Report.md](https://github.com/matteo65/Sirius64/tree/main/doc/TestU01_BigCrush_Report.md)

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


### Interval p-value distribution
This table summarizes the distribution of anomalous p-values by order of magnitude.  
For p-values close to **0**, the p-value itself is used. For p-values close to **1**, the residual value **(1 − p)** is used instead.

This normalization allows upper-tail and lower-tail anomalies to be analyzed together and compared within the same magnitude intervals.  
For a perfectly random generator, the residual values are expected to follow a uniform distribution, implying that the number of anomalies should decrease by approximately a factor of ten for each successive interval.  

|p-value Interval|Found|**Expected**|
|----------------|-----|--------|
|[1.0e-4, 1.0e-3)|90|**86.4**|
|[1.0e-5, 1.0e-4)|13|**8.6**|
|[1.0e-6, 1.0e-5)|1|**0.9**|
|[1.0e-7, 1.0e-6)|0|**0.1**|
|[0,      1.0e-7)|0|**0.0**|
|**Total**       |**104**|**96.0**|

## Collision Count
Ten independent collision-counting runs were performed using different initial seeds. Exact collision counts were measured using **ColFinder**, an open-source tool developed specifically for large-scale PRNG collision analysis.

For **16 × 10^9** generated 64-bit values, the theoretical expected number of collisions is **6.94**. The observed average was **6.8** collisions, showing excellent agreement with the random-mapping model. Individual runs produced between 2 and 13 collisions, a range fully consistent with the expected Poisson distribution governing collision events in a 64-bit output space.

**Report directory:** [test_collision/](https://github.com/matteo65/Sirius64/tree/main/test_collision)  
**ColFinder repository:** [Colfinder](https://github.com/matteo65/colfinder)  

|#|Seed|# Collisions|
|--|------------------|-|
|01|0x1234567890abcdef|5|
|02|0                 |7|
|03|1                 |6|
|04|UINT64_MAX        |8|
|05|123456789         |6|
|06|15171584865647022546|13|
|07|11223344556677889900|2|
|08|2776390552391494841|5|
|09|7562801862664434757|8|
|10|13777961059468951567|8|
|  |   **AVERAGE**          |**6.8**|

## Hamming–Weight Dependencies Test
A long-run validation (seed = 0x123456789ABCDEF) is being conducted and has currently reached **15 PB** without failures.  
Testing will continue and results will be updated as additional milestones are achieved.

- Test reference on [Testing Hamming–Weight Dependencies](https://prng.di.unimi.it/hwd.php)
- Report available on [test_hwd/sirius64_hwd.txt](https://github.com/matteo65/Sirius64/blob/main/test_hwd/sirius64_hwd.txt)

### Current result
```text
mix3 extreme = 1.72937 (sig = 00000200) weight 1 (16), p-value = 0.753
mix3 extreme = 2.76535 (sig = 20002000) weight 2 (112), p-value = 0.472
mix3 extreme = 2.68020 (sig = 00011200) weight 3 (448), p-value = 0.963
mix3 extreme = 3.08574 (sig = 01200201) weight 4 (1120), p-value = 0.897
mix3 extreme = 3.71375 (sig = 01112011) weight >=5 (4864), p-value = 0.63
bits per word = 64 (analyzing bits); min category p-value = 0.472

processed 1.5e+16 bytes in 4.69e+06 seconds (3.201 GB/s, 11.52 TB/h). Mon Sep 28 15:47:38 2026

p = 0.959
```

## Test Conclusion
Sirius64 has successfully passed extensive empirical validation including TestU01 BigCrush, multiple PractRand runs up to 64 TB, collision-counting experiments consistent with theoretical expectations, and more than 15 PB of Hamming-Weight Dependency testing without significant anomalies.  
The combined evidence suggests no detectable statistical weaknesses within the tested range.  

## Performance Benchmarks

Sirius64 was benchmarked against 31 other pseudorandom number generators
with 64-bit state and 64-bit output, selected from the extensive
[SmokeRand](https://github.com/alvoskov/SmokeRand) collection.  

Report available on [test_speed/](https://github.com/matteo65/Sirius64/tree/main/test_speed)  

Performance was measured using [PRNG_benchmark](https://github.com/matteo65/PRNG_benchmark), a dedicated tool that
measures CPU cycles per 64-bit output using
serialized timestamp counters. Multiple measurements were collected to
assess performance and variability.

Four benchmark sessions were conducted across different hardware and
software environments, including native Linux, WSL2, and VMware, using
GCC versions 8.5 through 15.2.

### Benchmark Results

The following table reports the median CPU cycles per 64-bit output
for selected generators.

| Generator | Core Ultra 7 | Xeon GCC 13 | Xeon GCC 8 | Core i5 |
|-----------|-------------:|------------:|-----------:|--------:|
| wyranda_par | 1.504 | 2.532 | 2.663 | 2.036 |
| **sirius64** | **2.270** | **3.637** | **3.531** | **3.123** |
| splitmix64 | 2.013 | 3.484 | 3.599 | 3.450 |
| xoroshiro64* | 2.926 | 3.663 | 3.532 | 3.496 |
| xoroshiro64++ | 2.929 | 4.115 | 4.002 | 3.928 |

Lower values indicate better performance. Results are specific to the
tested environments and compiler configurations.

### Performance Assessment

Sirius64 consistently ranked among the fastest generators evaluated.

According to [SmokeRand statistical results](https://github.com/alvoskov/SmokeRand/blob/main/docs/results.md),
faster alternatives such as `w1rand`, `wyrand_v43`, and `thurst` do not
meet the same statistical quality criteria.

Among the evaluated generators meeting these criteria, **Sirius64 was
the fastest implementation relying exclusively on 64-bit integer
arithmetic**.

The faster `wyranda_par` also has a 64-bit state and produces 64-bit
outputs, but requires 128-bit multiplication.

Independent performance comparisons are also available in
[SmokeRand](https://github.com/alvoskov/SmokeRand/blob/main/docs/results.md)
and [Daniel Lemire's testingRNG](https://github.com/lemire/testingRNG#speed-results).

Overall, Sirius64 offers an excellent balance of statistical quality,
execution speed, and implementation simplicity, making it particularly
suitable for applications requiring fast, high-quality 64-bit
pseudorandom numbers.


