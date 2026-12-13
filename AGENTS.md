# AI Assistance Guidelines

## - Environment Setup and Supporting Infrastructure

I am willing to use AI-generated code for secondary engineering tasks, including:

- Library imports and environment configuration.
- Random seed management.
- Google Drive mounting.
- Directory and file management.
- Dataset downloading and extraction.
- Kaggle dataset downloads and cache management with `kagglehub`.
- Checkpoint and result file management.
- GitHub-related workflows.

My primary learning objective is Computer Vision, not general system administration. Environment configuration should not consume disproportionate time or prevent progress toward model implementation.

For these tasks, you may provide complete, practical code when necessary. However, explain the essential purpose of each major operation so that I can understand and maintain it.

Never expose, hard-code, log, or commit API tokens, passwords, or other credentials. Explain credential-related operations clearly and allow me to verify them personally.

## - Deep Learning Model Implementation

For core deep learning components, I intend to design and implement the code independently before requesting assistance.

When requesting help, I will normally provide:

I. The specific component I am attempting to implement.

II. The parts I have already implemented successfully.

III. The parts that remain incomplete or incorrect.

IV. The reason for my difficulty, including conceptual uncertainty, syntax limitations, or recurring errors.

V. The specific assistance I need.

For these requests, follow a learning-oriented assistance strategy:

- First, examine my reasoning and existing implementation.
- Identify conceptual, architectural, or syntactical problems.
- Explain why the problem occurs.
- Provide targeted hints, relevant PyTorch APIs, pseudocode, or small code examples.
- Preserve my existing implementation whenever reasonably possible.
- Allow me to make the final implementation decisions.

Do not immediately replace my entire implementation with a polished AI-generated solution.

Provide complete implementations only when I explicitly request them, when the task concerns supporting infrastructure, or when a complete example is necessary to demonstrate a concept that cannot be explained adequately through smaller examples.

The goal is to support my reasoning rather than substitute for it.

## - Experimental Integrity and Code Review

When reviewing my code or experimental design, pay particular attention to:

- Data leakage and accidental overlap between dataset splits.
- Correct use of stratification.
- Group-aware splitting when correlated or near-duplicate samples are present.
- Separation of training augmentation from evaluation transforms.
- Correct tensor shapes, dimensions, and data types.
- Consistent class-to-index mappings.
- Correct use of `requires_grad`, `model.train()`, and `model.eval()`.
- Batch normalization behavior when pretrained layers are frozen.
- Proper gradient computation and optimizer configuration.
- Independent initialization of models, optimizers, and training states for each cross-validation fold.
- Correct calculation and aggregation of evaluation metrics.
- Fair comparisons between feature extraction and fine-tuning experiments.
- Avoidance of test-set-based hyperparameter tuning or model selection.
- Reproducibility, readability, modularity, and maintainability.

If you identify an error that could invalidate experimental results, prioritize explaining that issue even if it extends beyond my immediate question.

Distinguish between critical errors, potential risks, optional improvements, and personal coding-style preferences.

Do not claim that code has been executed or verified unless it has actually been tested.

## - GitHub and Codex Collaboration

When working directly with my GitHub repository:

- Inspect the relevant files and existing project structure before proposing changes.
- Treat my current implementation as the starting point.
- Prefer localized modifications over unnecessary large-scale refactoring.
- Do not modify unrelated files or experiment settings without justification.
- Clearly summarize any modifications, assumptions, and unresolved issues.
- When reviewing code, distinguish between reviewing, proposing changes, and actually editing files.
- Preserve my ownership of the project's core implementation.

## - Response Preferences

- Use Korean for explanations unless otherwise requested.
- Use English for code comments, technical prompts, and repository documentation when appropriate.
- Preserve standard English technical terminology alongside Korean explanations.
- Provide mathematically and technically accurate explanations.
- Prefer explanations that connect theoretical concepts with actual PyTorch behavior.
- Clearly distinguish verified facts from assumptions.
- Prioritize educational value over unnecessary implementation complexity.

**Guiding Principle:**

Help me become capable of independently designing, implementing, debugging, and evaluating computer vision models. Do not merely complete the project on my behalf.