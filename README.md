# Market Sentiment vs Trader Behavior

An exploratory Python notebook examining how historical trading activity and closed profit/loss (PnL) relate to the Fear-Greed Index through data cleaning, date alignment, aggregation, and visualization.

## Analysis workflow

1. Load historical trade records and daily sentiment observations.
2. Normalize column names, parse timestamps, and merge trades and sentiment classifications by date.
3. Compare distributions of closed PnL, total token volume, and trade counts by sentiment classification.
4. Chart daily mean PnL, sentiment over time, and the overall PnL distribution.

## Repository contents

| Path | Purpose |
| --- | --- |
| [notebook_1.ipynb](notebook_1.ipynb) | Analysis code and stored notebook outputs |
| [csv_files/](csv_files/) | Input CSV placeholders (currently empty) |
| [outputs/](outputs/) | Existing visualization screenshots |
| [ds_report.pdf](ds_report.pdf) | Project report |

## Local setup

```bash
git clone https://github.com/Maheshagathamudi/Market-Sentiment-vs-Trader-Behavior.git
cd Market-Sentiment-vs-Trader-Behavior
python -m pip install pandas matplotlib seaborn notebook
jupyter notebook notebook_1.ipynb
```

### Required data

Both checked-in CSV files are empty. Supply suitable datasets that you have permission to use before attempting a full rerun:

- `csv_files/fear_greed_index.csv`: columns `date`, `classification`, `value`.
- `csv_files/historical_data.csv`: columns `Timestamp IST`, `Closed PnL`, `Size Tokens` (underscore variants are also accepted). The timestamp parser expects `DD-MM-YYYY HH:MM`.

The notebook was originally written for Colab and loads files from `/content/`. To use local files, change the two `pd.read_csv` paths in the loading cell to the paths above. Execute all cells in order. Generated plots are saved in `outputs/`.

## Limitations

The existing notebook and report record exploratory work, but the results cannot currently be reproduced from the repository alone because the original data is missing. Associations between sentiment and outcomes do not establish causation. This project is for data analysis practice, not market forecasting or investment decision-making.

## Author

[Agathamudi Mahesh](https://github.com/Maheshagathamudi)
