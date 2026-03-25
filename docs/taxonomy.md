# Taxonomy for Awesome World Action Model (WAM)

This repository uses three top-level buckets:

- `WAM`
- `Related Lineage`
- `Surveys, Benchmarks & Resources`

## WAM

A paper is placed under `WAM` when world modeling directly serves action prediction, policy inference, planning, or control.

Current internal categories are:

- `Policy-oriented WAMs`
- `Autoregressive WAMs`
- `Structured-state WAMs`
- `Joint World-Action Models`
- `Video-generative Policy Models`

### Policy-oriented WAMs

Papers that emphasize direct policy use, zero-shot control, or fast test-time inference.

Examples:

- DreamZero
- Fast-WAM

### Autoregressive WAMs

Papers built around autoregressive action-world generation.

Examples:

- WorldVLA

### Structured-state WAMs

Papers that use structured or physically grounded state representations such as point clouds, reconstructed scenes, or explicit dynamics adaptation.

Examples:

- DyWA
- Structured World Models from Human Videos
- Goal-VLA
- PhysWorld
- DexWM

### Joint World-Action Models

Unified models that jointly learn world evolution and actions in one model.

Examples:

- 3D-VLA
- GR-2
- UVA
- Unified World Models
- DreamVLA
- Genie Envisioner

### Video-generative Policy Models

This category is included inside `WAM` only when **video generation or video world modeling is central to control**.

Included examples:

- Dreamitate
- Gen2Act
- Video Generators are Robot Policies
- mimic-video
- Super-Mimic

Excluded by default:

- direct-vision policy models without world generation
- pure visual encoders used as policies without explicit world modeling or video generation

## Related Lineage

These papers have clear technical lineage to WAM research, but are not classified here as WAM models.

They are split into:

- `Foundations`
- `Near-WAM`

### Foundations

Foundational action-conditioned prediction, latent dynamics, imagination-based control, and other historical ancestors of the field.

### Near-WAM

Robot-control papers that are close to WAM in method or problem setting, but do not cleanly fit the WAM categories above.

Examples:

- LUMOS
- ChronoDreamer
- RoboDreamer
- NovaFlow
- World4RL
- Dexterous World Models
- PointWorld

## Surveys, Benchmarks & Resources

This bucket includes:

- surveys
- robustness studies
- benchmark analyses
- bibliographic resources

Examples:

- Do World Action Models Generalize Better than VLAs? A Robustness Study
- Scalable Policy Evaluation with Video World Models

## Out of Scope

Excluded by default:

- pure VLA policy papers without world prediction
- direct-vision policies without world generation
- pure video generation papers with no control relevance
- pure model-free RL papers
- driving or navigation world models without a clear robot-control connection
- web or GUI agent systems
