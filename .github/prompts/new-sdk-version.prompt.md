---
description: Prepare and validate a new .NET SDK image version.
agent: agent
argument-hint: Exact .NET SDK version (for example, 10.0.405)
---

Prepare the repository for .NET SDK version `${input:sdkVersion:Exact .NET SDK version, for example 10.0.405}`. This is an exact SDK image tag, not a floating major or minor tag. If it is missing or not a valid exact SDK version, ask for a valid version before making changes.

1. Add the version once to the `## Tags` list in `README.md`, following the existing link and ordering conventions.
2. Set `DOTNET_SDK_VERSION` to the version in both `.github/workflows/github-actions-ci.yaml` and `.github/workflows/github-actions-release.yaml`. Set the release workflow's `run-name` to `v` followed by the version. If the CI workflow also has a version-specific `run-name`, update it too. Preserve unrelated workflow settings.
3. From the repository root, build the local image with the exact requested version:

   ```powershell
   docker build -t dotnet-sdk-extended -f .\Dockerfile --build-arg DOTNET_SDK_VERSION=<version> .
   ```

   Replace `<version>` with the validated version. Do not rely on the Dockerfile's default version. If the build fails, stop validation and report the failure; do not use an older image.
4. Run the built image non-interactively, using its normal entrypoint, and verify that the SDK version equals the requested version:

   ```powershell
   docker run --rm dotnet-sdk-extended dotnet --version
   ```

5. Retrieve all tool version environment variables from the image:

   ```powershell
   docker run --rm dotnet-sdk-extended printenv SEVENZIP_VERSION NODE_VERSION NPM_VERSION SQLCMD_VERSION TAR_VERSION WIM_VERSION ZIP_VERSION
   ```

   If the command fails, do not interpret its output as a complete list; report the failure. Otherwise, the output values correspond to the variables in the given order. Compare them respectively with 7-zip, Node.js, npm, sqlcmd, tar, wim and zip under `## Tool versions` in `README.md`. Update mismatched version numbers to match the image, preserving descriptive text such as `(LTS)` when still applicable. Account for any non-version prefix in an environment variable rather than discarding version components. If a value is missing, ambiguous or cannot be compared reliably, report the issue instead of guessing.
6. Check the final diff for the requested version and tool-version updates. Report the build and validation results, including any mismatch or blocker. If Docker is unavailable or a command fails, explicitly report that validation could not be completed.

Do not publish the image, create a release, commit, or push.
