# Digital Brand Intelligence | CASETiFY-inspired portfolio demo
**Siwei Wang · Marketing Analytics · Python**

> **Synthetic demonstration:** This project uses 24 invented brand-period-channel records and anonymous brands A–C. No agency or client data is included. Results are illustrative, not actual CASETiFY or competitor results. This is a reconstructed portfolio exercise inspired by media monitoring experience, not an official brand report.

## Business objective
Demonstrate how marketing teams can benchmark brand visibility, compare channel mix and identify growth drivers across two half-year periods.

## Workflow
Data validation → aggregation → year-over-year growth → sample share of voice → channel share → growth contribution → visualization → interpretation.

## Illustrative findings
- Brand A mentions rise 20%; sample share of voice increases from 45.45% to 47.43%.
- Video mentions rise 60%, and channel share increases 10 percentage points.
- Video contributes 90% of Brand A's net mention growth.

![Brand benchmarking](visualizations/brand_benchmark.png)

![Channel mix](visualizations/channel_mix.png)

![Growth drivers](visualizations/growth_drivers.png)

## Files
- `marketing_analysis.ipynb`: executed Python notebook
- `marketing_analysis.html`: standalone report (download and open in a browser)
- `data/demo_mentions.csv`: synthetic input data
- `visualizations/`: exported figures
- `requirements.txt`: dependencies
- `linkedin_copy.txt`: suggested profile copy

## Reproduce
From the repository root, run `pip install -r requirements.txt`, then open `marketing_analysis.ipynb` in Jupyter or VS Code and Run All.

## Limitations
Mention volume measures visibility, not revenue or ROI. Share of voice is restricted to the sample. The data are synthetic and cannot support actual brand recommendations. Real client data should only be used with explicit authorization.
