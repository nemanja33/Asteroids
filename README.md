# Asteroids

The classic arcade game in Python and pygame. It started as a
[Boot.dev](https://www.boot.dev) course project and grew a few extras.

## Run it

```bash
python3 -m venv my-venv
source my-venv/bin/activate
pip install -r requirements.txt
python3 main.py
```

Run it from the project folder.

## Controls

| Key | Action |
| --- | --- |
| W / S | Move forward / back |
| A / D | Turn |
| Shift (with W) | Accelerate |
| Space | Shoot |
| E | Drop a bomb |

## Features

- Asteroids split into smaller ones when shot
- Double shot above 100 points, triple shot above 300
- Bombs: three at most, one comes back every 10 seconds
- Shield and speed boost pickups
- The ship wraps around the screen edges
