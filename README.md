# Hotel Management System

A Python desktop application for managing hotel rooms, reservations, guests, and
services. This project was developed for the Computer Programming II course at
the Faculty of Engineering of the University of Porto (FEUP).

## Requirements

- Python 3
- A Python installation with Tkinter support. Check it before creating the
  virtual environment:

  ```sh
  python3 -m tkinter
  ```

  If this fails with an `_tkinter` error, install or select a Python build with
  Tcl/Tk support. Tkinter is part of the Python installation and cannot be
  added with `pip`. For Homebrew Python 3.15 on macOS, install its matching Tk
  support with:

  ```sh
  brew install python-tk@3.15
  ```

  Then rerun the check and create the virtual environment using that
  interpreter.
- The following Python packages, installed in a virtual environment:

  ```sh
  python3 -m venv .venv
  ```

  Activate the environment:

  ```sh
  # macOS / Linux
  source .venv/bin/activate

  # Windows PowerShell
  .venv\Scripts\Activate.ps1
  ```

  Then install the packages:

  ```sh
  python3 -m pip install bcrypt Pillow matplotlib pandas tkcalendar
  ```

## Run

After activating the virtual environment, start the application from the
project directory:

```sh
python3 main.py
```

The application reads and writes its CSV data in the `data/` directory, so run
it from the project directory.

### Acknowledgements

Special thanks to [@leonordvieira-glitch](https://github.com/leonordvieira-glitch) for creating the graphics.
