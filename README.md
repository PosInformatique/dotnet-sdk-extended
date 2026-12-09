# dotnet-sdk-extended
Extended .NET SDK Docker image with sqlcmd, Node.js, archive tools, and additional utilities

## Overview
dotnet-sdk-extended is a Docker image based on Microsoft's [mcr.microsoft.com/dotnet/sdk](https://mcr.microsoft.com/en-us/product/dotnet/sdk/about). It adds commonly needed build-time tools so your .NET builds run faster and more reliably in CI.

Included tools:
- Node.js (with npm)
- sqlcmd (cross-platform)
- zip
- 7z
- tar
- wim (via wimtools)

Image registry:
- ghcr.io/posinformatique/dotnet-sdk-extended

## Why this image?
- Faster CI builds: downloading Node.js and sqlcmd during each pipeline run can take minutes. This image bakes them in to reduce setup time and flakiness.

## Tags
- Exact SDK versions:
  - [9.0.306](https://github.com/PosInformatique/dotnet-sdk-extended/pkgs/container/dotnet-sdk-extended/)
  - [9.0.307](https://github.com/PosInformatique/dotnet-sdk-extended/pkgs/container/dotnet-sdk-extended/)
  - [9.0.308](https://github.com/PosInformatique/dotnet-sdk-extended/pkgs/container/dotnet-sdk-extended/)
  - [9.0.309](https://github.com/PosInformatique/dotnet-sdk-extended/pkgs/container/dotnet-sdk-extended/)
  - [9.0.310](https://github.com/PosInformatique/dotnet-sdk-extended/pkgs/container/dotnet-sdk-extended/)
  - [10.0.201](https://github.com/PosInformatique/dotnet-sdk-extended/pkgs/container/dotnet-sdk-extended/)
  - [10.0.300](https://github.com/PosInformatique/dotnet-sdk-extended/pkgs/container/dotnet-sdk-extended/)
  - [10.0.302](https://github.com/PosInformatique/dotnet-sdk-extended/pkgs/container/dotnet-sdk-extended/)
  - [10.0.400](https://github.com/PosInformatique/dotnet-sdk-extended/pkgs/container/dotnet-sdk-extended/)
  - [10.0.404](https://github.com/PosInformatique/dotnet-sdk-extended/pkgs/container/dotnet-sdk-extended/)
  - [10.0.405](https://github.com/PosInformatique/dotnet-sdk-extended/pkgs/container/dotnet-sdk-extended/)
  - [11.0.100](https://github.com/PosInformatique/dotnet-sdk-extended/pkgs/container/dotnet-sdk-extended/)
  - [11.0.101](https://github.com/PosInformatique/dotnet-sdk-extended/pkgs/container/dotnet-sdk-extended/)

## Tool versions
- 7-zip: 26.00
- Node.js: 26.15.0 (LTS)
- npm: 11.21.3
- sqlcmd: 18.7.0001.1
- tar: 1.35
- wim: 1.14.5
- zip: 3.0

## Environment variables
The image exposes the installed versions via:
- `NPM_VERSION`
- `NODE_VERSION`
- `SEVENZIP_VERSION`
- `SQLCMD_VERSION`
- `TAR_VERSION`
- `WIM_VERSION`
- `ZIP_VERSION`

These can be inspected in your CI steps if needed.

## Usage in CI

### GitHub Actions
Replace the default job container with this image to build .NET apps and run Node/npm/sqlcmd without extra installs.

- Example 1: Use the floating major tag
```yaml
name: build

on:
  push:
    branches: [ main ]
  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest
    container:
      image: ghcr.io/posinformatique/dotnet-sdk-extended:9.0
    steps:
      - uses: actions/checkout@v4
      - name: Check tool versions
        run: |
          echo "Node: $NODE_VERSION"
          echo "npm: $NPM_VERSION"
          echo "sqlcmd: $SQLCMD_VERSION"
      - name: Restore
        run: dotnet restore
      - name: Build
        run: dotnet build --configuration Release --no-restore
      - name: Test
        run: dotnet test --configuration Release --no-build --verbosity normal
```

- Example 2: Pin to an exact SDK version
```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    container:
      image: ghcr.io/posinformatique/dotnet-sdk-extended:9.0.306
    steps:
      - uses: actions/checkout@v4
      - run: dotnet build --configuration Release
```

### Azure Pipelines
Use the container at the job level to run your .NET build within this image.

- Example 1: Use the floating major tag
```yaml
trigger:
- main

pool:
  vmImage: 'ubuntu-latest'

jobs:
- job: Build
  displayName: Build
  container: ghcr.io/posinformatique/dotnet-sdk-extended:9.0
  steps:
  - checkout: self
  - script: |
      echo "Node: $NODE_VERSION"
      echo "npm: $NPM_VERSION"
      echo "sqlcmd: $SQLCMD_VERSION"
    displayName: Check tool versions
  - script: dotnet restore
    displayName: Restore
  - script: dotnet build --configuration Release --no-restore
    displayName: Build
  - script: dotnet test --configuration Release --no-build --verbosity normal
    displayName: Test
```

- Example 2: Pin to an exact SDK version
```yaml
jobs:
- job: Build
  container: ghcr.io/posinformatique/dotnet-sdk-extended:9.0.306
  steps:
  - checkout: self
  - script: dotnet build --configuration Release
    displayName: Build
```

## Notes
- The base is the official .NET SDK image; only build-time tools are added.