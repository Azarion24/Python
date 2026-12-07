# CarProject - Car simulator

College project: a vehicle model in Python exposed through a Flask REST API (`/forward`, `/backward`, `/turn`, `/stop`) and controlled from a LabVIEW user interface.
## Contents
- [Installation](#installation)
- [Quick start](#quick-start)
- [FAQ](#faq)
## Installation
1. Create a virtual environment
    ```bash
    python -m venv .venv
    ```
2. Activate the virtual environment
    ```bash
    .\.venv\Scripts\activate 
    ```
3. Packages
- [Flask](https://flask.palletsprojects.com/en/3.0.x/)
4. Install packages
    ``` bash
    pip install -r requirements.txt 
    ```
5. LabVIEW part
Code is written in LabVIEW 2024 Q1 32bit <br>
The REST library is required:
* JKI HTTP REST Client by JKI
    ```bash
    https://www.vipm.io/package/jki_lib_rest_client/?utm_source=vipm_desktop
    ```

## Quick start
* Run the Python part
    ```bash
    python main.py
    ```
* Run the LabVIEW UI
    ```bash
    run ./UI/main.vi
    ```

## FAQ
1. If activating the virtual environment fails in PowerShell:
```bash
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```