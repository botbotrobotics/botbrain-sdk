# BotBrain SDK for Python

Command your BotBrain robots from your own software: send a robot to a place,
follow a route, run a mission published in the BotBrain app, take a photo,
speak, and react to what happens on the robot.

Supported robots: Unitree Go2, Go2-W and G1 with BotBrain.

## Download

Each version is a release of this repository (see **Releases**). Every release
has:

| File | What |
|---|---|
| `botbrain-<version>-py3-none-any.whl` | The SDK |
| `BotBrain_SDK_<version>.pdf` | The documentation |

## Requirements

- Python 3.10 or newer, on Linux, macOS or Windows
- Your company's BotBrain account (the e-mail and password of the BotBrain app)
- The robot's serial number, with the robot turned on and online

## Install

```bash
python3 -m venv botbrain-env
source botbrain-env/bin/activate          # Windows: botbrain-env\Scripts\activate
pip install botbrain-0.1.2-py3-none-any.whl
```

## First test

Nothing moves: it only reads the robot.

```bash
export BOTBRAIN_EMAIL="ops@yourcompany.com"
export BOTBRAIN_PASSWORD="..."
```

```python
from botbrain import Robot
with Robot("BB-0042", name="First test") as robot:
    print("Model:", robot.model)
    print("Battery:", robot.status().battery, "%")
    print("Loaded map:", robot.current_map())
```

Replace `BB-0042` with your robot's serial. Control, movement, postures,
remote stop and errors are in the PDF documentation.

## Safety

- Keep a responsible person on site while the robot moves. The remote stop
  depends on the network and does not replace the robot's physical emergency
  stop.
- The password opens your whole company account: never put it in a file that
  goes to version control, e-mail or chat.

© 2026 BotBot Robotics
