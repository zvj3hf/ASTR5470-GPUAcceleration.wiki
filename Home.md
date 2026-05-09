# Welcome to the ASTR5470-GPUAcceleration wiki!

This project was created to provide a simple, easy-to-use GPU framework that can be used in any code for any purpose. This GPU implementation significantly speeds up any algorithm and works better for more computationally heavy code, such as Airy function calculations. This code uses CUDA, Numba, and CuPy and can run on any machine with a GPU. 

Currently implemented examples:
- Airy function calculations
- Monte Carlo pi estimation
- Simple radiative transfer calculation

Repo Structure:
config/     YAML configuration files
examples/   Implementation Examples
scripts/    Scripts for running and benchmarking
src/        Utility modules
tests/      Validation tests
figures/    Generated figures
outputs/    Outputs and benchmark data

# Quick Start

Run an example:
python -m scripts.run_example --config config/default.yaml

Run a test:
pytest tests/ -v

Run benchmarks:
python scripts/benchmark.py