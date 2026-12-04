<h1 align="center">Hourly Transformer Forecasting with TinyTimeMixer</h1>
<p align="center">ETTh1 · Seven target channels · Zero-shot evaluation and limited-data adaptation</p>
<p align="center">
  <a href="TTM_TinytimeMixer.ipynb"><b>Open the notebook</b></a> ·
  <a href="#saved-results">Saved results</a> ·
  <a href="#run-the-experiment">Run the experiment</a>
</p>

> **Problem.** Given the recent oil temperature and six load measurements from an electricity transformer, how well can a pretrained model forecast all seven signals over the next 96 hours? Does adapting it on an early slice of the training series improve the forecast?
>
> **Answer.** The notebook compares IBM Granite TinyTimeMixer R2 as a zero-shot forecaster and with its backbone frozen during fine-tuning. At the same 512-hour context and 96-hour horizon, the saved test MSE moves from **0.36281** to **0.36177** with median pinball training, a reduction of about **0.29%** on this run. [See the notebook outputs](TTM_TinytimeMixer.ipynb).

```mermaid
flowchart LR
    A["ETTh1<br/>Hourly temperature and load"] --> B["Chronological splits<br/>Standardize from training rows"]
    B --> C["Pretrained TTM<br/>Evaluate directly"]
    B --> D["Pretrained TTM<br/>Adapt with a frozen backbone"]
    C --> E["Same 96-hour test windows<br/>MSE by experiment"]
    D --> E
    classDef data fill:#e0f2fe,stroke:#0369a1,color:#0c4a6e
    classDef model fill:#ecfeff,stroke:#0e7490,color:#164e63
    classDef output fill:#fef3c7,stroke:#b45309,color:#78350f
    class A,B data
    class C,D model
    class E output
```

## Saved results

The MSE values come from the committed notebook's test outputs on standardized targets. Lower is better.

| Context → horizon | Evaluation | Test windows | Test MSE |
| :---: | --- | ---: | ---: |
| 512 h → 96 h | Zero-shot baseline | 2,785 | 0.36281 |
| 512 h → 96 h | Few-shot, MSE training loss | 2,785 | 0.36194 |
| 512 h → 96 h | Few-shot, pinball loss at the 0.5 quantile | 2,785 | **0.36177** |
| 1,024 h → 48 h | Zero-shot | 2,833 | 0.33274 |
| 1,536 h → 48 h | Few-shot, MSE training loss | 2,833 | 0.32980 |

All rows use MSE at test time. The 48-hour comparison varies the context length and checkpoint revision as well as fine-tuning. These are saved runs on one series and one split. The notebook also contains example prediction overlays for the first load channel, `HUFL`. [Inspect the plots and logs](TTM_TinytimeMixer.ipynb).

## Data and evaluation

| Split | Configured row interval | Role |
| --- | :---: | --- |
| Train | `[0, 8640)` | Fit the standardizer and supply the early slice used for adaptation |
| Validation | `[8640, 11520)` | Choose the best fine-tuning checkpoint by validation loss |
| Test | `[11520, 14400)` | Score rolling forecasts across all seven targets |

The toolkit supplies earlier observations as context for validation and test forecasts. Fine-tuning sets `fewshot_fraction=0.05` and `fewshot_location="first"`. The toolkit retains an initial history window, then takes 5% of the remaining training rows for the adaptation slice. The standardizer uses the full training split. [Granite TSFM split implementation](https://raw.githubusercontent.com/ibm-granite/granite-tsfm/v0.2.22/tsfm_public/toolkit/time_series_preprocessor.py) · [Fraction selection](https://raw.githubusercontent.com/ibm-granite/granite-tsfm/v0.2.22/tsfm_public/toolkit/util.py)

## Run the experiment

1. Open [`TTM_TinytimeMixer.ipynb`](TTM_TinytimeMixer.ipynb) in Colab or Jupyter. Its first cell installs Granite TSFM `v0.2.22` with notebook dependencies.
2. Run the setup, dataset and zero-shot cells. The notebook downloads the public CSV and pretrained weights.
3. Continue to the few-shot cells to train and evaluate the adapted models. Forecast plots are saved under `ttm_finetuned_models/etth1/`.

The [Python export](ttm_tinytimemixer.py) is convenient for browsing the code. Its Colab `!pip` line requires a notebook or IPython, so use the notebook for the checked-in workflow.

## Sources

- Pretrained model and checkpoint documentation. [IBM Granite TinyTimeMixer R2](https://huggingface.co/ibm-granite/granite-timeseries-ttm-r2)
- Hourly load and oil temperature data. [Electricity Transformer Dataset](https://github.com/zhouhaoyi/ETDataset) · [ETTh1 CSV](https://github.com/zhouhaoyi/ETDataset/blob/main/ETT-small/ETTh1.csv)
