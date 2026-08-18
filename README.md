# Introducing an Open Corpus of Critical Audit Matter (CAM) Disclosures

### Paper: [SSRN](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7303879)

### Dataset: [OSF](https://osf.io/tv2u5/)

### Authors
**Julian Wang**  
University College, University of Oxford  

**Victor Xiaoqi Wang**  
College of Business, California State University Long Beach  

## Overview

Critical Audit Matters (CAMs) provide unusually direct evidence on where an audit demanded especially challenging, subjective, or complex judgment. Although CAM disclosures are publicly available, they are embedded in lengthy SEC filings and do not follow a standardized format, making large-scale collection difficult.

This repository accompanies our paper, **"Introducing an Open Corpus of Critical Audit Matter (CAM) Disclosures."**

We provide an open corpus containing:

- **29,054 individual CAMs**
- **21,857 firm-year 10-K filings**
- Filings from the introduction of the CAM requirement through **March 31, 2026**
- An average of **1.33 CAMs per filing**

Each CAM is decomposed into three text fields:

- **Title** – the heading assigned by the auditor
- **Description** – the CAM and the considerations that led the auditor to identify it as critical
- **Procedure** – the auditor's description of how the CAM was addressed in the audit

Each observation also includes filing and company identifiers that allow researchers to merge the corpus with financial, market, governance, and other datasets.

## Data Access

The CAM corpus and accompanying data dictionary are freely available from OSF:

**https://osf.io/tv2u5/**

The dataset is distributed as a CSV file in which each row represents one Critical Audit Matter.

## Dataset Variables

| Variable | Description |
|----------|-------------|
| `CIK` | Company's Central Index Key assigned by the SEC |
| `Company` | Company name |
| `Fdate` | Filing date of the 10-K |
| `CAM#` | Sequence number of the CAM within the auditor's report |
| `CAM_Count` | Total number of CAMs identified in the auditor's report |
| `Title` | Title of the CAM |
| `Description` | Description of the CAM and why it was identified as critical |
| `Procedure` | Audit-procedure passage describing how the CAM was addressed |
| `ReportPeriod` | Reporting-period end date of the 10-K |
| `Url_HTM` | URL of the 10-K filing in HTML format on EDGAR |

## Methodology

The collection methodology is developed and validated in our companion paper:

**Wang, Julian and Victor Xiaoqi Wang.  
"Leveraging Large Language Models to Democratize Access to Costly Datasets for Academic Research."**

Available at SSRN:  
https://ssrn.com/abstract=5012660

The approach combines deterministic retrieval rules with large language models to identify individual CAMs and separate their titles, descriptions, and audit procedures.

## Validation

The extraction procedure was evaluated against a manually verified benchmark of 500 audit reports containing 712 CAMs.

Exact-text agreement was:

- **98.74%** for CAM titles
- **98.74%** for CAM descriptions
- **97.75%** for audit-procedure passages

When differences involving only spacing, punctuation, or character encoding are included, agreement exceeds **99%** for all three fields.

## Citation

If you use the CAM corpus in your research, please cite:

> Wang, Julian and Victor Xiaoqi Wang. 2026.  
> "Leveraging Large Language Models to Democratize Access to Costly Datasets for Academic Research."  
> Available at SSRN: https://ssrn.com/abstract=5012660  
> https://doi.org/10.2139/ssrn.5012660

The data resource is described in:

> Wang, Julian and Victor Xiaoqi Wang. 2026.  
> "Introducing an Open Corpus of Critical Audit Matter (CAM) Disclosures."  
> Available at SSRN: https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7303879

## BibTeX

```bibtex
@article{wang2026democratize,
  author = {Wang, Julian and Wang, Victor Xiaoqi},
  title = {Leveraging Large Language Models to Democratize Access to Costly Datasets for Academic Research},
  year = {2026},
  note = {Available at SSRN},
  doi = {10.2139/ssrn.5012660},
  url = {https://ssrn.com/abstract=5012660}
}

## Updates and Feedback

The corpus will be periodically updated as additional 10-K filings containing Critical Audit Matters become available.

We welcome feedback, corrections, and suggestions regarding the corpus. Users are encouraged to verify observations that are central to their analyses against the original SEC filing using the filing URL supplied with each record.
