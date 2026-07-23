# Welcome to the Intelligent Manipulation Lab wiki!

Intelligent Manipulation Lab (IML) resides at the University of Lincoln, UK since 2018. You can check the webpage of IML at [intmanlab.com](https://intmanlab.com)


# AI Best Practices

This page summarises recommended practices for developing, training, and evaluating AI models within IML projects.

Good AI research practice involves making experiments:

- Reproducible
- Trackable
- Easy to compare
- Easy for other researchers to continue

Recommended tools and practices:

- Weights & Biases (W&B) for experiment tracking
- YAML configuration files for experiment settings
- Structured project organisation
- SLURM scripts for HPC training

---

# Experiment Tracking with Weights & Biases (W&B)

Weights & Biases (W&B) provides a platform for monitoring and comparing AI experiments.

Instead of relying only on terminal logs, experiments should record:

- Training and validation losses
- Evaluation metrics
- Hyperparameters
- Model checkpoints
- Experiment notes

---

## Setting up W&B

Install W&B:

```bash
pip install wandb
```

Login using your account:

```bash
wandb login
```

This will open a browser window where you authenticate with your W&B account.

After login, experiments will automatically sync to your W&B dashboard.

---

## Integrating W&B into Existing Training Scripts

Import W&B:

```python
import wandb
```

Initialise a run before training:

```python
wandb.init(
    project="project-name",
    config=config
)
```

Log metrics during training:

```python
wandb.log({
    "train_loss": train_loss,
    "val_loss": val_loss,
    "epoch": epoch
})
```

At the end of training, save important files:

```python
wandb.save("models/model.pt")
```

This allows experiments to be compared directly through the W&B dashboard.

---

# Configuration Management with YAML

Experiment parameters should be stored separately from code using YAML configuration files.

Instead of:

```python
learning_rate = 0.001
batch_size = 128
epochs = 500
```

store parameters in a configuration file.

Example:

```yaml
# configs/train_config.yaml

learning_rate: 0.001
batch_size: 128
epochs: 500
hidden_dim: 128
latent_dim: 32
```

---

## Integrating YAML into Existing Python Scripts

Install PyYAML:

```bash
pip install pyyaml
```

Load the configuration file:

```python
import yaml

with open("configs/train_config.yaml") as f:
    config = yaml.safe_load(f)
```

Replace hard-coded parameters:

Before:

```python
batch_size = 128
epochs = 500

model = Model(hidden_dim=128)
```

After:

```python
batch_size = config["batch_size"]
epochs = config["epochs"]

model = Model(
    hidden_dim=config["hidden_dim"]
)
```

The same configuration can also be passed to W&B:

```python
wandb.init(
    project="project-name",
    config=config
)
```

This ensures that every W&B experiment records the exact parameters used.

---

# Project Structure

AI projects should separate code, configuration, experiments, and generated outputs.

Recommended structure:

```
project/

├── configs/
│   └── train_config.yaml
│
├── scripts/
│   ├── train.py
│   ├── evaluate.py
│   └── preprocess.py
│
├── slurm/
│   └── train_gpu.sh
│
├── results/
├── models/
└── README.md
```

Generated files such as datasets, model checkpoints, logs, and experiment outputs should generally not be committed to GitHub.

---

# HPC Training with SLURM

For large-scale experiments, training should be submitted through SLURM rather than run directly on login nodes.

Example:

```bash
#!/bin/bash
#SBATCH --gres=gpu:a100:1
#SBATCH --time=24:00:00

module load Anaconda3
conda activate environment-name

python scripts/train.py
```

Benefits:

- Correct allocation of GPU resources
- Reproducible training environments
- Ability to run long experiments
- Better use of shared HPC resources

---

# Recommended Workflow

A typical AI research workflow:

```
Data Preparation
        ↓
Configuration Setup
        ↓
Training
        ↓
Experiment Tracking (W&B)
        ↓
Evaluation
        ↓
Analysis
```

Before starting a new experiment:

- Create or update the configuration file
- Record changes in Git
- Track results with W&B
- Save important metrics and checkpoints

These practices improve collaboration, reproducibility, and the ability to build upon previous research.



## IML members

A list of all IML team members can be found [here](https://github.com/imanlab/iml_wiki/wiki/IML-Team).

## Topics of interest in IML include but not limited to: 
* Robotic grasping and manipulation
  * Grasp synthesising
  * Manipulation movements planning
  * Manipulation movements control 
  * Mobile manipulation 
* Teleoperation 
  * Haptic
* Tactile sensing

* AI models for manipulation
* Agri-Food manipulation 
  * selective harvesting 
  * robotic manipulation for crop care
  * robotic manipulation monitoring
## Important deadlines 
Important Conference [deadlines](https://github.com/imanlab/iml_wiki/wiki/Paper-Submission-Deadlines)
# Projects at IML
You will find a list of projects at IML [here](https://intmanlab.com/projects/index.html). 

L-CAS cluster [wiki](https://github.com/LCAS/Cluster_wiki)
## Github repositories
Here you can find a list of IML [Github repositories](https://github.com/imanlab/iml_wiki/wiki/Repositories). Many of them are available to IML group members. 

# New students at IML
If you are a new student/researcher at IML please check out the IML [internal wiki page](https://github.com/imanlab/iml_wiki_internal)

# Other

## IML meetings 
You can find relevant information for the IML meetings [here](https://github.com/imanlab/iml_wiki/wiki/IML-team-members). 

## Managing a GitHub organization
You can find more information about accessing the imanlab github repo. You can read about it at https://help.github.com/en/github/setting-up-and-managing-organizations-and-teams/about-teams

## IML website documentation
The documentation of the IML website (how to edit content, create pages, manage the domain...) can be found in the [imanlab/imanlab.github.io wiki page](https://github.com/imanlab/imanlab.github.io/wiki)


Roles: 
1 - GitHub (Arshad)

2 - YouTube (Willow and IML WIKI/IML WIKI Internal)

3 - Website (Arshad)

4 - IML Weekly Meeting (Venkatesh)

5 - hardware maintenance (Kiyanoush, Willow)

6 - Inventory list and location (Mithun, Venkatesh)

7 - New lab setup (Omer, Vishnu, Soran)

8 - Cluster (Kiyanoush )