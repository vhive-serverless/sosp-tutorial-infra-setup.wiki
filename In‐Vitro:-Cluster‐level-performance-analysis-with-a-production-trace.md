## Background notes on usage of `screen` and `tmux`

screen and tmux commands let you create detachable terminals which will make running and managing background processes easier. Also they simplify reconnections to remote nodes.

### `screen`

`screen` command is used throughout the tutorial for launching the commands that should be running in background (containerd, vHive, etc).

Here's short cheatsheet of useful commands:

```bash
screen -S <screen_name>             # creates and attaches to terminalwith <screen_name>, use "Cntr-A + d" to detach from it without closing
screen -dmS <screen_name> <command> # creates new terminal with <screen_name> and runs <command> in the background (without attaching to it)
screen -r <screen_name>             # attach to terminal with the name <screen_name>
screen -ls                          # lists all created terminals

# ctrl+a d to detach from a screen session
```

**Note:** In the tutorial screen is commonly used with `sudo` rights. In that case, any manipulation with these terminals needs to be done with preceding `sudo` (e.g. use `sudo screen -ls` to list all the terminal sessions created by `sudo screen -dmS ...`)

### `tmux`

`tmux` is similar to `screen` in terms of what it can do, but more user-friendly.

Short cheatsheet of important commands:

```bash
tmux new-session -s <session_name>              # creates and attaches to a session <session_name>, use "Cntr-B + d" to detach from it without closing
tmux new-session -s <session_name> -d <command> # creates new session with <session_name> and runs <command> in the background (without attaching to it)
tmux attach -t <session_name>                   # attach to terminal with the name <session_name>
tmux list-sessions                              # lists all created sessions

# ctrl+b d to detach from a tmux session
```

## Log into the node

```bash
ssh -p <port> vhive@<node_IP>
```

Password will be given during the session, node and port can be retrieved from this site: https://vhive-serverless.github.io/sosp-tutorial-infra-setup/.

It is recommended to use `tmux` for remote session to make it easier in case you need assistance or there are problems with the connection.

## **InVitro Workflow**

### 1. Profile Functions
```bash
cd ~/vSwarm/tools/profiler
python3 main.py profile -config config.simple.json
cat profile.json  # View results
```

### 2. Map Azure Traces
```bash
cd ~/invitro/tools/mapper
python3 mapper.py \
  -t ../data/traces/example \
  -p ~/vSwarm/tools/profiler/profile.json
cat mapper_output.json
```

### 3. Replay Trace
```bash
cd ~/invitro
go run cmd/loader.go --config cmd/config_knative_trace.json
```