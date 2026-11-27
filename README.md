# Traffic Flow as a Conservation Law

L3 partial differential equations, 2018–2019.

When a traffic light turns green, a queue spreads into a rarefaction wave. When moving traffic reaches a queue, a shock can travel upstream. The notebook derives both solutions for a density-dependent speed law and compares four finite-volume schemes against them.

The numerical experiments measure density error, mass balance and overshoot. They also compare an open road with a periodic road and trace individual vehicle trajectories through the computed density field.

[Open the traffic-flow notebook](traffic_flow_pde.ipynb)

## Running the experiments

Open the notebook in Jupyter with a Python kernel, NumPy and Matplotlib. Run the cells in order. All road profiles are generated in the notebook.
