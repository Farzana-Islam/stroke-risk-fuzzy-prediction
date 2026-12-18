## Overview

This project builds a fuzzy logic-based stroke risk prediction model validated 
on 500 clinical records. The system uses 32 fuzzy if-then rules derived from 
15 clinical risk factors identified through expert interviews.

## Dataset

- 500 clinical records, 15 clinical risk factors
- Preprocessed and clustered data available in `/data`
- Raw patient data is not included for privacy reasons

## Methods

- Expert elicitation with physicians, neurologists, and surgeons
- 32 fuzzy if-then rules across 15 clinical risk factors
- MATLAB Fuzzy Logic Toolbox (`Stroke.fis`)
- Clustering and evaluation scripts in `/src`

## Publications

- Farzana Islam et al. (2017). Potential risk factor analysis and risk prediction 
  system for stroke using fuzzy logic. Springer AISC, Vol. 573.
- Farzana Islam (2018). A fuzzy logic based predictive model for early detection 
  of stroke. UbiComp 2018.
- Farzana Islam & Rashedur M. Rahman (2026). Data Mining Techniques and 
  Fuzzy Logic to Build a Risk Prediction System for Stroke. IJAIP.

## Author

Farzana Islam
[LinkedIn](https://linkedin.com/in/farzanaa-islam) · [Portfolio](https://farzana-islam.github.io/portal)


## Citation
Please cite as follows

```bibtex
@inproceedings{islam2017potential,
  title={Potential risk factor analysis and risk prediction system for stroke using fuzzy logic},
  author={Islam, Farzana and Shoilee, Sarah Binta Alam and Shams, Mithi and Rahman, Rashedur M},
  booktitle={Computer Science On-line Conference},
  pages={262--272},
  year={2017},
  organization={Springer}
}

@article{islam2026data,
  title={Data mining techniques and fuzzy logic to build a risk prediction system for stroke},
  author={Islam, Farzana and Rahman, Rashedur M},
  journal={International Journal of Advanced Intelligence Paradigms},
  volume={31},
  number={1/2},
  pages={19--39},
  year={2026},
  url={https://doi.org/10.1504/IJAIP.2026.154542}
}

@inproceedings{islam2018fuzzy,
  title={A fuzzy logic based predictive model for early detection of stroke},
  author={Islam, Farzana},
  booktitle={Proceedings of the 2018 ACM International Joint Conference and 2018 International Symposium on Pervasive and Ubiquitous Computing and Wearable Computers},
  pages={1841--1844},
  year={2018}
}




