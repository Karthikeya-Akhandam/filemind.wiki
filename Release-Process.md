# Release Process

This document outlines the steps to create and publish a new release of FileMind. The process is automated using GitHub Actions.

## Prerequisites

- You must have push access to the `main` branch of the `Karthikeya-Akhandam/filemind` repository.
- All changes for the new release must be merged into the `main` branch.
- Tags must be created on `main` — tags on development branches will be rejected by the workflow.

## Creating a New Release

The entire release process is triggered by pushing a new Git tag to the repository that follows the versioning scheme `vX.Y.Z` (e.g., `v0.2.0`).

### Step 1: Ensure Your Local `main` Branch is Up-to-Date

Before creating a new tag, make sure you have the latest changes from the remote repository.

```bash
git checkout main
git pull origin main
```

### Step 2: Create and Push a New Git Tag

Choose a new version number following [Semantic Versioning](https://semver.org/).

1.  **Create the tag locally:**
    Replace `vX.Y.Z` with your new version number (e.g., `v0.2.0`).

    ```bash
    git tag vX.Y.Z
    ```

2.  **Push the tag to GitHub:**
    This is the step that triggers the automated release workflow.

    ```bash
    git push origin vX.Y.Z
    ```

> **Important:** The tag must point to a commit that exists on the `main` branch. If the tagged commit is only on a development branch, the workflow will fail with an error message and no release will be created.

### Step 3: Monitor the GitHub Actions Workflow

Once the tag is pushed, a new workflow run will be triggered in the [Actions tab](https://github.com/Karthikeya-Akhandam/filemind/actions) of the repository.

You can click on the workflow to monitor its progress. The workflow (`Build and Release`) will:

1.  **Verify the tag is on `main`:** The first step checks that the tagged commit exists on the `main` branch. If not, the workflow aborts immediately.
2.  **Create a new GitHub Release:** A release is created using `softprops/action-gh-release@v2` with auto-generated release notes based on the commit history since the last release.
3.  **Build Binaries:** It runs three parallel jobs to build standalone executables for Windows, macOS, and Linux using PyInstaller.
4.  **Upload Artifacts:** Each build job uploads its compiled binary to the GitHub Release.
5.  **Update `version.txt`:** The version file in `docs/` is updated and committed to `main`.

### Step 4: Post-Release Automation

After the `Build and Release` workflow completes successfully, a second workflow (`Generate Release Data`) runs automatically:

1.  **Fetches release data** from the GitHub API for all published releases.
2.  **Generates `docs/releases.json`** containing release metadata and asset download URLs.
3.  **Commits the file to `main`**, which triggers a GitHub Pages deployment.

This `releases.json` file powers the version selection dropdowns on the [FileMind website](https://karthikeya-akhandam.github.io/filemind/), allowing users to download binaries for any release directly from the site.

### Step 5: Verify the Release

1.  Once the workflow completes, navigate to the [Releases page](https://github.com/Karthikeya-Akhandam/filemind/releases).
2.  Verify the new release has all three platform binaries attached.
3.  Review and optionally edit the auto-generated release notes.
4.  Check the [FileMind website](https://karthikeya-akhandam.github.io/filemind/) to confirm the new version appears in the download dropdowns.

## Workflow Files

| Workflow | File | Trigger |
|---|---|---|
| Build and Release | `.github/workflows/build.yml` | Push of `v*` tag |
| Generate Release Data | `.github/workflows/generate-release-data.yml` | Completion of `Build and Release` or manual dispatch |
| Deploy Docs | `.github/workflows/docs.yml` | Push to `main` that changes `docs/` |
