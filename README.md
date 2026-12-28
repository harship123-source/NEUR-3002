# NEUR 3002: Homeworks and Final Project

Computational neuroscience coursework in Python and Jupyter. The notebooks cover single-neuron models, associative memory, clustering, and a population-coding model of the pain withdrawal reflex.

The `main` branch holds only this overview. The work is on two other branches:

| Branch | Contents |
|---|---|
| [`Homeworks`](https://github.com/harship123-source/NEUR-3002/tree/Homeworks) | Four course notebooks |
| [`Project`](https://github.com/harship123-source/NEUR-3002/tree/Project) | Final group project: two model notebooks and the presentation |

## Homeworks

| Notebook | Topic | What it does |
|---|---|---|
| [`IntegrateAndFire(Students)FINAL_Fa26.ipynb`](https://github.com/harship123-source/NEUR-3002/blob/Homeworks/IntegrateAndFire%28Students%29FINAL_Fa26.ipynb) | Integrate-and-fire neuron | Simulates membrane voltage under a constant 300 pA input, with a voltage trace and a spike raster |
| [`Leaky_Integrate_and_Fire_(Students)Fa26ipynb.ipynb`](https://github.com/harship123-source/NEUR-3002/blob/Homeworks/Leaky_Integrate_and_Fire_%28Students%29Fa26ipynb.ipynb) | Leaky integrate-and-fire neuron | Adds a leak current (15 nS), so voltage decays toward rest between inputs |
| [`HOPFIELD_student.ipynb`](https://github.com/harship123-source/NEUR-3002/blob/Homeworks/HOPFIELD_student.ipynb) | Hopfield-style associative memory | Trains a Hebbian weight matrix on input/output pairs, then tests recall with partial cues, noise, and a growing number of patterns |
| [`ClusteringActivity.ipynb`](https://github.com/harship123-source/NEUR-3002/blob/Homeworks/ClusteringActivity.ipynb) | Word-embedding clustering | Groups nine words with K-means on spaCy vectors, plots them with PCA, and measures how stable the clusters are under added noise |

### Selected results

- **Hopfield capacity:** with 6-unit random patterns, recall stayed at 100% through five stored pairs, then fell to 33.3% at six.
- **Clustering under noise:** cluster assignments matched the baseline in every run at noise of 0.25 times the data's standard deviation. Mean adjusted Rand index fell to 0.863 at 1.0 times and 0.514 at 2.0 times (20 runs per level).

## Final project

**A Withdrawal Reflex Gone Wrong** (Group 14) asks how a population of pain-sensing neurons coordinates a withdrawal movement suited to where the stimulus lands, and how that coordination might be impaired in multiple sclerosis.

The model follows a stimulus on the forefoot through 24 sensory neurons to four motor pools. A second version silences half of the sensory neurons and compares the motor output with the intact case.

See the [`Project` branch](https://github.com/harship123-source/NEUR-3002/tree/Project) for the notebooks and slides.

## Getting started

### Run in Google Colab

Open any notebook on GitHub and click its **Open in Colab** badge, then choose **Runtime > Run all**.

### Run locally

You need Python 3 and Git.

```bash
git clone https://github.com/harship123-source/NEUR-3002.git
cd NEUR-3002

# Choose a branch
git checkout Homeworks    # or: git checkout Project

pip install jupyter numpy matplotlib seaborn pandas scikit-learn spacy
jupyter notebook
```

The clustering notebook also needs a spaCy language model. Its first code cell installs it, or you can run:

```bash
python -m spacy download en_core_web_md
```

The project notebooks need only NumPy and Matplotlib.

## Acknowledgments

The homework notebooks are based on student templates provided for NEUR 3002. The final project was completed by Group 14, whose members are listed on the `Project` branch.
