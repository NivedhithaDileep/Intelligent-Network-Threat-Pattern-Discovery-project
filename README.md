# Intelligent-Network-Threat-Pattern-Discovery-project
Intelligent Network Threat Pattern Discovery uses Hierarchical Clustering to analyse network traffic and discover hidden communication patterns. It identifies unusual activities by grouping similar network behaviours, helping detect potentially suspicious connections and supporting improved network security.
# Intelligent Network Threat Pattern Discovery Using Hierarchical Clustering

## Project Overview

Intelligent Network Threat Pattern Discovery is a cybersecurity-based machine learning project designed to analyse network traffic and discover hidden communication patterns. It uses Hierarchical Clustering, an unsupervised machine learning algorithm, to group similar network activities and identify unusual traffic behaviour that may indicate potential security threats.

## Objectives

- Analyse network traffic data.
- Discover hidden patterns in network communication.
- Group similar network activities into clusters.
- Identify unusual or suspicious traffic behaviour.
- Support network security monitoring and threat analysis.

## Algorithm Used

**Agglomerative Hierarchical Clustering**

Hierarchical Clustering is an unsupervised machine learning algorithm that groups similar data points based on their characteristics. The Ward linkage method is used to minimize variations within clusters.

## Dataset Features

- Connection_ID
- Duration
- Source_Bytes
- Destination_Bytes
- Failed_Connections
- Packet_Count
- Connection_Frequency

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy

## Project Workflow

1. Collect network traffic data.
2. Preprocess and clean the dataset.
3. Standardize numerical features.
4. Apply Agglomerative Hierarchical Clustering.
5. Group similar network activities.
6. Generate a dendrogram to visualize cluster formation.
7. Evaluate clustering using the Silhouette Score.
8. Analyse unusual network traffic patterns.

## Visualizations

- Hierarchical Clustering Dendrogram
- Network Traffic Scatter Plot
- Cluster Distribution Graph
- Cluster Comparison Table
- Silhouette Score Evaluation

## Expected Results

The system groups network traffic into different clusters based on communication behaviour. It helps discover patterns such as normal communication, high data transfer, repeated failed connections, and high-frequency network activity. These patterns can be investigated further to identify potential threats.

## How to Run the Project

**1. Install the required libraries:**

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy
```

**2. Prepare the dataset:**

Place `network_threat_traffic_200.csv` in the same folder as your Python program.

**3. Run the Python code:**

Open the project in Jupyter Notebook, Google Colab, or VS Code and execute the program.

**4. View the results:**

Check the generated graphs, cluster results, Silhouette Score, and output CSV file.

## Applications

- Network traffic analysis
- Cybersecurity monitoring
- Suspicious behaviour identification
- Network activity pattern discovery
- Security research and analysis

## Conclusion

This project demonstrates the application of Unsupervised Machine Learning in cybersecurity. By using Hierarchical Clustering, it discovers hidden network traffic patterns and helps identify unusual communication behaviour, supporting better network monitoring and security analysis.

**Note:** Clustering results indicate unusual patterns, not confirmed cyberattacks. Further investigation is required to verify potential threats.

## Author

Developed as a Machine Learning and Cybersecurity project using Python.
