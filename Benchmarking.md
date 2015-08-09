# Benchmarking

The Intern integrates [benchmark.js](https://benchmarkjs.com/) to provide a whole benchmarking solution as part of your test suites.

## Concepts

There are two major concepts when considering a benchmark.  First is how fast the code performs, the second is how accurate is that benchmark of how fast the code performs.

The "speed" of the code is measured and expressed in *operations per second*.  The is the frequency of execution per second (Hz).  The greater the number, the fast the code is executed.

The second is the "precision" of how accurate the benchmark is.  This is the "confidence level" of the frequency.  This is usually expressed as the *relative margin of error* as a percentage.  It means that during all the measurements, the tests could vary from the mean by that percentage.  Traditionally, a relative margin of error of less than ±5% is acceptable and less than ±1% is extremely precise.

## Baseline

### Baseline File

A baseline JSON document expresses the acceptable thresholds for future reporting of a benchmark test.  An example document would look like the following:

```json
{
    "thresholds": {
        "warn": {
            "rme": 1,
            "hz": 1
        },
        "fail": {
            "rme": 5,
            "hz": 5
        }
    },
    "tests": [
        "test1", "test2"
    ],
    "platforms": {
        "node": {
            "*": {
                "hz": [ 99846896, 8375488 ]
            }
        }
    }
}
```

The JSON object contains three root keys. `thresholds` contains information on what is acceptable and not acceptable results. `tests` is an array of test names that represent the benchmark suite. `platforms` contains information on what the performance is by platform, which the results of a run are matched against.

#### Thresholds

`thresholds` contains two keys, `warn` and `fail` which then contain two keys, `rme` and `hz`.  These express, as percentages the *relative margin of error* and *operations per second* that should either *warn* or *fail* a benchmark test.

The operations per second is the main measurement of performance.  If this were to vary significantly, you have changed the performance of the code, and therefore want to "fail" the benchmark.  For example, if your benchmark is 1000 operations/second, then you would warn if the operations was less than 990 or greater than 1010.  The benchmark would fail if the operations/second was less than 950 or greater than 1050.

While the relative margin of error isn't actually the performance of the code, if there is a high level of variance, and therefore an increased margin of error, you shouldn't rely upon the results and should fail the benchmark.  For each test the relative margin of error is reported, and if it is outside of the thresholds, the benchmark for the test will either warn or fail.

## Benchmark CI