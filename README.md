# Predicting departure delays at scheduled departure

![Exclude delay causes from pre-departure predictions](overview.svg)

**Which flights should operations flag for a delay of at least 15 minutes?** The [classification notebook](ClassificationFlightData.ipynb) compares LightGBM, XGBoost, random forest and logistic regression for eight high-volume carriers.

**Model audit.** The original pipeline uses flags derived from recorded delay causes, including carrier and weather delays. Those fields describe the outcome and introduce data leakage. The reported scores cannot establish performance at scheduled departure. The notebook is retained as a historical experiment.

For a fresh evaluation, remove all five cause flags, compute historical rankings using only earlier flights and verify the origin ranking joins on the origin airport. The original test transformation joins it on destination. Compare recall at a fixed alert budget on an untouched later period.

## Evaluation design

- Training and validation cover July 2018 through June 2019. July and August 2019 form the designated test period.
- The prediction cutoff is scheduled departure. Actual departure, arrival and retrospective delay causes would leak future information. Audit feature timestamps before relying on model scores.
- The original CSV files are absent. The notebook preserves the analysis and requires local data paths to rerun.

## More of my analysis

[Marketing attribution](https://github.com/merteygi/AttributionModels) · [Retention dashboard](https://github.com/merteygi/cohort_analysis_demo) · [SQL case study](https://github.com/merteygi/SQL_Examples)

<details>
<summary>Source field dictionary</summary>

<b>FL_DATE</b>: Flight Date (yyyymmdd)<br>
<b>OP_UNIQUE_CARRIER</b>: Unique Carrier Code<br>
<b>OP_CARRIER_FL_NUM</b>: Flight Number<br>
<b>ORIGIN</b>: Origin Airport Code<br>
<b>DEST</b>: Destination Airport Code<br>
<b>CRS_DEP_TIME</b>: CRS Departure Time (local time :  hhmm)<br>
<b>DEP_TIME</b>: Actual Departure Time (local time :  hhmm)<br>
<b>DEP_DELAY</b>: Difference in minutes between scheduled and actual departure time. Early departures show negative numbers.<br>
<b>CRS_ARR_TIME</b>: CRS Arrival Time (local time :  hhmm)<br>
<b>ARR_TIME</b>: Actual Arrival Time (local time :  hhmm)<br>
<b>ARR_DELAY</b>: Difference in minutes between scheduled and actual arrival time. Early arrivals show negative numbers.<br>
<b>CANCELLED</b>: Cancelled Flight Indicator (1=Yes)<br>
<b>CANCELLATION_CODE</b>: Specifies The Reason For Cancellation<br>
<b>CRS_ELAPSED_TIME</b>: CRS Elapsed Time of Flight, in Minutes<br>
<b>ACTUAL_ELAPSED_TIME</b>: Elapsed Time of Flight, in Minutes<br>
<b>AIR_TIME</b>: Flight Time, in Minutes<br>
<b>DISTANCE</b>: Distance between airports (miles)<br>
<b>CARRIER_DELAY</b>: Carrier Delay, in Minutes<br>
<b>WEATHER_DELAY</b>: Weather Delay, in Minutes<br>
<b>NAS_DELAY</b>: National Air System Delay, in Minutes<br>
<b>SECURITY_DELAY</b>: Security Delay, in Minutes<br>
<b>LATE_AIRCRAFT_DELAY</b>: Late Aircraft Delay, in Minutes<br>

</details>
