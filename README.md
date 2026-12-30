# Placement ZTCG Internship

## Project Purpose

This repository is for my Placement.pk Cloud Security and DevSecOps internship. Its purpose is to build a secret-safe foundation for future DevSecOps tasks.

## Security Practices

- The .gitignore file blocks secret files from being uploaded.
- Gitleaks scans the repository for passwords and API keys.
- Real secrets must never be committed to GitHub.

## Running the Secret Scanner

Run this command in the repository folder:

gitleaks detect --source . -v

## Secrets Policy

Secrets should be stored in environment variables or a secrets manager, not in code or in this repository.
