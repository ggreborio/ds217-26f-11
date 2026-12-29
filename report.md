# Next-Hour Chicago Beach Air Temperature Forecast

## Executive Summary

During the test period from July to December in 2024, the chosen Ridge model (alpha = 0.1) had a test MAE of ~0.438°C which is ~0.068°C lower than the MAE of the persistence baseline (~0.506°C). The mean absolute error for ridge model is about 13.4% lower ((0.506−0.438)/0.506) than the persistence mean absolute error.

## Data and Cleaning

For the initial cleaning, the release CSV matched the CSV manifest on these seven audits: file name, hash code, byte size, row and column count, column names and time zone. For a complete data set for each hour from 2022 to 2024, we calculated an expectation of 26304 records, per station. Foster had a total of 25407 records and Oak Street had 25482, leaving 897 (3.41% missingness) and 822 (3.13% missingness) missing hours that we kept as gaps rather than imputing.

When auditing the actual data, only 6 out of 50895 rows were removed for an invalid station or a clock time that did not identify one UTC instant. If a reading was out-of-range (ex. humidity reading that is out of 0-100 range) it was set to NA but the row was kept. Three readings were found to be out-of-range and set to NA. 5044 solar readings that were found to be between -20 and below 0 were changed to 0. 

![Release exploration](output/q1_visualizations.png)

## Patterns

During the training period (Jan 2022 to Dec 2023), air temperature follows the annual seasons' cycle, warmer in the summer and colder in the winter. Averaging the monthly means across both stations and both years, temperature was lowest in January (-2.3°C) and highest in July (23.3°C), which is a difference of 25.6°C. Oak Street was warmer than Foster in every month of both years by about 1 degree. 

Air temperature and solar radiation have the strongest correlation (r = 0.27) in the training data. The positive number means sunnier hours tend to be warmer, but the relationship is weak, so solar radiation alone is not a great predictor of temperature. This is an association in training data only.

![Training patterns](output/q5_patterns.png)

## Forecast Design

Persistence only uses the temperature at cutoff to predict the temperature for the next hour, repeating the same temperature. Our chosen model (Ridge, alpha = 0.1) uses 19 predictors from observed readings in the CSV that are measured at cutoff (or imputed median if measurement at cutoff was missing) and calculated measurements: air temperature lags of 1, 24 or 168 hours earlier, past 24 hour mean, wind direction, calendar days. 

We first split the data by the given boundary times into three groups: training (before January 1, 2024), validation (January 1 to July 1, 2024) and test data (July 1, 2024 to January 1, 2025). Then we preprocessed the training data by imputing the gaps with medians for each column, rescaling, and encoding binary columns with OneHotEncoder. The final chosen Ridge model was refit on training plus validation and used for a single test prediction. Every predictor's latest offset is 0 (the cutoff) or earlier, so only the target looks forward. Splits were assigned by target time, preprocessing was fit on training rows for model selection and the test files were opened after the model was chosen.

## Model Results

| Evaluation set | Model | MAE | RMSE | R2 | n |
| --- | --- | --- | --- | --- | --- |
| Validation | persistence_baseline | 0.617 | 1.037 | 0.989 | 8293 |
| Validation | student_model | 0.566 | 0.981 | 0.990 | 8293 |
| Test | persistence_baseline | 0.506 | 0.780 | 0.993 | 8279 |
| Test | student_model | 0.438 | 0.701 | 0.995 | 8279 |

The Ridge model had lower MAE than persistence on both validation (0.566°C vs 0.617°C) and test (0.438°C vs 0.506°C). According to our test data MAE table from Q8.4, the Ridge model (alpha = 0.1) had the lower MAE for all six months (July-Dec). The largest gap between persistence and ridge model MAEs was in October where there was a 0.128°C lower MAE in our Ridge model, a 20.3% difference ((0.633−0.504)/0.633). It won at both stations: Foster 0.437°C vs 0.520°C and Oak Street 0.440°C vs 0.493°C. It also won in every month from July to December 2024.

![Final model results](output/q8_final_visualizations.png)

## Limitations

One limitation of splitting data by time (i.e. January to June for validation data) is that time can become a confounder. The results of the models could be reflecting an actual change in weather as opposed to model performance. This could lower the accuracy of our conclusion that the Ridge (alpha = 0.1) model can predict the target weather better than the persistence model.