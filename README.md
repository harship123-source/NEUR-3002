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

Two cases with the same stimulus and the same number of lost neurons (12 of 24), differing only in **which** neurons were lost:

| | Case 1: mostly distant neurons lost | Case 2: mostly nearby neurons lost |
|---|---:|---:|
| Lost among the 7 neurons closest to the stimulus | 2 | 6 |
| Tibialis anterior, response vs. intact | 103% | 42% |
| Peroneus longus, response vs. intact | 109% | 47% |
| Biceps femoris, response vs. intact | 114% | 45% |
| Opposing knee extensor | Fully suppressed | Partly suppressed (falls to about 4 spikes/s) |

*Response vs. intact* compares each peak's increase above the 5 spikes/s resting rate. 100% means no change.

- **Losing mostly distant neurons leaves the response close to intact.** The small increase in Case 1 reflects the model averaging over the surviving neurons, not a stronger reflex.
- **Losing neurons near the stimulus weakens the response.** In Case 2, all three flexor-side responses fall to less than half of intact, and the opposing extensor is only partly inhibited.

The reflex therefore depends on which neurons survive, not just how many.

The notebook picks lost neurons at random on each run, so its saved output shows a different example from these two cases.

<details>
<summary>Neurons lost in each case</summary>

- **Case 1:** N1, N2, N4, N6, N7, N8, N10, N13, N14, N19, N20, N22
- **Case 2:** N3, N4, N5, N8, N10, N12, N13, N15, N16, N17, N18, N20

</details>

## Viewing the work

Click either notebook to read it on GitHub, with its code, saved outputs, and plots. To run one or change its values, click the **Open in Colab** badge at the top of the notebook.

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
