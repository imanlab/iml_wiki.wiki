# Welcome to the Intelligent Manipulation Lab wiki!

Intelligent Manipulation Lab (IML) resides at the University of Lincoln, UK since 2018. You can check the webpage of IML at [intmanlab.com](https://intmanlab.com)

````markdown
# AI Research Best Practices

This page outlines recommended practices for developing, training, and sharing machine learning experiments. The aim is to improve reproducibility, collaboration, and experiment management.

---

# Experiment Tracking with Weights & Biases (W&B)

Machine learning experiments should use **Weights & Biases (W&B)** to track results and compare experiments.

W&B can record:

- Training and validation losses
- Evaluation metrics
- Hyperparameters
- Model checkpoints
- Experiment configurations

Example:

```python
wandb.init(
    project="example-project",
    config={
        "learning_rate": 1e-3,
        "batch_size": 128,
        "epochs": 100
    }
)

wandb.log({
    "train_loss": train_loss,
    "val_loss": val_loss
})
````

Model checkpoints should be saved as W&B artifacts where possible to allow previous experiments to be recovered.

---

# Configuration Management with YAML

Experiment settings should be stored separately from code using YAML configuration files.

Example:

```
configs/
└── train_config.yaml
```

Example:

```yaml
training:
  batch_size: 128
  epochs: 100
  learning_rate: 0.001

model:
  latent_dim: 32
  hidden_dim: 128
```

Benefits:

* Easier experiment comparison
* Reduced code modification between runs
* Improved reproducibility

---

# Project Structure

A consistent repository structure makes projects easier to understand and maintain.

Example:

```
project/

├── configs/
├── scripts/
├── models/
├── datasets/
├── results/
├── logs/
├── slurm/
├── requirements.txt
└── README.md
```

Recommended usage:

* `configs/` → Experiment parameters
* `scripts/` → Training, evaluation, and preprocessing
* `models/` → Saved checkpoints
* `slurm/` → HPC job scripts
* `requirements.txt` → Dependencies

---

# Dependency Management

Projects should include a dependency file:

```
requirements.txt
```

Example:

```
torch
numpy
wandb
pyyaml
tqdm
```

This allows collaborators to recreate the environment:

```bash
pip install -r requirements.txt
```

For larger projects, Conda environment files can also be used.

---

# HPC Training with SLURM

Large experiments should be executed through a workload manager such as SLURM.

Example submission:

```bash
sbatch train_gpu.sh
```

Example workflow:

```
Dataset Preparation
        ↓
Training
        ↓
Evaluation
        ↓
Results Logging
```

Benefits:

* Correct GPU allocation
* Reproducible compute environment
* Automated experiment execution

---

# Automated Pipelines

Multi-stage experiments should use scripts to automate the workflow.

Example:

```bash
run_experiment.sh
```

which executes:

```bash
python scripts/build_dataset.py
python scripts/train.py
python scripts/evaluate.py
```

This reduces manual errors and ensures experiments are run consistently.

---

# Version Control with Git

All research code should be version controlled.

Commit:

* Source code
* Configuration files
* Documentation
* Training scripts

Avoid committing:

* Large datasets
* Generated logs
* Model checkpoints

Example `.gitignore`:

```
datasets/
models/
logs/
wandb/
*.pt
*.pth
```

Use descriptive commits:

Good:

```
Add W&B experiment tracking
```

```
Implement evaluation pipeline
```

Avoid:

```
update files
```

---

# Recommended Research Workflow

```
Create Environment
        ↓
Install Dependencies
        ↓
Prepare Dataset
        ↓
Configure Experiment (YAML)
        ↓
Run Training (Local/HPC)
        ↓
Track Results (W&B)
        ↓
Evaluate Model
        ↓
Save Results
        ↓
Commit Changes
```

Following these practices improves:

* Reproducibility
* Collaboration
* Experiment organisation
* Research quality

```
```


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