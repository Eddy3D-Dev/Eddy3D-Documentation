# ![](/images/icons/Representative_Days.png) Representative Days - [[source code]](https://github.com/Eddy3D-Dev/Eddy3D/search?q=%22Representative%20Days%22)

![](/images/components/Representative_Days-crop.png)

Finds the few days that stand for a whole weather year, so a study that cannot afford 365 days (a UMF microclimate run, an MRT day, a transient wind case) is run on those and weighted by how many days each one represents. ReCliDaR clusters the year's 365 days on eight hourly variables (dry-bulb and dew-point temperature, relative humidity, global, direct and diffuse radiation, wind speed and direction) with k-means, a Gaussian mixture or Ward hierarchical clustering, picks the number of clusters (2 to 5) itself, and returns each cluster's medoid day.  Writes the files of the authors' Python tool: representative days, days per month for each cluster, a seasonal continuity report and a radar plot.  ReCliDaR software: https://doi.org/10.5281/zenodo.20255919. Method: Manapragada & Pignatta (2026), Building and Environment 304:114998, doi:10.1016/j.buildenv.2026.114998.

#### Input

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Output Folder | Dir | Folder the results are written to, as <Folder>/<EPW name>_ReCliDaR_<algorithm>. Unwired: ~/Eddy3D/RepresentativeDays. | `Text` |
| EPW | Weather | An hourly EPW file path, or a Weather object — wire it straight from Download Weather. | `Generic Data` |
| Algorithm | Method | Clustering algorithm: kMeans and HAC (Ward hierarchical) pick the number of clusters by the best silhouette score, GMM (Gaussian mixture) by the lowest BIC. | `Text` |
| Run |  | Cluster the year and write the files. A result already in the folder is read back without a run. | `Boolean` |

#### Output

| Name | Nickname | Description | Type |
| ---- | -------- | ----------- | ---- |
| Representative Days | Days | One day per cluster as DD-MM, in cluster order. | `Text` |
| Hours of Year | HOY | The 24 hours of each representative day, 1-based (1-8760) as every Eddy3D hourly input reads them; one branch per day. | `Integer` |
| Weights |  | Days of the year each representative day stands for (its cluster's size); they sum to 365. | `Integer` |
| Result Folder | Folder | Folder holding <EPW name>_representative_days.csv, _monthly_distribution.csv, _continuity_report.txt and _radar_profiles.jpg. | `Text` |