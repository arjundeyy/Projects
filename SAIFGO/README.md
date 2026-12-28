Repository Structure and Documentation
This repository contains the complete source code, experimental setups and statistical evaluation data for the proposed SAIFGO-hybrid framework. The project is systematically organized into four primary folders and a supplementary root-level text file to facilitate transparency, replication, and further academic validation.
Directory Layout & Structure
1. Ablation Study
Contains the complete source code utilized for the ablation study of the proposed SAIFGO-hybrid frameworks. This directory isolates and demonstrates the individual contributions, performance increments and operational significance of each core component integrated into the final framework.
●	SAIFGO+FCM : 
1.	SAIFGO+FCM-X-Adaptative [in this variant the adaptive search is turned off]
2.	SAIFGO+FCM-X-Chaotic [in this variant the chaotic initialization is turned off]
3.	SAIFGO+FCM-X-Hybrid [in this variant the hybrid refinement is turned off]
4.	SAIFGO+FCM-X-Levy [in this variant the Levy Mutation is turned off]
5.	SAIFGO+FCM-X-OBL [in this variant the OBL is turned off]
6.	SAIFGO+FCM [this is the proposed algorithm’s variant integrated with FCM]

●	SAIFGO+K-Means :
1.	SAIFGO+KMeans-X-Adaptative [in this variant the adaptive search is turned off]
2.	SAIFGO+KMeans-X-Chaotic [in this variant the chaotic initialization is turned off]
3.	SAIFGO+KMeans-X-Hybrid [in this variant the hybrid refinement is turned off]
4.	SAIFGO+KMeans-X-Levy [in this variant the Levy Mutation is turned off]
5.	SAIFGO+KMeans-X-OBL  [in this variant the OBL is turned off]
6.	SAIFGO+KMeans [this is the proposed algorithm’s variant integrated with K-Means]

●	SAIFGO : 
1.	SAIFGO-X-Adaptative [in this variant the adaptive search is turned off]
2.	SAIFGO-X-Chaotic [in this variant the chaotic initialization is turned off]
3.	SAIFGO-X-Hybrid [in this variant the hybrid refinement is turned off]
4.	SAIFGO-X-Levy [in this variant the Levy Mutation is turned off]
5.	
6.	SAIFGO-X-OBL [in this variant the OBL is turned off]
7.	SAIFGO  [this is the proposed algorithm]

2. Real Life Application
This folder validates the practical utility and robustness of the framework using real-world datasets. It is split into two specialized subfolders targeting unique domain problems:
●	Folder 2A (Banking): Source code and data assets dedicated to the real-life application of credit card anomaly detection.
●	Folder 2B (Aviation): Source code and network models tailored for the real-life engineering application on the Indian Aviation Network.
3. Statistical Analysis
Contains dedicated subfolders detailing the comprehensive statistical validation of the proposed framework. These directories compare the performance metrics of the SAIFGO-hybrid model against relevant State-of-the-Art (SOA) metaheuristics and alternative hybrid algorithms:
●	Folder 9A: Boxplot Analysis illustrating the distribution and stability of the ISGO-hybrid and the proposed SAIFGO-hybrid algorithms.
●	Folder 9B: Coefficient of Variation (CV) Analysis measuring relative variability for the PSO-hybrid and the proposed hybrid algorithms.
●	Folder 9C: Convergence profile and rate analysis for the GA-hybrid framework and the proposed SAIFGO-hybrid.
●	Folder 9D: Non-parametric Friedman Analysis evaluating global ranking differences among FGO-hybrids and SAIFGO-hybrids.
●	Folder 9E: Interquartile Range (IQR) analysis comparing the dispersion parameters of SAIFGO and the foundational SOA framework.
●	Folder 9F: Nemenyi post-hoc test results evaluating significant pairwise differences for PSO and SAIFGO.
●	Folder 9G: Parametric T-test comparative data analyzing the significance levels between GTO and SAIFGO.
●	Folder 9H: Vargha-Delaney effect size analysis computing the magnitude of performance differences for GA and SAIFGO.
●	Folder 9I: Wilcoxon rank-sum non-parametric test comparison between GTO and SAIFGO.
4. Algorithm Hybrid Frameworks (Validity Indices)
Contains the standard hybrid frameworks for all evaluated algorithms. This directory archives the raw generated outputs and clustering validity indices that were directly used to compile the main comparative data tables in the accompanying publication.



