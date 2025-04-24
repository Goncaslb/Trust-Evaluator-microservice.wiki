## Overview
The **Trust Evaluator Microservice** is designed to assess and compute trust metrics within a distributed system. By evaluating interactions and behaviours, it aids in determining the reliability of various entities in a networked environment.

## Architecture and used technology

Microservice is written in [Python](https://www.python.org/) 3.13+ and uses Python implementation
of [GraphQL](https://graphql.org/) query for communication between Trust metric aggregator microservice. Numpy and Scipy libraries are used for trust calculation. Python packaging and dependency management is done with [Poetry](https://python-poetry.org/).

Microservice exposes on port `8001`:
- REST API endpoint (in development)

## Local testing (Linux)

 Make sure the following tools are installed:
- [Python](https://www.python.org/) 3.13+,
- [Poetry](https://python-poetry.org/)

Copy content of `.env.TEMPLATE` file to `.env` file and change values to reflect your environment.
After initializing and activating Python virtual environment we install dependencies and start the application with:
```bash
$ poetry install
$ poetry run python main.py
```

## Configuration
Microservice uses environment variables for its configuration:
```bash
# IP or domain of Trust metric aggregator microservice
TRUST_METRIC_AGGREGATOR_HOST=localhost
# Port of Trust metric aggregator microservice
TRUST_METRIC_AGGREGATOR_PORT=8000
```
