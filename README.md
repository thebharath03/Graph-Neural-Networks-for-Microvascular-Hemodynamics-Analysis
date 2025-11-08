# Graph-Neural-Networks-for-Microvascular-Hemodynamics-Analysis
Pi-GNN model predicts microvascular pressure and flow in rat brain networks. It solves complex hemodynamics with high accuracy {R}^2=1.000 validated by integrating Poiseuille's physics loss.

Physics-Informed Graph Neural Networks for Microvascular Hemodynamics Analysis 🧠

This project addresses the limitations of current vascular flow models, which are often complex and time-intensive simulations. We propose a novel approach using Physics-Informed Graph Neural Networks (Pi-GNNs) to rapidly and accurately predict pressure and flow conditions in microvascular networks. Hemodynamics (blood flow + pressure + hematocrit) is key to understanding health and disease, and disorders in vascular flow are linked to diseases. Using graph-based Machine Learning (GNNs) aligns naturally with vascular networks.

🎯 Objectives
Reconstruct vascular networks from graph, node, and edge data.
Analyze baseline vs. optimized flow conditions.
Apply GNN to understand and visualize optimum flow.

📊 Dataset Details
The model was trained and validated on a specialized rats' vascular network hemodynamics dataset.
Organization: The data is organized by cortical "barrels" (brain regions) and stimulus scenarios. The dataset has 3 barrel folders, with each folder having 5 scenarios.
Structure: Each scenario includes nodedata.csv, edgedata.csv, and graphdata.csv.
Node data: Contains vascular nodes, including 3D coordinates and pressures.
Edge data: Represents vessels (edges), and stores information like vessel length, vessel_type, baseline and optimized diameters, and Hemodynamic variables like RBC flux.

⚙️ Methodology (Pi-GNN Pipeline)
The solution utilizes a customized Pi-GNN (Physics-Informed GNN) designed to incorporate physics-based constraints alongside the standard MSE loss.
The pipeline steps are:
1. Initial Data Processing: Load CSVs and parse nodes, edges, and graph data.
2. Data Cleaning and Conversion: Clean negatives/Inf values and convert units for lengths.
3. Feature Engineering: Engineer node/edge features and derive physics features.
4. Constructing Graph Structure: Build the PyG Data structure.
5. Defining the Pi-GNN Model: Define the GNN backbone and integrate Poiseuille physics loss.
6. Model Training and Validation: Train the model using the combined loss function (\text{MSE node} + \lambda * \text{physics loss}).Performance
7. Evaluation: Compare predictions to the simulator output and compute \text{MSE}/\text{R}^2.

🏆 Key Results
The Pi-GNN model achieved exceptionally high accuracy, demonstrating its capability as a powerful reduced-order mode.
1. Validation R^2: 1.000
2. Validation MSE: 183.7671
3. Node Pressure Classification (High vs Low Pressure):Accuracy: 0.989
4. F1 Score: 0.988 
5. The prediction vs. simulation plots show near-perfect alignment, indicating strong performance across various scenarios. Fusion performance across Barrel 2 and various scenarios consistently showed a high R^2 (Prediction vs Simulation) near 0.999.
