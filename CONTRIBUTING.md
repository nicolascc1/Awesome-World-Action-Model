# Contributing

Thanks for helping improve `awesome-world-action-model`.

## What To Submit

Add papers that satisfy at least one of the following:

- Explicitly belong to the `World Action Model` line.
- Jointly model future world evolution and action generation in a way that is clearly relevant to WAM research.
- Use video generation or video world modeling as a direct substrate for robot policy learning.
- Provide a foundational or broader world-model paper that is important for understanding WAM lineage.
- Provide a survey, benchmark, or resource that materially helps WAM / world-model research.

## What To Avoid

- Pure VLA policy papers without rollout, dynamics prediction, or world modeling.
- Direct-vision policy papers without world generation or world modeling.
- Pure video generation papers with no action-conditioning or interactive control relevance.
- Pure model-free RL papers.
- Blog posts or secondary summaries as primary entries.

## Required Fields

Every paper in `data/papers.json` should include:

- `id`
- `title`
- `year`
- `authors`
- `venue`
- `track`
- `category`
- `paper_url`
- `summary`
- `tags`

Optional but recommended:

- `project_url`
- `code_url`

## Category Choices

Current categories are:

- `policy_oriented_wams`
- `autoregressive_wams`
- `structured_state_wams`
- `joint_world_action_models`
- `video_generative_policy_models`
- `world_model_foundations`
- `broader_world_models`
- `surveys`

If a new category is needed, update both:

- `data/papers.json`
- `scripts/render_readme.py`

## Editing Workflow

1. Add or update entries in `data/papers.json`.
2. Run `python3 scripts/render_readme.py`.
3. Check the diff in `README.md`.
4. Keep summaries factual and short.

## Source Policy

- Prefer official paper links from arXiv or the publisher.
- Prefer official project pages or official code repositories.
- Do not use third-party paper mirrors as the primary paper URL.
