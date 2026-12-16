# The generator got 88.6% faster. Did the deployment?

I asked for an 80% cut in deployment time without losing any functionality. The job had taken 18 minutes and 21 seconds. That gave me **3 minutes and 40 seconds** to get from the start of execution to a verified release.

The two publishing steps alone took 4 minutes and 45 seconds.

That arithmetic turned out to be the most useful part of the exercise. Even an instant build would leave me at least 65 seconds over budget if publishing stayed the same.

## What changed when I used Delusional Gate

I invoked [Delusional Gate](https://github.com/oleg-koval/delusional-gate) with the 80% target already in mind. The first rewrite proposed comparing deployment medians. I chose **Regenerate**. The second version asked me to account for every step and test what would happen with fresh, repeated and changed inputs. I chose **Run**.

The part of the brief I wanted to keep was simple.

> Count work moved into other jobs. Where production measurements are unavailable, label local results separately.

The second preview scored 100/100 for readiness. That score meant I had a testable plan. It said nothing about the odds of hitting 3 minutes and 40 seconds.

## Where the time went

| Part of the deployment | Elapsed |
| --- | ---: |
| Setup, data preparation and compilation | 3m 20s |
| Generate two sites in parallel | 8m 22s |
| Asset checks and release prerequisites | 1m 45s |
| Publish both sites, including the project check | 4m 46s |
| Final checks and cleanup | 8s |
| **Total, excluding queue time** | **18m 21s** |

The sites already built in parallel. A CPU profile of the slower generator showed that it spent about 79% of sampled CPU time rebuilding catalog redirect rules. Each product’s price-history lookup scanned the entire catalog again.

I moved that scan outside the product loops. Each builder now reuses the rules it calculated for its own snapshot. I also buffered page writes and stopped collecting related products once the four best matches were known. Separately, I combined seven schema inspections into one database call, keeping the checks for all seven tables.

## What I could prove locally

I ran both versions on the same Mac with the same catalog snapshot and a fixed clock. Each version built both sites concurrently. I omitted live rating requests and production API exports from both runs.

| Measurement | Before | After |
| --- | ---: | ---: |
| Faster site | 106.63 s | 16.90 s |
| Slower site | 353.09 s | 40.16 s |
| Combined CPU time | 461 s | 59 s |
| Peak memory of the slower process | 1,029 MiB | 223 MiB |

The slower site determined when both builds finished. Its elapsed time fell **88.6%** in this paired run. Adding the two elapsed times would have counted overlapping work twice.

All 16,031 file paths matched. Of those, 16,025 files were byte-identical. I checked the other six. Variants with the same title and price could appear in either order because the existing sort left ties unresolved. Both stock states survived. Smaller fixtures matched byte for byte on fresh builds, repeated builds and after changing the input. Simulating a failure in either generator stopped publication.

## What would count as success?

The next measurement is a comparable production run from job start through the final release check, with total runner time recorded across all jobs. The target stays at **3m 40s**. Publishing needs its own investigation, starting with how many files actually changed and how many were uploaded.

The skill’s biggest contribution was making me decide in advance which clock would count. Otherwise, I could have taken the 88.6% number and called the deployment problem solved.
