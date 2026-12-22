# UAV Swarm Autonomy

**Anurag Shetye**
Robotics and Drones Laboratory, Ramrao Adik Institute of Technology, advised by Dr. Vishwesh Vyawahare

[Project page](https://anuragshetye.com/research/crazyflie-swarm)

Coordinating several small drones requires each one to hold itself steady, know where it is, and respond to the
others. The project, developed in the laboratory, implements and flight-tests established methods for all three on
Crazyflie 2.1 quadrotors with Lighthouse positioning. This repository holds the leader–follower system.

## Method

```
operator ─► HTTP ─► leader.py ─┬─► leader drone
                               └─► WebSocket ─► follower.py (one per drone) ─► offset ─► follower drone
```

1. **Leader.** `leader.py` flies the leader drone and runs a FastAPI server. The operator sends it takeoff, position
   and landing commands over HTTP.
2. **Broadcast.** Each command goes to every connected follower over a WebSocket.
3. **Followers.** `follower.py` flies one drone. It adds a fixed offset to the leader's commanded position and flies
   to the result, so the formation keeps its shape as the leader moves.

Before flight, each drone resets its Kalman filter and waits until its position estimate settles.

### Formation

| Name | x offset (m) | y offset (m) |
|---|---|---|
| `front_right` | +0.5 | +0.5 |
| `front_left` | -0.5 | +0.5 |
| `back_right` | +0.5 | -0.5 |
| `back_left` | -0.5 | -0.5 |

To add a position, write a function in `formation/__init__.py` that takes the leader's position and returns the
follower's.

### HTTP commands

| Endpoint | Method | Input | Action |
|---|---|---|---|
| `/takeoff` | POST | `height` in metres as a query parameter, default 1.0 | All drones take off |
| `/setpos` | POST | JSON body with `x`, `y` and `z` in metres | The leader moves and the followers keep their offsets |
| `/land` | POST | None | All drones land |
| `/shutdown` | POST | None | All drones land and the radio links close |

## Repository layout

```
uav-swarm-autonomy/
├── leader.py               leader drone and HTTP server
├── follower.py             one follower drone
├── formation/__init__.py   follower offsets
├── common/__init__.py      estimator reset and logging
└── requirements.txt
```

## Installation

Requirements: Python 3.11, Crazyflie 2.1 drones with a positioning system, and one Crazyradio per drone.

```bash
git clone https://github.com/orionop/uav-swarm-autonomy.git
cd uav-swarm-autonomy
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

## Running

Start the leader, then one follower per terminal, each with its own radio address and position name:

```bash
python leader.py radio://0/10/2M/E7E7E7E7E7
python follower.py radio://1/20/2M/E7E7E7E7E7 front_right
python follower.py radio://2/30/2M/E7E7E7E7E7 front_left
```

Add `--test-mode` to any of these commands to run it without a drone.

Send commands from another terminal:

```bash
curl -X POST "http://localhost:8000/takeoff?height=1.0"
curl -X POST http://localhost:8000/setpos -H "Content-Type: application/json" -d '{"x": 1, "y": 1, "z": 1}'
curl -X POST http://localhost:8000/land
curl -X POST http://localhost:8000/shutdown
```

## Licence

The code is released under the [MIT Licence](LICENSE).
