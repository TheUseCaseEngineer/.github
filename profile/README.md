<p align="center">
  <img src="https://raw.githubusercontent.com/TheUseCaseEngineer/.github/main/profile/assets/banner.png" alt="The Use Case Engineer. Real data and AI use cases, engineered end to end." width="100%">
</p>

**One real use case per video, explained and built end to end.**

This is where the code of the YouTube channel [The Use Case Engineer](https://www.youtube.com/@TheUseCaseEngineer) lives.

Each video starts from a concrete problem, explains why each piece of the solution is there, then builds the whole thing for real: infrastructure, data pipelines, machine learning models, APIs and dashboards. Each use case has its own repository here, so you can read it, run it and take it apart yourself.

## The use cases

| # | Use case | Built with | Video | Code |
| --- | --- | --- | --- | --- |
| 01 | Real-time fraud detection | AWS: SageMaker, Lambda, Kinesis, Glue (Spark), PostgreSQL, Terraform | [Watch](https://www.youtube.com/watch?v=ox2etbr8wEU) | [aws-realtime-fraud-detection](https://github.com/TheUseCaseEngineer/aws-realtime-fraud-detection) |

## How the repositories are organized

New use cases all start from the same [template](https://github.com/TheUseCaseEngineer/use-case-template), so once you have followed one, you know your way around the next.

- **The README follows the video.** The use case, its constraints, the architecture and the reason behind each choice, what you need, how to run it, what it costs, how to remove it, and its limits.
- **A Makefile wraps every step.** You type short commands instead of long ones.
- **The code from the video is kept.** Each repository has a tag for the code exactly as it was filmed, even when the repository improves later.
- **No secrets in Git.** Your settings go in a local `.env` file that is never committed.

## Before you run anything

These are learning projects, not production systems. They create real cloud resources, and some of them cost money for as long as they run. Each README says what to expect and how to remove everything when you are done.

## Questions and ideas

- A step does not work, or something is not clear? Open an issue in the repository of that use case, or leave a comment under the video.
- An idea for a future use case? [Suggest it here](https://github.com/TheUseCaseEngineer/.github/issues/new/choose).
- You spotted a mistake? Corrections are welcome: see [how to contribute](https://github.com/TheUseCaseEngineer/.github/blob/main/CONTRIBUTING.md).
