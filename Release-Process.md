# Release Process

This document outlines the steps to create and publish a new release of FileMind. The process is automated using GitHub Actions.

## Prerequisites

- You must have push access to the `main` branch of the `Karthikeya-Akhandam/filemind` repository.
- All changes for the new release must be merged into the `main` branch.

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

### Step 3: Monitor the GitHub Actions Workflow

Once the tag is pushed, a new workflow run will be triggered in the [Actions tab](https://github.com/Karthikeya-Akhandam/filemind/actions) of the repository.

You can click on the workflow to monitor its progress. The workflow will:
1.  **Create a new GitHub Release:** A draft release is created with the same name as the tag (e.g., "Release vX.Y.Z").
2.  **Generate Release Notes:** The workflow automatically compiles release notes based on the commit history since the last release.
3.  **Build Binaries:** It runs three parallel jobs to build the standalone executables for Windows, macOS, and Linux.
4.  **Upload Artifacts:** Each build job uploads its compiled binary to the GitHub Release created in the first step.

### Step 4: Verify and Publish the Release

1.  Once the workflow completes successfully, navigate to the [Releases page](https://github.com/Karthikeya-Akhandam/filemind/releases).
2.  You will see a new release with the build artifacts attached.
3.  **Review the auto-generated release notes.** You can and should edit them to be more user-friendly and provide a clear summary of the changes.
4.  If the release was created as a draft, click the **"Publish release"** button to make it public.

The new version is now live! The `install.sh` script will automatically pick up this latest release for new installations.
