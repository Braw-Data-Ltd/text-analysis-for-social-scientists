# Text Analysis

## Option 1: Using Google Colab (recommended)

For this course we recommend using [Google Colab](https://colab.research.google.com/), which allows you to run Jupyter Notebooks in your browser without installing anything. You just need a [Google account](https://support.google.com/accounts/answer/27441?hl=en).

**Getting started with Colab:**
1. Go to [colab.research.google.com](https://colab.research.google.com/)
2. Sign in with your Google account
3. Open a notebook using the "Open in Colab" badges in the [code README](../code/README.md)
4. For R notebooks: go to **Runtime > Change runtime type** and select **R**
5. Run the first code cell: it installs anything that is not already available

### Python packages

Most are pre-installed in Colab; a `%pip install` line at the top of each notebook adds anything missing (in practice, `gensim`):
* `nltk` - for tokenisation, stopwords, stemming/lemmatisation and keywords-in-context
* `scikit-learn` - for building the document-term matrix, TF-IDF weighting and cosine similarity
* `wordcloud` - for word clouds
* `gensim` - for topic modelling (LDA) and coherence scores
* `pandas` - for data manipulation
* `matplotlib` - for visualisation

### R packages

A code cell at the top of each R notebook installs these for you in Colab. **This takes a few minutes**, so run it first:
* `quanteda` - for tokenisation, stopwords, stemming, document-feature matrices and keywords-in-context
* `quanteda.textstats` - for word frequencies
* `quanteda.textplots` - for word clouds
* `topicmodels` - for topic modelling (LDA)
* `tidytext` and `reshape2` - for turning topic model output into tables
* `ggplot2` and `dplyr` - for visualisation and data manipulation (pre-installed in Colab)

---

## Option 2: Running locally on your own machine

If you prefer to work on your own computer (e.g., for use after the course), follow the step-by-step instructions below.

### Installing Python

**Windows:**
1. Download the latest Python installer from [python.org/downloads](https://www.python.org/downloads/)
2. **Important:** During installation, tick the box that says **"Add Python to PATH"**
3. Click "Install Now" and wait for the installation to complete
4. Verify the installation by opening **Command Prompt** (search for `cmd`) and typing:
   ```
   python --version
   ```
   You should see something like `Python 3.12.x`

**macOS:**
1. Download the macOS installer from [python.org/downloads/macos](https://www.python.org/downloads/macos/)
2. Open the downloaded `.pkg` file and follow the prompts
3. Verify by opening **Terminal** and typing:
   ```
   python3 --version
   ```

**Linux:**
Python is usually pre-installed. Check with `python3 --version`. If not installed, use your package manager (e.g., `sudo apt install python3 python3-pip` on Ubuntu/Debian).

### Installing Python packages

Once Python is installed, open your terminal (Command Prompt on Windows, Terminal on macOS/Linux) and run:

```
pip install nltk scikit-learn wordcloud gensim pandas matplotlib jupyterlab
```

The notebooks download the NLTK data they need (stopword lists, tokeniser models) automatically when you run them.

### Installing R and RStudio

1. Download and install R from [cran.r-project.org](https://cran.r-project.org/) — choose the version for your operating system
2. Download and install RStudio Desktop (free) from [posit.co/download/rstudio-desktop](https://posit.co/download/rstudio-desktop/)
3. Open RStudio and install the required packages by running in the R console:
   ```r
   install.packages(c("quanteda", "quanteda.textstats", "quanteda.textplots",
                      "topicmodels", "tidytext", "reshape2", "ggplot2", "dplyr", "jsonlite"))
   ```

**Note for macOS and Linux users:** `topicmodels` needs the GSL library. Install it first with `brew install gsl` (macOS, using [Homebrew](https://brew.sh/)) or `sudo apt install libgsl-dev` (Ubuntu/Debian). Windows users do not need this step.

### Running Jupyter Notebooks locally

**For Python notebooks:**
1. Open your terminal and type:
   ```
   pip install jupyterlab
   ```
2. Navigate to the folder containing the course notebooks:
   ```
   cd path/to/text-analysis-for-social-scientists/code
   ```
3. Launch Jupyter Lab:
   ```
   jupyter lab
   ```
4. Your browser will open with the Jupyter interface — click on a notebook file to open it

**For R notebooks in Jupyter:**
1. Open R (or RStudio) and install the IRkernel:
   ```r
   install.packages('IRkernel')
   IRkernel::installspec()
   ```
2. Launch Jupyter Lab from your terminal (`jupyter lab`) — R will now appear as a kernel option
3. Alternatively, you can open the R notebooks directly in RStudio (File > Open File)

### Troubleshooting

| Problem | Solution |
|---------|----------|
| `python` command not found (Windows) | Re-run the Python installer and tick "Add Python to PATH" |
| `pip` command not found | Try `python -m pip install ...` instead |
| `jupyter` command not found | Try `python -m jupyter lab` instead |
| Package installation fails | Try running your terminal as administrator (Windows) or with `sudo` (macOS/Linux) |
| `topicmodels` fails to install (macOS/Linux) | Install the GSL library first (see note above) |
| R notebooks won't open in Jupyter | Make sure you ran `IRkernel::installspec()` from within R |
