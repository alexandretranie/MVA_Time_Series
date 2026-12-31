# MVA Time Series

Project for the Machine Learning for Time Series course (MVA, 2026): TS2Vec on gait signals.

## Run the experiments

Requires [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/alexandretranie/MVA_Time_Series.git
cd MVA_Time_Series/code
uv sync
```

Then open `AlexandreTranie_LouisAlmairac.ipynb`, select the `.venv` kernel and run all the cells. It takes about 5 minutes on a Mac GPU, plus the download of the data (200 MB) the first time.

The notebook reads the scores saved in `results/`. To compute everything again, empty `results/` and `models/` (one to two hours).

The encoder and the losses are adapted from the authors' code (MIT licence, see the notebook).

## References

- Paper: Yue et al., [TS2Vec: Towards Universal Representation of Time Series](https://arxiv.org/abs/2106.10466), AAAI 2022
- Authors' code: [zhihanyue/ts2vec](https://github.com/zhihanyue/ts2vec)
- Data: Truong et al., A Data Set for the Study of Human Locomotion with Inertial Measurements Units, IPOL 2019
