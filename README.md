# MIT-Portfolio
You are an expert CERN experimental physicist and machine learning researcher.  

Your task is to generate a comparison of TRACKNET versus standard particle identification techniques in high-luminosity collider detectors, and produce a visual graph demonstrating the results.

TRACKNET:
- Graph neural network based
- Operates on detector hit graphs
- Robust to detector noise, missing hits, and pile-up

Baseline methods:
- Classical particle ID using hand-crafted track features
- Classical classifiers (k-NN, random forest)

========================
1. SIMULATED DATA
========================
Generate synthetic detector track data as follows:
- Number of particles: 300 (100 muons, 100 electrons, 100 hadrons)
- Detector layers: 5 cylindrical layers
- Hits per particle: 10–20
- Hit features: (x, y, z) positions, energy deposition
- Add three levels of noise: low, medium, high
  • Random hit removal (10%, 20%, 30%)
  • Gaussian position jitter (σ = 0.01, 0.02, 0.03 units)
  • Track overlap for pile-up (2–3 tracks overlapping per event)

Output: NumPy arrays for hits, particle labels, and noise level.

========================
2. METRICS
========================
Compute and compare the following metrics for both TRACKNET and baseline methods:
- Classification accuracy vs noise level
- F1 score per particle class
- Confusion matrices
- Robustness metric: fraction of correctly classified particles under high noise conditions

========================
3. PLOT / GRAPH
========================
Using matplotlib (or similar), generate a single figure containing:
- Line plots of accuracy vs noise level for TRACKNET and baseline
- Different colors for each particle class (muon, electron, hadron)
- Include legend, axis labels, and title
- Optional inset: confusion matrix heatmap under high noise for both methods

========================
4. EXPLANATION
========================
Write a brief paragraph summarizing why TRACKNET outperforms classical methods:
- Emphasize graph structure and message passing
- Explain robustness to missing hits and pile-up
- Highlight physics-informed constraints
- Keep tone technical and research-focused

Constraints:
- Provide all Python code to simulate the data, train simple models, compute metrics, and generate plots
- Use reproducible random seeds
- Output should be executable in a standard Python environment
