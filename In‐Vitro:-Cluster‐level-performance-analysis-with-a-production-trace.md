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