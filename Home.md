- [Setup & Environment](Setup-and-Environment)
# Phase 1: Setting up Environment:
To start with the project, I need a Local Machine:
## VS Code (for CPU/MPI work — my main editor):

- OS: Windows
- Editor: Visual Studio Code
- Python version: 3.x
- Virtual environment created: `hpc_env`

## Libraries Installed
| Library | Version | Purpose |
|---------|---------|---------|
| numpy | latest | Array and matrix operations |
| Pillow | latest | Image loading and saving |
| matplotlib | latest | Displaying images and graphs |

## Issues Faced
- pip upgrade warning appeared during installation
- Resolved by using the full path command provided by pip
- pip version does not affect the project functionality

## Status
Environment fully set up and verified

## Commands Run
- Created virtual environment: `python -m venv hpc_env`
- Activated environment: `hpc_env\Scripts\activate`
- Installed libraries:
    - `pip install numpy`
    - `pip install Pillow`
    - `pip install matplotlib`
- Verified installation: `python -c "import numpy, PIL, matplotlib; print('All good!')"`

