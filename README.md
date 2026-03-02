# Queue Simulator

A practical tool for understanding how queues work in real systems. This project simulates an M/M/1/K queuing system to explore how traffic intensity, wait times, and system capacity affect overall performance.

## What is this?

If you've ever wondered why some queues get backed up while others move smoothly, this simulator helps you understand the mechanics behind it. Using queuing theory (specifically the M/M/1/K model), we can predict and analyze how a system behaves under different load conditions.

The M/M/1/K model represents:
- **M**: Arrivals follow a Poisson distribution (random, memoryless)
- **M**: Service times follow an exponential distribution
- **1**: Single server
- **K**: Maximum capacity of the queue

This is useful for understanding systems like customer service lines, network routers, server request handling, and many other real-world scenarios.

## What's inside

The project is a Jupyter notebook that walks through:

1. Queue simulation with configurable parameters
2. Performance metrics (average wait time, queue length, utilization)
3. System behavior under different traffic loads
4. Analysis of how capacity limits affect the system

## How to use it

### Requirements
- Python 3.7+
- Jupyter Notebook or JupyterLab
- NumPy
- Matplotlib

### Getting started

1. Clone this repository
2. Install dependencies:
   ```bash
   pip install jupyter numpy matplotlib
   ```
3. Open the notebook:
   ```bash
   jupyter notebook simulacion_mm1k.ipynb
   ```
4. Run the cells to see the simulation in action

## What you can learn

- How arrival rate and service rate affect queue behavior
- The relationship between traffic intensity and system performance
- Why capacity limits matter
- When a system starts to break down

## Author

Created to explore queue theory and system performance analysis.

## License

This project is open source and available under the MIT License.
