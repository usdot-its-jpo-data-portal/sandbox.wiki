Other than organizing data by their generated-at timestamps, data in the CV Pilot (CVP) Sandbox are provided as they were received from data providers with no additions or modifications. Data may be available in the CVP Sandbox on the day they were generated or with a couple of days of lag from the date of generation. For data from NYCDOT, each month’s data will be finalized about 11-18 days into the following month.

Current pilot sites and their data include:

Pilot Site | Message Type Available | Update Frequency | Deposit Time Frame
--- | --- | --- | ---
Wyoming DOT (wydot) | BSM and TIM data using [ODE depositor](https://github.com/usdot-jpo-ode/jpo-ode/blob/master/docs/ODE_Output_Schema_Reference.docx) | every 5 minutes | 2017-11-09 to present
Tampa-Hillsborough Expressway Authority (thea) | BSM, TIM, and SPAT, compliant with J2735 specification | Nightly | 2019-01-14 to 2021-03-19
New York City DOT (nycdot) |  Event Logs | Weekly (Sunday to Monday overnight) | 2021-01 to present

Data from WYDOT CVP are generated 7 days a week. For THEA CVP, only data generated on weekdays are publicly accessible. NYCDOT data is released weekly when data management requirements are met. Time and location information for data from NYCDOT is obfuscated and files are aggregated to day-of-week and time-of-day bins. The data held in this data sandbox are not affected by the interventions of the CV pilot and can be analyzed without accounting for the baseline/test periods.

The sandbox data does not contain the full dataset for each data type as some records were retracted to preserve privacy. The data also have not been checked for completeness and duplication. Please account for these factors when you use these data in your research and analyses.

Below are logs of known data pipeline downtime.

**WYDOT**
- WYDOT BSM and TIM data were found to be missing since 2021-03-19 due to a recent ODE release. This has been resolved as of 2021-03-26. 
- WYDOT BSM data was down 2021-03-14 - this has been backfilled.
- WYDOT BSM and TIM pipeline was down between 2021-01-27 and 2021-02-01 due to [Issue #32](https://github.com/usdot-jpo-ode/jpo-s3-deposit/issues/32). Some BSM data has been backfilled but TIM data is still missing from 2021-01-26-22 to 2021-01-31 and will not be backfilled.
- WYDOT BSM and TIM pipeline was down between 2021-01-22 and 2021-01-26 due to [Issue #32](https://github.com/usdot-jpo-ode/jpo-s3-deposit/issues/32). Some BSM data has been backfilled but TIM data is still missing from 2021-01-21 to 2021-01-26 and will not be backfilled.
- WYDOT BSM pipeline was down between 2020-11-01 and 2020-11-02 due to [Issue #21](https://github.com/usdot-jpo-ode/jpo-s3-deposit/issues/21) with ODE. The data has been backfilled but we have not yet checked the data for completeness or duplication.
- WYDOT BSM pipeline was down between 2020-09-01 and 2020-09-11 due to [Issue #22](https://github.com/usdot-jpo-ode/jpo-s3-deposit/issues/22) with ODE.
- WYDOT BSM pipeline was down between 2019-10-01 and 2019-10-11 due to an issue with ODE.
- WYDOT BSM pipeline was down between 2019-09-09 and 2019-09-16 due to an issue with ODE.
- WYDOT BSM pipeline was down between 2019-08-21 and 2019-09-03 due to an issue with ODE.
- WYDOT TIM pipeline was down between 2019-07-01 and 2019-08-21.

**THEA**
- No THEA TIM/SPAT data for 2021-03-17 - 2021-03-19 (this is expected by the project).
- No THEA TIM/SPAT data for 2021-03-09 (this is expected by the project).
- No THEA TIM/SPAT data for 2021-03-01, 2021-03-02, and 2021-03-05 (this is expected by the project).
- No THEA TIM/SPAT data for 2021-02-19 (this is expected by the project).
- THEA BSM/TIM/SPAT data was missing for 2021-01-08 due to server updates, but the data has been backfilled as of 2021-01-11.
- THEA BSM/TIM/SPAT pipeline was down on 2020-11-02 due to RSU upload issues, but the data has been backfilled as of 2020-12-01.
