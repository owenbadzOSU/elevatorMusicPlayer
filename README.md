# Elevator Music Player Microservice

A small ZeroMQ microservice that plays a bundled elevator-style jazz track on the machine it runs on. Any program that can send JSON over a ZeroMQ REQ socket can trigger playback.

## Requirements

- Python 3
- [pyzmq](https://pypi.org/project/pyzmq/)
- [playsound](https://pypi.org/project/playsound/)

```bash
pip install pyzmq playsound
```

> If `playsound` fails to install or play on your platform, try pinning `playsound==1.2.2`.

## Running the Service

Run from the repository root, since the audio path is relative:

```bash
python service.py
```

The service binds to `tcp://*:5557` and prints a message when it is ready. It runs until stopped (Ctrl+C).

## Communication Contract

The service uses a ZeroMQ **REQ/REP** pattern. The client connects with a `REQ` socket, sends one JSON request, and waits for one JSON reply. Each request must be followed by reading its reply before the next request is sent.

### Request

Send a JSON object with a `command` field:

| Field     | Type   | Description                              |
| --------- | ------ | ---------------------------------------- |
| `command` | string | `"play"` starts the music                |

```json
{ "command": "play" }
```

### Response

**Success**

```json
{ "status": true, "message": "Music started" }
```

**Failure** (unrecognized or missing `command`)

```json
{ "status": false, "message": "Unknown command" }
```

The reply is sent as soon as playback starts in a background thread, so the service stays responsive while the track plays.

## Example Client

```python
import zmq

context = zmq.Context()
socket = context.socket(zmq.REQ)
socket.connect("tcp://localhost:5557")

socket.send_json({"command": "play"})
response = socket.recv_json()
print(response)

socket.close()
context.term()
```

## Testing

With the service running in one terminal, run the included test client in another:

```bash
python test.py
```

It sends a `play` command and prints the response. You should hear the track begin on the machine running the service.

## Project Structure

```
elevatorMusicPlayer/
├── service.py   # The microservice
├── test.py      # Example client / test request
└── audio/
    └── ikoliks_aj-jazz-elevator-lounge-music-391978.mp3   # Track that gets played
```

## Notes

- The service uses port `5557`. To change it, edit the `bind` address in `service.py` and the `connect` address in your client.
- To use a different track, replace the file in `audio/` and update `SONG_PATH` in `service.py`.


## Author

Owen Badzinski
