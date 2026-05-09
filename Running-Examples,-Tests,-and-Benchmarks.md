# Examples
The main execution script is:

```bash
python -m scripts.run_example --config config/default.yaml
```

Control which example to select by going into config/default.yaml and changing the name of the example under "example: " (e.g. example: airy, monte_carlo, radiative_transfer).

#Tests
These tests will ensure the GPU and CPU outputs are the same for the code through pytest.

Run all tests:

```bash
pytest tests/ -v
```

# Benchmarks
These benchmarks show how much faster GPU is than CPU with each example.

Run and plot benchmarks with:
```bash
python scripts/benchmark.py
python scripts/plot_benchmarks.py
```