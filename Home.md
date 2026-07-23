# Welcome to the Intelligent Manipulation Lab wiki!

Intelligent Manipulation Lab (IML) resides at the University of Lincoln, UK since 2018. You can check the webpage of IML at [intmanlab.com](https://intmanlab.com)

# AI Best Practice: Experiment Management and Reproducible Training

Modern AI research projects require more than just implementing a model. Good practice involves making experiments reproducible, trackable, and easy for others to understand.

This project uses:

- **Weights & Biases (W&B)** for experiment tracking
- **YAML configuration files** for managing hyperparameters
- **Structured Python scripts** for repeatable workflows
- **SLURM scripts** for reproducible HPC execution

---

## Experiment Tracking with Weights & Biases (W&B)

Weights & Biases provides a central dashboard for monitoring experiments.

Instead of relying only on terminal output, training runs are automatically logged with:

- Training and validation losses
- Model metrics
- Hyperparameters
- Evaluation results
- Model checkpoints/artifacts

Example:

```python
import wandb

wandb.init(
    project="latent-gru-world-model",
    config=config
)

wandb.log({
    "train_loss": train_loss,
    "val_loss": val_loss
})
```

Benefits:

- Compare multiple experiments
- Track improvements over time
- Identify failed runs
- Share results with collaborators
- Maintain a history of model development

---

## Configuration Management with YAML

Hyperparameters should not be hard-coded throughout the codebase.

Instead, store experiment settings in configuration files:

Example:

```yaml
batch_size: 128
epochs: 500
learning_rate: 0.001
latent_dim: 32
hidden_dim: 128
```

Python scripts then load the configuration:

```python
import yaml

with open("configs/train_config.yaml") as f:
    config = yaml.safe_load(f)
```

Benefits:

- Easier experiment changes
- Improved reproducibility
- Clear documentation of model settings
- Prevents accidental differences between runs

---

## Structured Training Pipeline

AI projects should separate different stages of development:

```
Dataset Preparation
        ↓
Training
        ↓
Evaluation
        ↓
Analysis
```

Example project structure:

```
project/

├── configs/
│   └── train_config.yaml
│
├── scripts/
│   ├── build_dataset.py
│   ├── train.py
│   └── evaluate.py
│
├── slurm/
│   └── train_gpu.sh
│
└── README.md
```

This makes workflows easier to understand, reproduce, and maintain.

---

## HPC Training with SLURM

For large experiments, training should be executed through job scheduling systems rather than manually running processes.

Example SLURM script:

```bash
#!/bin/bash
#SBATCH --gres=gpu:a100:1
#SBATCH --time=24:00:00

module load Anaconda3
conda activate latentgru

python scripts/train.py
```

Benefits:

- Automatic resource allocation
- Reproducible GPU configuration
- Ability to run long experiments remotely
- Better use of shared computing resources

---

## General AI Research Best Practices

Recommended practices:

- Track every experiment
- Save configurations with results
- Keep datasets and generated files separate from source code
- Use version control (Git)
- Document dependencies and environments
- Automate repetitive workflows
- Make experiments reproducible for collaborators

Following these practices improves reliability, collaboration, and the ability to build upon previous research.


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