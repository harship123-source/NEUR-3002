# A Withdrawal Reflex Gone Wrong

NEUR 3002 final project, Group 14

A computational model of how a population of pain-sensing neurons coordinates the withdrawal reflex, and what happens to the motor response when half of those neurons are lost.

## Research questions

1. How do humans use population coding to coordinate the appropriate withdrawal motion based on the location of a painful stimulus?
2. How can disrupted population coding in multiple sclerosis (MS) provide insight into impaired withdrawal reflexes?

**Population coding** means that information is carried by the combined activity of many neurons rather than by any single one. Here, each sensory neuron responds most strongly to one location on the forefoot, and the pattern across all of them shapes which muscles respond.

## Files

| File | Description |
|---|---|
| [`Neural_Mechanism_Model.ipynb`](Neural_Mechanism_Model.ipynb) | Healthy reflex: stimulus, sensory activity, and motor output |
| [`UPDATED_Neural_Mechanism_Model.ipynb`](UPDATED_Neural_Mechanism_Model.ipynb) | Impaired reflex: random loss of sensory neurons, compared with the intact population |
| [`NEUR3002_Final Presentation.pdf`](NEUR3002_Final%20Presentation.pdf) | Slides on the circuit, MS pathology, and mice as a model organism |

## How the model works

```text
Painful stimulus (location, current)
        |
24 sensory neurons (location tuning, Poisson spikes)
        |
Spinal integration (weighted sum, 30 ms delay)
        |
        +-- excites --> Tibialis anterior   (ankle dorsiflexor)
        +-- excites --> Peroneus longus     (ankle evertor)
        +-- excites --> Biceps femoris      (knee flexor)
        +-- inhibits -> Opposing knee extensor
```

1. **Stimulus.** A location (0.5 to 7.5 cm from the medial edge) and a current (2 to 5 mA) are drawn at random.
2. **Sensory response.** Each neuron has a Gaussian tuning curve around its preferred location. Its firing rises with current above its own threshold and saturates at high current.
3. **Spikes.** Firing rates are converted to spikes with a Poisson process in 1 ms steps.
4. **Spinal integration.** Spikes are smoothed and combined. Medial neurons weigh more heavily on the tibialis anterior, lateral neurons on the peroneus longus, and all neurons equally on the biceps femoris.
5. **Motor output.** The three flexor-side pools rise from a resting rate of 5 spikes/s. The knee extensor falls from 10 spikes/s as biceps femoris drive increases.

### Key parameters

| Parameter | Value |
|---|---|
| Sensory neurons | 24, spread across 0 to 8 cm |
| Receptive field width | About 1.2 cm, varied by neuron |
| Maximum firing rate | About 100 Hz, varied by neuron |
| Activation threshold | 1 to 2 mA |
| Resting sensory rate | 2 Hz |
| Sensory conduction delay | About 40 ms, varied by neuron |
| Spinal processing delay | 30 ms |
| Simulation length | 700 ms |

### Differences between the two notebooks

| | Healthy model | Impaired model |
|---|---|---|
| Stimulus timing | 50 to 300 ms (250 ms long) | 100 to 150 ms (50 ms long) |
| Neurons lost | None | 12 of 24, chosen at random on each run |
| Plots | Stimulus, spike raster, motor output | Spike raster with lost neurons in red, intact vs. damaged motor output |
| Printed output | None | Peak firing rate for each flexor-side pool |

Because the stimulus durations differ, peak values should not be compared across notebooks. The impaired notebook includes its own intact control, which uses the same stimulus and the same spikes.

## Results

Both notebooks use fixed seeds for the stimulus, giving **4.7 mA at 4.88 cm** from the medial edge.

### Healthy reflex

- Sensory neurons tuned near the stimulus fire most.
- The peroneus longus responds most strongly (peak about 29 spikes/s), as expected for a stimulus on the lateral half of the forefoot. The biceps femoris (about 22) and tibialis anterior (about 20) follow.
- The opposing knee extensor is fully suppressed during the response.

### Impaired reflex

Values from the saved notebook run:

| Motor pool | Intact peak (spikes/s) | Damaged peak (spikes/s) | Response vs. intact |
|---|---:|---:|---:|
| Tibialis anterior | 14.9 | 15.0 | 101% |
| Peroneus longus | 24.9 | 29.5 | 124% |
| Biceps femoris | 18.4 | 20.1 | 113% |

*Response vs. intact* compares the increase above the 5 spikes/s resting rate.

In this run, the reflex survived the loss of half its sensory neurons, but the balance between muscles shifted. The outcome depends on **which** neurons are lost, so the damaged values change each time the notebook is run. Losing neurons tuned near the stimulus tends to weaken the response, while losing distant ones can strengthen it, because the model rescales its input to the surviving neurons.

## Running the notebooks

**Google Colab:** open a notebook on GitHub, click **Open in Colab**, then choose **Runtime > Run all**.

**Locally:**

```bash
git clone --branch Project https://github.com/harship123-source/NEUR-3002.git
cd NEUR-3002
pip install jupyter numpy matplotlib
jupyter notebook
```

### Things to try

- Change `fraction_lost` in the impaired notebook to vary the severity of damage.
- Use `np.random.default_rng(1)` for `rng_lesion` to get the same damaged neurons on every run.
- Change the seed for `rng` to test a different stimulus location, current, and set of spikes.
- Change `stim_on_ms` and `stim_off_ms` to vary stimulus timing.

## Limitations

- **Neuron loss stands in for MS damage.** MS primarily involves demyelination in the central nervous system. The model removes sensory neurons entirely and does not simulate slowed or blocked conduction, so it does not test changes in reflex latency.
- **Compensation is assumed.** Rescaling to the surviving neurons is built into the model and is not a finding.
- **Each notebook run shows a single trial.** Conclusions about average effects would need many repeated trials.
- **The circuit is simplified.** Interneurons are represented by weights and a delay, and the output is motor-pool firing rate rather than movement.
- **Species differ across materials.** The notebooks model a human forefoot, while the slides also discuss mice. Findings in mice may not apply directly to people with MS.

## Team

Arshia Ballari, Sana Fatima, Prisha Vishwakarma, Harshi Palakurthy, Hayaa Patel, and Kathy Peng
