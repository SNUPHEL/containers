# SNUPHEL Containers

Container images for the SNUPHEL lab's ML/DL development workspaces, published to the GitHub Container Registry.

## Available Images

- `ghcr.io/snuphel/containers/nvidia-universal-env`: NVIDIA NGC-based GPU image with CUDA, cuDNN, and common ML/DL toolchains. Tags follow a `stable-YYYY-mon` scheme (e.g. `stable-2026-apr`).

## Usage

​```bash
docker pull ghcr.io/snuphel/containers/nvidia-universal-env:stable-2026-apr
​```

## Source

Dockerfiles and the CI pipeline that builds these images live in the lab's internal GitLab: <https://git.snuphel.com/dlpcs/terraform-templates>.

This GitHub repository exists only as the home for the published container packages and is **not actively maintained**.
