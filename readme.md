# Phishing URL Classifier

A machine learning project that classifies a URL as **phishing** or **legitimate** using only the URL text. Built with Python and scikit-learn.

**Status:** in progress. Data loading and cleaning are done; modelling is next.

## Goal
Train and honestly evaluate a classifier that works from the URL string alone, then test it on a separate dataset to see how well it holds up on new data.

## Data
| Dataset | Use | Licence |
|---|---|---|
| [CompPhish (Mendeley Data, v4)](https://data.mendeley.com/datasets/fmbs4kp9wz/4) | Training and validation | CC BY 4.0 |
| [PhishBench-External (Mendeley Data)](https://data.mendeley.com/datasets/2ctjcnm9kn/1) | Final external test | CC BY 4.0 |

The datasets are **not included** in this repo. To run the notebooks, download CompPhish and place `All_Features_threshold90.xlsx` in a `Phishing-URL/Data/` folder in your Google Drive, or change the path at the top of the notebook.

## Progress

- [x] Load CompPhish and keep only `url` and `label` (0 = legitimate, 1 = phishing)
- [x] Clean the data (missing values, duplicates, label conflicts)
- [ ] Split train/test by registered domain, so no domain appears in both
- [ ] Build a single `features(url)` function
- [ ] Baseline model: logistic regression
- [ ] Stronger model: random forest
- [ ] Grouped cross-validation and model comparison
- [ ] Precision, recall, F1 and confusion matrix
- [ ] Error analysis and feature importance
- [ ] Final test on the held-out split and on PhishBench-External
- [ ] Save the model with joblib and add a small prediction script

## Data cleaning summary
| Check | Result |
|---|---|
| Missing or empty URLs / labels | 0 |
| Exact duplicate URLs | 7 extra copies removed (same label each time) |
| URLs with conflicting labels | 0 |
| Near-duplicates (http vs https, trailing slash, truncated) | about 260 extra copies, kept on purpose |
| **Final dataset** | **15,351 URLs: 8,154 legitimate, 7,197 phishing** |

Near-duplicates were kept because they make up about 1.7% of rows, and the domain-grouped split keeps copies of the same page on the same side of the split.

## Known dataset risks
Observed in a small sample of URLs and not yet measured; these will be tested in later steps:
- Legitimate URLs are mostly short homepages, while phishing URLs often have long paths. Length-based features could become shortcuts.
- Many phishing URLs are on free hosting domains (for example `vercel.app`, `github.io`, `webflow.io`), so a model could learn the host instead of phishing behaviour.
- The file is not in random order, so splits must never use row position.

The external dataset is used at the end to check whether these shortcuts hurt performance on new data.

## Repo structure
```
notebooks/   Jupyter / Colab notebooks

data/        not tracked; see the Data section
```

## Limitations (so far)
This will be a URL-only model. It cannot see page content, and it is a learning and portfolio project, **not** a security tool.