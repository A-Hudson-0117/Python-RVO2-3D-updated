# RVO2-3D Python Wrapper (Merged)

This project merges the upstream **RVO2-3D** C++ library with the original **Python-RVO2-3D** wrapper repository to produce an up-to-date Python package that:

- builds the latest native **RVO2-3D** C++ code from source, and  
- exposes it through a Python interface adapted from the original wrapper.

The upstream C++ library adds and maintains the Optimal Reciprocal Collision Avoidance (ORCA) algorithm for three dimensions. This wrapper lets Python code interact with that simulation directly but was last updated 9 years ago.

**Upstream C++ source repo:**  
[https://github.com/snape/RVO2-3D](https://github.com/snape/RVO2-3D) — the official RVO2-3D C++ library for 3D reciprocal collision avoidance.

**Original Python wrapper repo:**  
[https://github.com/mtreml/Python-RVO2-3D](https://github.com/mtreml/Python-RVO2-3D) — the original Python bindings and interface for RVO2-3D, adapted here to match the updated API.

---

## Project Structure

- `src/` — C++ backend source files (based on upstream RVO2-3D)
- `src/rvo2_3d.pyx` — Cython bindings for the Python interface
- `setup.py` / `pyproject.toml` — Python package build metadata
- Stub headers (e.g., `Export.h`) added to satisfy upstream macros/ (is a dirty solution)

---

## 🧪 As a uv project (primarily for testing / examples)

### Build and install the system locally

``` bash
uv run setup.py build
uv run setup.py install
```

These commands build the C++ sources and install the Python extension into your active uv environment.

### Clean build artifacts
``` bash
rm -rf <repo_path>/build
```

This removes the build directory so you can restart a clean build.

### Run an example script
``` bash
uv run example.py
```

Use this to run test scripts and verify that your build and install succeeded.

---

## 📦 Build a wheel (for use in other projects)

To build an isolated wheel that can be deployed into other uv projects:
``` bash
uv build --wheel
```

This command produces a wheel file in the dist/ folder, which you can then copy it around and install it into other virtual environments with:

``` bash
uv pip install dist/<wheel_filename>.whl
```

## Tips

Isolated environment: Always use a clean uv virtual environment to avoid contaminating your system Python.

Rebuild after changes: If you modify C++ or Cython code, clean build/ and rebuild to ensure changes take effect.

Versioning: Update setup.py version metadata before building wheels to track releases or internal versions.

Example scripts: Include example scripts showing basic usage (import rvo2_3d) so it’s easy to verify installs.

## Background

This project leverages the best of both upstream repositories: the fully featured RVO2-3D simulation backend and the existing Python binding interface. It adapts the Cython interface to match upstream changes in the RVO2-3D API, and supports isolated builds via uv, enabling clean testing and reuse in independent Python projects.