# AERP-Arc build runner

This repository hosts GitHub Actions workflows that build the private AERP source
on GitHub-hosted Windows and Ubuntu runners, then publish the resulting packages
to the Releases page of `bhagyamehta1-lab/AERP`.

## One-time setup

1. Create a fine-grained GitHub personal access token scoped to
   `bhagyamehta1-lab/AERP` with **Contents: Read and write**.
2. In this repository, open **Settings → Secrets and variables → Actions**.
3. Create a repository secret named `SECURITYKEY` and paste the token value. Both ARC workflows use this exact secret name.
4. In Actions, enable workflows if GitHub prompts you.

Never commit the token into a file or workflow.

## Build and publish

Open **Actions** and run:
- **Build Windows app and publish to AERP**
- **Build Android APK and publish to AERP**

Both workflows check out `packaging/android-windows-app`, run lint and tests,
build the package, and publish a uniquely tagged release to the AERP repository.
