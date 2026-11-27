# Routing bank customer messages

## Requirements

Python 3.9 or later.

```
pip install -r requirements.txt
```

## Data

Download `train.csv` and `test.csv` from the Banking77 dataset and put them in a `data/` folder next to the notebook:

- https://github.com/PolyAI-LDN/task-specific-datasets/tree/master/banking_data
- also available at https://huggingface.co/datasets/PolyAI/banking77

Banking77 is released under the CC BY 4.0 licence. Please cite Casanueva et al. (2020), *Efficient Intent Detection with Dual Sentence Encoders*.

## Run

Open `banking_message_routing.ipynb` and choose "Restart kernel and run all cells". The random seed is fixed (42), so the results are reproducible.

```
banking_message_routing.ipynb
requirements.txt
data/
    train.csv
    test.csv
```
