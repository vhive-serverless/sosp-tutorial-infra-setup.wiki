# vHive hands-on session

## Log into the node

```bash
ssh -L 9411:127.0.0.1:9411 -p <port> vhive@<node_IP>
```

Password is `vhive-sosp`, node and port can be retrieved from this site: https://vhive-serverless.github.io/sosp-tutorial-infra-setup/.

## Start the vHive server

### Setup the environment on the node

```bash
cd ~/vhive/
./setup_tool setup_node firecracker
```

**Note**: this step might result in errors in `device-mapper`, but it is safe to ignore them.

### Start containerd

Containerd will be used for infrastructure containers.

```bash
sudo screen -dmS containerd containerd; sleep 5;
sudo screen -r containerd # check the daemon's logs
```

### Start firecracker

Firecracker-containerd will be used for function containers.

```bash
sudo PATH=$PATH screen -dmS firecracker /usr/local/bin/firecracker-containerd --config /etc/firecracker-containerd/config.toml; sleep 5;
sudo screen -r firecracker-containerd # check the daemon's logs
```

### Run vHive-CRI

vHive CRI will be used for redirecting CRI requests to correct containerd instance (infrastructure will go through containerd, functions will go through firecracker-containerd).

```bash
sudo screen -dmS vhive ./vhive; sleep 5;
sudo screen -r vhive # check the daemon's logs
```

Check that all three daemons are running:
```
sudo screen -ls # check that containerd, firecracker-containerd and vhive are running
```
Sample output:
![image](https://github.com/vhive-serverless/sosp-tutorial-infra-setup/assets/15651770/1fbd9ae7-f855-40f7-8761-80a55358c63a)


### Create knative-on-kubernetes cluster

Create the k8s cluster with single node and install knative on top of it.

```bash
./setup_tool create_one_node_cluster firecracker
```

### Check that the cluster is running

```bash
kubectl get pods -A
```

After some time cluster should create all pods. The correct final result should consist of following pods in namespaces:

* istio-system: 3 running
* knative-eventing: 7 running
* knative-serving: 8 running, 1 completed
* kube-system: 9 running
* metallb-system: 2 running
* registry: 2 running

## Run the examples

### Single hello world function

This command will deploy a single function (hello world).

```bash
./examples/deployer/deployer -jsonFile ~/singleFunction.json -endpointsFile ~/singleEndpoint.json
kn service list # see the deployed service
```

The resulting services should contain single service named helloworld-0. Invoke this function for 10 seconds with 1 request per second:

```bash
./examples/invoker/invoker -rps 1 -time 10 -endpointsFile ~/singleEndpoint.json -latf singleFunction
```

It can be that you don't get the same amount of issued and completed requests. This is due to time outs when having cold starts. In this case rerun the invoker.

### Multi function example

These commands will deploy several functions (3 hello worlds and 1 AES encryption) and invoke all them with total of 4 requests per second for 10 seconds. It will reuse the already deployed hello world function from previous section.

```bash
./examples/deployer/deployer -jsonFile ~/twoFunctions.json -endpointsFile ~/multipleEndpoints.json
kn service list # see the deployed services
./examples/invoker/invoker -rps 4 -time 10 -endpointsFile ~/multipleEndpoints.json -latf multipleFunctions
```

The service list should show four services, helloworld-0, helloworld-1, helloworld-2 and payes-0.

## Snapshotting example

### Enable snapshotting

Snapshots will change the cold start behavior: new VMs will be brought up from snapshots instead of being created from image.

```bash
export GITHUB_VHIVE_ARGS=”[-snapshots]”
./setup_tool start_onenode_vhive_cluster firecracker
```

### Redeploy and invoke multi function example

```bash
./examples/deployer/deployer -jsonFile ~/twoFunctions.json -endpointsFile ~/multipleEndpoints.json
kn service list # see the deployed services
./examples/invoker/invoker -rps 4 -time 10 -endpointsFile ~/multipleEndpoints.json -latf multipleFunctionsSnapshots
```

## Clean up

```bash
~/vhive/scripts/github_runner/clean_cri_runner.sh
```

**Note**: this step might result in errors in `device-mapper` and `stargz-snapshotter`, but it is safe to ignore them.

## Zipkin tracing example

### Setup the container-based vHive cluster

```bash
./setup_tool setup_node stock-only
sudo screen -dmS containerd containerd; sleep 5;
./setup_tool create_one_node_cluster stock-only
./setup_tool setup_zipkin
screen -dmS zipkin istioctl dashboard zipkin
```

Wait for pods to get ready:

```bash
kubectl get pods -A
```

**Note**: default-domain pods might fail several times, but in the end, there should be one that completed.

After that, Zipkin UI will be available from your browser at `localhost:9411`

### Deploy video analytics example

Setup the credentials:

```bash
export AWS_ACCESS_KEY_ID=<YOUR_KEY>
export AWS_ACCESS_KEY=$AWS_ACCESS_KEY_ID
export AWS_SECRET_ACCESS_KEY=<YOUR_SECRET>
export AWS_SECRET_KEY=$AWS_SECRET_ACCESS_KEY
export AWS_DEFAULT_REGION=us-west-1
export ENABLE_TRACING=”true”
```

Create unique S3 bucket name (change `FirstName` and `LastName` for your name):

```bash
export BUCKET_NAME=`echo "FirstName LastName $(date)" | md5sum | awk '{print $1}'`
echo BUCKET_NAME=$BUCKET_NAME
```

Create S3 bucket for intermediate storage of frames. If the command fails due to name conflict, try generating the name again.

```bash
aws s3api create-bucket --bucket $BUCKET_NAME --create-bucket-configuration LocationConstraint=us-west-1
```

This example consists of stream, decode and recognition functions. The stream function reads a video file from S3 bucket and sends it to the decode function. The decode function decodes the video and sends single frame from it to recognition function. The recognition function recognizes objects on the frame and returns result back to caller (decoder and eventually stream function). The stream function then returns to the client.

Deploy the functions:

```bash
~/vSwarm/tools/kn_deploy.sh ~/vSwarm/benchmarks/video-analytics/yamls/knative/s3_single/*
```

Check that the services are running:

```bash
kn service list
```

### Invoke the video analytics example

```bash
~/vSwarm/tools/test-client/test-client -addr <HOSTNAME>:80
```

`HOSTNAME` here is URL of streaming service got from previous command without `http://` prefix.

### Clean up the video analytics example

```bash
kn service delete --all
```

### Deploy the second video analytics example

This time the workflow is almost the same as in previous one, but the decoder sends not one frame to recognition but six of them.

```bash
~/vSwarm/tools/kn_deploy.sh ~/vSwarm/benchmarks/video-analytics/yamls/knative/s3/*
```

Check that the services are running:

```bash
kn service list
```

### Invoke the second video analytics example

```bash
~/vSwarm/tools/test-client/test-client -addr <HOSTNAME>:80
```