AGTD Research — StatDetectLLM Pre-2019 Audit

Extension of the ICWSM 2026 paper "A Large Scale Social Web Audit of AI Generated Text 
Detection Systems" (Dutta et al.), testing the StatDetectLLM detector 
(arXiv:2601.06586, built on AdaDetectGPT) on pre-2019 Reddit comments — 
which cannot possibly be AI-generated (pre-GPT-2) — to measure false positive rates.

What's in this repo
- notebooks/ — Jupyter notebooks with the full pipeline
- results/ — output CSVs (p-values per comment, summary comparison table)
- datasets/ — sampled comment lists used for testing (large combined files excluded, regenerate via notebook)

Not included in this repo (too large — clone separately, see setup below):
- AIGD-Dataset/ — the raw Reddit/YouTube dataset
- StatDetectLLM/ — the model code + weights

Note on Windows: Use Git Bash (installed alongside Git for Windows) instead of 
Command Prompt/PowerShell for the terminal commands below, since some commands 
(like nano) are Unix-style. If nano isn't available, edit files directly in 
any text editor (VS Code, Notepad++) instead.

Setup instructions

1. Install Conda (if you don't have it)
Download from anaconda.com/download, install with default settings.

2. Install Git LFS (required — model weights won't download without this)

Mac: brew install git-lfs
Windows: download and run installer from git-lfs.github.com, or use Git Bash
Linux: sudo apt install git-lfs (Ubuntu/Debian)

Then run: git lfs install

3. Create the environment
conda create -n statdetect python=3.11
conda activate statdetect
conda install ipykernel
python -m ipykernel install --user --name statdetect --display-name "Python (StatDetect)"

4. Clone this repo
git clone https://github.com/Payal1461/AGTD-Research.git
cd AGTD-Research

5. Clone the dataset and model (not included above — too large for GitHub)
git clone https://github.com/Social-Insights-Lab/AIGD-Dataset
git clone https://huggingface.co/spaces/stats-powered-ai/StatDetectLLM

6. Unzip the dataset

Mac/Linux:
cd AIGD-Dataset
find . -name "*.zip" -exec unzip -o {} \;
cd ..

Windows (Git Bash): same commands as above work fine.
If unzip isn't available, right-click each .zip file in File Explorer and 
choose "Extract All" instead.

7. Install model dependencies
cd StatDetectLLM
pip install -r requirements.txt
pip install pandas tqdm jupyter
cd ..

8. Get Hugging Face access (Gemma is gated — required)
- Create a free account at huggingface.co
- Accept the license at huggingface.co/google/gemma-3-1b-pt
- Create a Read access token at huggingface.co/settings/tokens
- Run: huggingface-cli login and paste your token

9. IMPORTANT — apply this code fix before running
The original StatDetectLLM/src/FineTune/model.py crashes on CPU (Mac, Windows, 
and Linux all affected) due to device_map='auto' triggering disk-offloading. 
Three fixes needed — open the file in any text editor:

Fix 1 — around line 23, change:
return cls.from_pretrained(model_name, **kwargs, cache_dir=cache_dir, device_map='auto')
to:
return cls.from_pretrained(model_name, **kwargs, cache_dir=cache_dir)

Fix 2 — around line 74, add this line right after model_kwargs = {}:
model_kwargs.update({'low_cpu_mem_usage': False})

Fix 3 — around line 184-189, change:
model.scoring_model = AutoPeftModelForCausalLM.from_pretrained(
    scoring_dir, 
    device_map="auto", 
    low_cpu_mem_usage=True, 
    use_safetensors=True
)
to:
model.scoring_model = AutoPeftModelForCausalLM.from_pretrained(
    scoring_dir, 
    use_safetensors=True
)

10. Launch Jupyter and run the notebooks
jupyter notebook
Open notebooks/01_StatDetect_Test.ipynb, select kernel "Python (StatDetect)", 
run cells in order.

Note on device setting: MODEL_CONFIG uses 'device': 'cpu' throughout, which 
works identically on Mac, Windows, and Linux. No changes needed regardless of OS.

Results so far
See results/StatDetectLLM_pre2019_summary_comparison.csv for the current 
comparison across r/Democrats, r/BlackPeopleTwitter, and r/Republicans 
(all pre-2019, sample size 500 each).

Data notes
- r/Republicans has no 2019 comments file in the source dataset — 2018 was 
  used as the closest available pre-2019 year instead.
- r/Democrats combines 2016-2019 comments for a larger sample pool.
- r/BlackPeopleTwitter 2019 data is split across 20 chunk files, combined 
  before sampling.
- [deleted] and [removed] placeholder comments are filtered out before sampling.
