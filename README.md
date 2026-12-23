# Airline Reliability Beyond Averages

An exploratory analysis of departure delays across 16 airlines serving New York City airports in 2013.

## Project goal

Compare airline departure performance using more than average delay alone. This project examines average and median departure delays, variability, delay distributions, and the number of flights observed for each airline.

## Data

- Source: [`nycflights13::flights` on Rdatasets](https://vincentarelbundock.github.io/Rdatasets/csv/nycflights13/flights.csv)
- Period: 2013
- Primary measure: `dep_delay` (departure delay, in minutes)
- Preparation: removes the import index column and excludes rows missing departure-delay values.

The source data downloads when the analysis runs; it is not included in this repository.

## Tools

Python, Pandas, NumPy, Plotly, Jupyter, and Quarto.

## Analysis

The report includes four interactive charts:

1. Average departure delay by airline.
2. Distribution of departure delays across flights.
3. Standard deviation of departure delays by airline.
4. Flight counts by airline.

It also computes median departure delays and discusses findings and limitations.

## Findings

The report finds that average delays alone do not tell the full story: extreme late departures, differences in delay variability, and differences in flight counts all matter when comparing airlines. Results describe the sampled 2013 NYC flights and are not current airline rankings.

## Reproduce

1. Install [Quarto](https://quarto.org/docs/get-started/) and Python with Jupyter support.
2. Install Python dependencies: `python -m pip install -r requirements.txt`.
3. From this directory, run `quarto render analysis.qmd`.

This downloads the dataset from Rdatasets, so an internet connection is required. Quarto and Python/Jupyter must be installed separately.

## Limitations

The analysis only considers 2013 flights departing NYC. It does not control for weather, congestion, routes, or seasonality, so differences between airlines should not be treated as causal or definitive.

## Author

Debbie Attelus — academic data visualization and analysis project.
