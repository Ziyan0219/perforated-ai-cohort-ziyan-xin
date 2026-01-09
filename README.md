# Perforated AI Cohort Submission - Ziyan Xin

This repository contains two complementary examples demonstrating biologically-inspired approaches to continual learning.

## Projects

### 1. SelectivePlasticity - NMDA-Inspired Synaptic Protection

**Highlight**: 86.55% task retention through selective synaptic plasticity

A standalone optimizer that prevents catastrophic forgetting using:
- NMDA receptor-inspired coincidence detection
- Eligibility traces for parameter importance tracking
- Zero memory overhead (reuses Adam's momentum)

**Key Results**:
- 86.55% Task A retention (vs 0% baseline)
- 87% reduction in catastrophic forgetting
- Only +3.2% computational overhead

[View Documentation →](selectivePlasticity/)

### 2. DendriticPlasticity - Integration with PerforatedAI

**Highlight**: First integration of dendritic structure + learning plasticity

Combines PerforatedAI's artificial dendrites with SelectivePlasticity for a complete biologically-inspired continual learning system.

**Key Results**:
- Systematic 8-method comparison
- PAI + Replay achieves 50.66% average accuracy (best combination)
- Demonstrates synergy between forward and backward bio-inspiration

[View Documentation →](continualLearning/)

## Story: From Problem to Solution

### Chapter 1: The Challenge
Catastrophic forgetting remains one of AI's fundamental unsolved problems.

### Chapter 2: Selective Plasticity Solution
Inspired by NMDA receptors, we developed a selective synaptic protection mechanism achieving **86.55% task retention**.

### Chapter 3: Integration with PerforatedAI
We combined our backward pass optimization (SelectivePlasticity) with PerforatedAI's forward pass enhancement (dendrites), creating a complete bio-inspired system.

### Chapter 4: Systematic Validation
Through rigorous 8-method comparison, we demonstrated:
- PAI + Replay achieves best performance
- SelectivePlasticity amplifies replay effectiveness
- Complementary mechanisms create robust continual learning

## Quick Start

### SelectivePlasticity
```bash
cd selectivePlasticity
pip install -r requirements.txt
python experiments/split_mnist.py
```

### DendriticPlasticity
```bash
cd ../continualLearning
pip install -r requirements.txt
# Install PerforatedAI first: cd ../../PerforatedAI && pip install -e .
python continual_learning_experiment.py
```

## Contributions

### Novel Contributions
1. **First NMDA-inspired optimizer** for continual learning
2. **First integration** of dendritic enhancement + selective plasticity
3. **Systematic comparison** across 8 experimental conditions

### Technical Contributions
- Biologically-grounded implementations with clear neuroscience mapping
- Zero-overhead selective plasticity mechanism
- Complete reproducible experiments with visualizations

### Documentation Contributions
- Comprehensive READMEs with biological motivation
- API documentation for community use
- Publication-quality visualizations

## Results Summary

| Project | Key Metric | Value | Comparison |
|---------|-----------|-------|------------|
| SelectivePlasticity | Task Retention | 86.55% | vs 0% baseline |
| SelectivePlasticity | Forgetting Reduction | 87% | 97% → 10.82% |
| DendriticPlasticity | Best Method | PAI + Replay | 50.66% avg accuracy |
| Both | Computational Cost | +3.2% | Minimal overhead |

## Citation

If you use this code in your research, please cite:

```bibtex
@misc{selectiveplasticity2025,
  title={Selective Synaptic Plasticity and DendriticPlasticity for Continual Learning},
  author={Ziyan Xin},
  year={2025},
  url={https://github.com/Ziyan0219/perforated-ai-cohort-ziyan-xin}
}
```

## License

Apache 2.0

## Author

Ziyan Xin - Perforated AI Cohort Application
