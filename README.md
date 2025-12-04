# Spotify & YouTube Virality Analysis

**Project Status:** Completed (Dec 2025)

# Spotify Vibe Analysis & Recommendation Algorithm

## Executive Summary
I analysed over 20,000 tracks to investigate the relationship between audio metrics (like danceability and tempo) and song virality.

Initial hypothesis testing revealed that technical audio features alone have near-zero correlation with popularity. Consequently, I pivoted the project from a Predictive Model (trying to predict hits) to a Recommendation Algorithm (grouping songs by vibe).

Using Principal Component Analysis (PCA) and K-Means Clustering, I built a classification model that groups music by its actual audio profile such as 'High Intensity' or 'Acoustic Chill'. This offers a more accurate way to discover cross-genre tracks than traditional genre labels.

## Key Findings
* **The Myth of Virality:** My analysis showed that audio features (Tempo, Key, Loudness) do not predict streams or views. A hit song can be 80 BPM or 180 BPM. Virality is likely driven by external factors (Marketing, Artist Brand) rather than the music's structure.
* **The Viral Platform:** I identified a subset of viral artists (e.g., Passenger) whose YouTube views outpace Spotify streams by a ratio of 25:1, suggesting that platform-specific marketing strategies are necessary, with Spotify being the preferred platform for established artists, and YouTube for newer artists. 
* **The Vibe Clusters:** I successfully segmented the library into 4 distinct sound groups, primarily distinguishing between "Acoustic/Chill" tracks and "High Octane/Workout" tracks, based on audio metrics like danceability, valence, and energy.

## Model Limitations
* **Track-Level vs. Artist-Level:** This model clusters individual songs, not artists. Versatile artists like Bring Me The Horizon will appear in multiple clusters depending on whether a specific track is a heavy metal song or an acoustic ballad. This is intentional, as it ensures playlist consistency based on sound rather than artist name.
* **The "Experimental" Anomaly:** Experimental tracks that deviate from an artist's usual style will be grouped by their actual sound profile, not their established brand.

## Tech Stack
* **Language:** Python 3.9+
* **Data Processing:** Pandas, NumPy, SQLAlchemy
* **Database:** MySQL (hosted locally)
* **Machine Learning:** Scikit-Learn (K-Means, PCA, StandardScaler)
* **Visualisation:** Matplotlib, Seaborn

## Machine Learning Methodology

### 1. Feature Engineering
I selected 5 key audio features that define song "vibes" rather than production quality:
* Danceability, Energy, Acousticness, Valence, Tempo.
* *Note:* I excluded Loudness (as it was collinear with Energy) and Duration (as it is irrelevant to mood).

### 2. Dimensionality Reduction (PCA)
I applied Principal Component Analysis to reduce the 5-dimensional feature space.
* **Variance Explained:** >83% retained with 3 Components.
* **PC1 (Intensity):** Separates Acoustic/Chill from Electronic/Club.
* **PC2 (Rhythm):** Separates High-Speed tracks from Groovy/Danceable tracks.
* **PC3 (Emotion):** Captures the "Happy/Upbeat" vs. "Serious" tone.

### 3. Clustering (K-Means)
I utilised the Elbow Method to determine that k=4 was the optimal number of clusters to balance distinctiveness with interpretability. 
To validate clusters, I randomly sampled Cluster 4, which I identified to be high energy, fast tempo songs, ideal for workouts. Here, I noticed artists like LMFAO (EDM/Pop) and Bring Me The Horizon (Metal) being groupped together.
Despite being from vastly different genres, their songs matched in energies, intensity, and overall vibes, providing a model to identify songs by vibe rather than by limitative labels such as genre. 

## How to Run
1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/YOUR_USERNAME/spotify-analytics.git](https://github.com/YOUR_USERNAME/spotify-analytics.git)
    ```
2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```
3.  **Setup Database:**
    * Import the `spotify_data.sql` file into your local MySQL instance.
    * Create a `.env` file with your DB credentials.
4.  **Run the Notebook:**
    * Open `spotify_analysis.ipynb` in Jupyter or VS Code.
---
*Author: Wong Jung Yong*