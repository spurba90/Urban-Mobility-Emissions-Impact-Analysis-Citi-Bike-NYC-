<img width="809" height="291" alt="Screenshot 2026-02-09 at 6 29 54 PM" src="https://github.com/user-attachments/assets/a6010985-145e-4d98-a205-db3582518dee" />

NYC Citi Bike Usage Pattern Analysis

This project applies big data analytics to examine NYC Citi Bike trip data at scale, uncovering rider behavior patterns, peak demand trends, and sustainability impacts in an urban transportation system. Using a dataset of approximately one million trips (October 2025), we built an end-to-end data pipeline with PySpark to efficiently process, clean, and aggregate high-volume data, followed by exploratory analysis and visualization.

The analysis highlights Citi Bike’s role as a commuter-focused, last-mile transportation solution, with clear weekday and peak-hour demand patterns. Rider segmentation revealed meaningful differences between member and casual users, while trip duration and station-level trends provided actionable insights for system optimization. From a sustainability perspective, the results indicate that Citi Bike usage contributes to reduced car dependency and lower carbon emissions, reinforcing the value of data-driven decision-making in urban mobility and infrastructure planning.


Key Findings
	•	Citi Bike usage peaks during weekday commuting hours (8–10 AM and 5–7 PM), indicating strong alignment with work-related travel.
	•	Member riders use the system more frequently than casual riders and tend to take shorter, more routine trips.
	•	The majority of rides are under 20 minutes, supporting Citi Bike’s role in last-mile and intra-city transportation.
	•	Approximately 75% of trips were estimated to replace car travel, contributing to lower CO₂ emissions and reduced traffic congestion.
	•	Predictable temporal and spatial demand patterns suggest opportunities for improved bike redistribution and station planning.


Tech Stack
	•	PySpark – large-scale data processing and aggregation
	•	Apache Spark – distributed computing for big data analytics
	•	Python – data cleaning, feature engineering, and analysis
	•	Pandas – post-processing and exploratory analysis
	•	Matplotlib & Seaborn – data visualization
	•	Google Colab – cloud-based execution environment
