# Malaria Cell Review

A local Streamlit demo for the PyTorch malaria cell classification project.
It ships with the trained 0.001 learning-rate model, its validation-selected
review threshold, four held-out NIH examples and evaluation results from all
five learning-rate runs. The trained model loads from disk without downloading
weights or requiring a Colab or Kaggle account.

## Run on Windows

Install Python 3.11 or 3.12, extract the ZIP and open PowerShell in the extracted
folder containing `app.py`. Run these commands:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install torch==2.8.0 torchvision==0.23.0 --index-url https://download.pytorch.org/whl/cpu
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m streamlit run app.py
```

Use `py -3.11` in the first command if Python 3.11 is installed. Streamlit opens
the local web app at <http://localhost:8501>. Press Ctrl+C in PowerShell to stop it.

## Run on macOS or Linux

With Python 3.11 or 3.12, run:

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m streamlit run app.py
```

On CPU-only Linux, you can install the CPU builds of PyTorch and torchvision
first with the PyTorch CPU index used in the Windows instructions.

## Try the demo

- In **Classify a cell**, choose a held-out example or upload a PNG or JPEG of
  one cropped blood cell. The app displays its score and whether it crosses
  the locked review threshold.
- In **Evaluation**, compare the five learning rates and inspect the confusion
  matrix for the model included in this package. The model caught 394 of 400
  parasitized test cells and flagged 584 of the 800 test cells.
- A useful presentation sequence is **Correctly flagged parasitized cell**,
  **False alarm**, then **Missed parasitized cell**.

The test set is balanced. Review counts are specific to that sample. This is a
research demonstration using cropped cell images.

Images come from the [NIH/NLM Malaria Cell Images dataset](https://data.lhncbc.nlm.nih.gov/public/Malaria/).
See [Rajaraman et al. (2018)](https://doi.org/10.7717/peerj.4568).
