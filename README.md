# python-builder-image

A container image used for building Python projects. This image provides a standardized environment for building Python applications with support for dependency management, wheel building, and system package installation via bindep.

## Overview

The `python-builder-image` is a multi-stage Docker image designed to:
- Build Python wheels from source projects
- Manage Python dependencies via `requirements.txt` and `build-requirements.txt`
- Install system-level dependencies using `bindep`
- Create reproducible Python builds

## Base Image

This image is based on:
- **Base Image**: `vikaschenny/python-base-image:amazonlinux2023`
- **Python Version**: Python 3.9 (as provided by the base image)
- **OS**: Amazon Linux 2023

## Features

- **Wheel Building**: Automatically builds Python wheels from `setup.py` projects
- **Dependency Management**: Installs Python dependencies from `requirements.txt` and `build-requirements.txt`
- **System Dependencies**: Supports `bindep.txt` for system-level package dependencies
- **Extras Support**: Handles Python package extras defined in `setup.cfg`
- **Wheel Caching**: Caches built wheels for faster subsequent builds

## Included Tools

The image includes the following scripts:

- **`assemble`**: Main build script that processes bindep dependencies, builds wheels, and installs Python packages
- **`get-extras-packages`**: Extracts and processes Python package extras from `setup.cfg`
- **`install-from-bindep`**: Installs system packages and Python wheels from the build output

## Requirements Files

The image expects the following files in your project:

- **`requirements.txt`**: Python runtime dependencies (installed in the final image)
- **`build-requirements.txt`**: Python build-time dependencies (installed during build only)
- **`constraints.txt`**: Optional version constraints for Python packages
- **`bindep.txt`**: Optional system-level package dependencies (see [bindep documentation](https://github.com/ansible/bindep))

## Building the Image

To build the `python-builder-image`:

```bash
docker build -f Containerfile -t python-builder-image:latest .
```

Or using Podman:

```bash
podman build -f Containerfile -t python-builder-image:latest .
```

## Using the Image

### Basic Usage

Create a `Containerfile` (or `Dockerfile`) in your Python project:

```dockerfile
ARG PYTHON_BUILDER_IMAGE=python-builder-image:latest

FROM $PYTHON_BUILDER_IMAGE

COPY . /tmp/src
RUN assemble
```

### With Custom Base Image

You can override the base image using build arguments:

```dockerfile
ARG PYTHON_BUILDER_IMAGE=your-registry/python-builder-image:latest

FROM $PYTHON_BUILDER_IMAGE

COPY . /tmp/src
RUN assemble
```

### Project Structure

Your Python project should have:

```
your-project/
├── setup.py              # Python package setup file
├── requirements.txt       # Runtime dependencies
├── build-requirements.txt # Build-time dependencies (optional)
├── bindep.txt            # System dependencies (optional)
└── Containerfile         # Your build file
```

### Example: Building a Python Application

1. **Create your project structure**:

```bash
mkdir my-python-app
cd my-python-app
```

2. **Create `requirements.txt`**:
```
requests>=2.28.0
flask>=2.0.0
```

3. **Create `build-requirements.txt`** (optional):
```
setuptools>=65.0.0
wheel
```

4. **Create `bindep.txt`** (optional, for system packages):
```
gcc [platform:rpm]
python3-devel [platform:rpm]
```

5. **Create `Containerfile`**:
```dockerfile
ARG PYTHON_BUILDER_IMAGE=python-builder-image:latest

FROM $PYTHON_BUILDER_IMAGE

COPY . /tmp/src
RUN assemble
```

6. **Build your application**:
```bash
docker build -f Containerfile -t my-python-app:latest .
```

## How It Works

1. **Build Stage**: The image copies your source code and requirements files
2. **Dependency Resolution**: Installs build requirements and runtime requirements
3. **Wheel Building**: If `setup.py` exists, builds source distribution and wheel
4. **Wheel Caching**: Caches all wheels in `/output/wheels/` for reuse
5. **Bindep Processing**: Extracts system package requirements from `bindep.txt`
6. **Output**: Creates artifacts in `/output/` directory:
   - `/output/wheels/` - Built Python wheels
   - `/output/bindep/` - System package lists
   - `/output/requirements.txt` - Copied requirements file
   - `/output/install-from-bindep` - Installation script

## Environment Variables

- `PKGMGR`: Override package manager (defaults to `dnf` or `microdnf`)
- `PKGMGR_OPTS`: Additional options for package manager
- `PIP_OPTS`: Additional options for pip commands
- `ZUUL_SIBLINGS`: Comma-separated list of sibling projects to build

## License

Copyright (c) 2019 Red Hat, Inc.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

   http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or
implied.
See the License for the specific language governing permissions and
limitations under the License.

## See Also

- [bindep](https://github.com/ansible/bindep) - Tool for managing system dependencies
- [Python Packaging Guide](https://packaging.python.org/) - Python packaging documentation
- [Docker Documentation](https://docs.docker.com/) - Docker build documentation
