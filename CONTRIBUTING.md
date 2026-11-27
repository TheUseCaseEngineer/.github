# Contributing

Thank you for taking the time.

These repositories go with the videos of [The Use Case Engineer](https://www.youtube.com/@TheUseCaseEngineer). Their first job is to help people learn, so a clear explanation matters more here than a clever trick.

## What helps the most

- Fixing a step that no longer works (a tool changed, a command fails, a link is dead).
- Making an explanation clearer.
- Fixing a typo or a mistake.
- Telling us what confused you. An issue that says "I got lost here" is a real contribution.

## Before a larger change

Open an issue first and describe what you have in mind. It avoids working for nothing if the change does not fit the use case.

Keep one thing in mind: each repository follows a video. The code exactly as filmed is kept under a tag, and the main branch may improve afterwards. If your change makes the repository differ from the video, the README has to say so.

## How to propose a change

1. Fork the repository and create a branch.
2. Keep the change small and focused on one thing.
3. If the repository has a `.pre-commit-config.yaml`, run the checks: `pre-commit run --all-files`.
4. Open a pull request. Say what you changed, why, and how you checked that it works.

## Never commit secrets

No keys, passwords, tokens, account IDs or personal e-mail addresses, in code, in notebook outputs or in screenshots. Settings belong in a local `.env` file, which is ignored by Git. If you see a secret in a repository, do not open a public issue: follow [SECURITY.md](SECURITY.md).

## Be kind

Everyone here was a beginner once. See the [code of conduct](CODE_OF_CONDUCT.md).
