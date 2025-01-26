This page is to collect various results from our ongoing effort to implement the ACES 2.0 output transforms in an efficient manner.

### RESOURCES

[Test config.](https://gist.github.com/doug-walker/343b5b4a8f91880552ba59757c6205c1) This is the most recent version of the ACES 2 draft config with ACES 1.3 viewing transforms added.

### CPU benchmarks using OCIO Perf

The following commands may be used with the above config to benchmark CPU performance using the ocioperf command-line tool. I propose we use the D65 sRGB Output Transform, for consistency. 

`export OCIO=<PATH_TO_CONFIG>`

`ocioperf --verbose --iter 10 --test 0 --view ACES2065-1 "sRGB - Display" "ACES 1.0 - SDR Video"`

`ocioperf --verbose --iter 10 --test 0 --view ACES2065-1 "sRGB - Display" "ACES 2.0 - SDR 100 nits (Rec.709)"`

The ocioperf tool outputs three durations: 
 - the first iteration duration
 - the average duration excluding the first iteration
 - the overall average duration

I propose we use the second (middle) value from the result "Process the complete image (in place)", for consistency.

| Branch | Hardware | ACES2/ACES1 | ACES 2 | ACES 1 | Submitted by | Date |
|--------|----------|-------------|--------|--------|--------------|------|
| 2.4.1 | M1 Pro CPU, ARM build | 7.8 | 4027 ms | 515 ms | Doug | 2025-01-18 |
| 2.4.1 | M1 Pro CPU, x86 build (Rosetta) | 8.3 | 5935 ms | 714 ms | Doug | 2025-01-18 |
| 2025-01-22 4eaa012 | M1 Ultra (ARM?) | | 3448 ms | 504 ms | Nick | 2025-01-23 |


BRANCH: OCIO 2.4.1
1. MacbookPro, M1 Pro CPU, ARM build -- [ACES2 = 4027 ms, ACES1 = 515 ms, ratio = 7.8]
2. MacbookPro, M1 Pro CPU, x86 build (Rosetta) -- [ACES2 = 5935 ms, ACES1 = 714 ms, ratio = 8.3]

