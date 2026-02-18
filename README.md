# Generic Kubernetes & DevOps Execution Environment (EE)

A high-performance Ansible Execution Environment built for **Oracle Linux Automation Manager**. This image is optimized for Kubernetes orchestration, cloud-native deployments, and general DevOps automation.

##  Included Toolset
* **Base:** Oracle Linux Automation Manager (OLAM) EE (OL9)
* **CLI Tools:** 
    - `kubectl`: For direct cluster manipulation and resource debugging.
    - `git`: For manifest cloning and version control tasks.
    - `curl/tar`: For dynamic tool fetching and artifact handling.
* **Ansible Collections:** 
    - `kubernetes.core`: Full K8s module support (k8s, k8s_info, etc.).
    - `cloud.common`: Base utilities for cloud providers.
    - `community.general`: Extended Linux/DevOps modules.
* **Python Stack:** `kubernetes`, `pyyaml`, `jsonpatch`.

##  Build & Push Process

1. **Build the Image:**
   ```bash
   ansible-builder build --tag k8s-devops-ee:latest -v 3

