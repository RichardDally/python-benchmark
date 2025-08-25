# Python benchmark

Let's make some benchmarks.

## Bootstrap

1) [Install uv](https://docs.astral.sh/uv/getting-started/installation/)

2) Install desired Python interpreters using `uv`
    ````commandline
    uv python install 3.11 3.14
    ````

3) Python versions should be visible
    ````commandline
    uv python list
    ````

4) Run benchmarks (provided by [pyperformance](https://github.com/python/pyperformance) project)
    ````commandline
    uvx --python 3.11 pyperformance run --rigorous --affinity 1 --benchmarks python_startup --output python_startup_311.json
    uvx --python 3.13 pyperformance run --rigorous --affinity 1 --benchmarks python_startup --output python_startup_313.json
    uvx --python 3.14 pyperformance run --rigorous --affinity 1 --benchmarks python_startup --output python_startup_314.json
    ````
    ````
    Performance version: 1.11.0
    Report on Windows-11-10.0.26100-SP0
    Number of logical CPUs: 24
    Start date: 2025-08-25 17:58:01.865814
    End date: 2025-08-25 17:59:40.604894
    ````

5) Compare with pyperf with an ASCII art table
    ````commandline
    uvx pyperf compare_to python_startup_311.json python_startup_313.json python_startup_314.json --table
    ````
6) Enjoy
    ````
    Benchmarks with tag 'startup':                                                                                                                                                                                                                                                                                      
    ==============================
    
    +----------------+--------------------+-----------------------+-----------------------+
    | Benchmark      | python_startup_311 | python_startup_313    | python_startup_314    |
    +================+====================+=======================+=======================+
    | python_startup | 29.6 ms            | 34.7 ms: 1.18x slower | 33.2 ms: 1.13x slower |
    +----------------+--------------------+-----------------------+-----------------------+
    
    All benchmarks:
    ===============
    
    +----------------+--------------------+-----------------------+-----------------------+
    | Benchmark      | python_startup_311 | python_startup_313    | python_startup_314    |
    +================+====================+=======================+=======================+
    | python_startup | 29.6 ms            | 34.7 ms: 1.18x slower | 33.2 ms: 1.13x slower |
    +----------------+--------------------+-----------------------+-----------------------+
    ````

## Next steps

Use Docker to host benchmarks.
