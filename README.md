# Elisa Tedde

I work in R&D at [Nielsen](https://www.nielsen.com/), where I develop and validate machine learning models for audience measurement. One question I work on is how to estimate who in a household is watching when several people share a TV.

I studied Computer Engineering at [Politecnico di Torino](https://www.polito.it/) and wrote my master's thesis with the [ML4ITS group](https://github.com/ML4ITS) at NTNU in Norway.

## Master's thesis

[Assessing prostate cancer risk from PSA measurements](https://github.com/ML4ITS/prostate-cancer-prediction)

PSA tests can be weeks or years apart. Using data from 85,000 patients, I compared resampling the measurements at regular intervals with keeping the original visits and modelling the gaps between them.

The model I selected was a two-layer bidirectional GRU. It used age, PSA, time since the previous test and the change in PSA. It achieved **89% accuracy** on 17,002 held-out patient sequences. About 36% of the test set had a recorded prostate cancer diagnosis.

[Classical baselines](https://github.com/ML4ITS/prostate-cancer-prediction/tree/main/Baseline) · [Resampled sequences](https://github.com/ML4ITS/prostate-cancer-prediction/tree/main/Models_1) · [Irregular sequences](https://github.com/ML4ITS/prostate-cancer-prediction/tree/main/Models_2)

## Selected projects

- [Energy imbalance forecasting](https://github.com/elitedde/energy-imbalance-forecasting) · Forecasting the gap between electricity supply and demand in southern Norway using historical imbalances and production plans.
- [Deep learning from scratch](https://github.com/elitedde/deep-learning-from-scratch) · My implementation of forward and backward propagation in Python, along with experiments on autoencoders.
- [EZShop](https://github.com/elitedde/ezshop-pos-system) · A point-of-sale system built in Java by a team of four. The repository includes our requirements, design decisions and integration tests.
- [Survey web app](https://github.com/elitedde/survey-web-app) · A React and Express app for creating surveys and collecting responses under a username, with SQLite for storage.
