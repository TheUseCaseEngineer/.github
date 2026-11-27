# Security

The repositories of The Use Case Engineer are learning projects. They are demo setups, and they are not meant to run in production as they are. Each README lists the shortcuts it takes.

## If you find a secret or a vulnerability

Please do not open a public issue.

Go to the **Security** tab of the repository and click **Report a vulnerability**. Only the maintainer sees the report.

This covers, for example:

- a key, a password, a token or an account ID committed by mistake, in code, in a notebook output or in a screenshot;
- a setting that exposes more than the README says it does.

## What to expect

An answer within a few days. If a secret has leaked, it is revoked first and removed from the repository afterwards.

## If you run a use case yourself

- Put your settings in your own `.env` file and never commit it.
- Remove the infrastructure when you have finished testing.
- Do not reuse a demo configuration for real data.
