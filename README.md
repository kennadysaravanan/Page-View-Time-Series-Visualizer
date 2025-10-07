# Page View Time Series Visualizer

This project visualizes time series data using a line chart, bar chart, and box plots. It uses Pandas, Matplotlib, and Seaborn to visualize a dataset containing the number of page views each day on the freeCodeCamp.org forum from 2016-05-09 to 2019-12-03.

## Features

1. **Line Plot**: Shows daily freeCodeCamp forum page views over time
2. **Bar Plot**: Displays average daily page views for each month grouped by year
3. **Box Plots**: Shows distribution of page views by year and by month

## Data Processing

- Imports data from `fcc-forum-pageviews.csv`
- Cleans data by filtering out days when page views were in the top 2.5% or bottom 2.5% of the dataset

## Installation

Install the required packages:

```bash
pip install -r requirements.txt
```

## Usage

Run the main script:

```bash
python main.py
```

This will generate three image files:
- `line_plot.png`
- `bar_plot.png`
- `box_plot.png`

## Testing

Unit tests are included in `test_module.py` and will run automatically when you execute `main.py`.

## Project Structure

- `time_series_visualizer.py`: Main module with visualization functions
- `main.py`: Entry point for testing
- `test_module.py`: Unit tests
- `fcc-forum-pageviews.csv`: Dataset
- `requirements.txt`: Python dependencies
