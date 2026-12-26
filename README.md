# Event ROI and Engagement Analysis

Analysis of cost-effectiveness across five events of Renaissance (E-Summit, MNNIT), using Python.

## Problem
Which events gave the best return in attendance and completion for the money spent, and where was budget used inefficiently?

## Data
A simulated dataset of five events: Strategy Quiz, B-Plan and Fish Tank, Marketing Mavericks, Fin Stars, Game of Stocks. Columns: registrations, attendance, completion, budget, actual cost, sponsorship and top source.

## Method
- Cleaned and checked the data with Pandas
- Calculated cost per attendee, attend rate, completion rate, cost per completer, sponsorship recovery and budget variance
- Visualised results with Matplotlib
- Fitted a simple scikit-learn linear regression as a demo

## Key findings
- B-Plan and Fish Tank was the most expensive, at about Rs 254 per attendee, and went about 10% over budget
- Game of Stocks was the most efficient, at about Rs 60 per attendee with 84% completion
- Fin Stars had the lowest completion rate, at about 73%

## Limitations
The data is simulated and has only five events, so the regression is a demo and not a reliable result.

## Files
- event_roi_analysis.ipynb: the notebook
- event_roi.csv: the dataset
