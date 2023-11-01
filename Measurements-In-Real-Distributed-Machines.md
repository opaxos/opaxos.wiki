# Preliminary

Environments and Requirements:
- Architecture: AMD 64bit
- OS: Linux

We run all of our measurements in the `m510` machines, in CloudLab. We need 5 machines for the consensus instance, and 1 machine for all the clients. By default, we allocate 4 cores (each with 2 threads) in each machine for the consensus instance.

The structure of the working directory can be seen below.
```
bin
|-- scripts/            -> where all the scripts to run the experiments and generate the plots located
|-- results/            -> where all the raw results from running the experiments
|-- config_template/    -> contains several config template for the experiments
|-- variables.sh        -> places to edit variables used for the measurements
|-- ...
```

Preparation
1. Update the machines' address and ssh information in `variables.sh`, see the example below. `MACHINES` is the public host address used for `ssh` in the measurement script, and `HOSTS` is the corresponding IP address used by the consensus instance. Thus, the size of `MACHINES[]` and `HOSTS[]` must be the same; in the example below the IP address of `ms1319.utah.cloudlab.us` is `10.10.1.1`, that is a private IP address automatically assigned in CloudLab when we use the `small-lan` profile. Then, list the machines that will be used as server and client in the `SERVER_MACHINES[]` and `CLIENT_MACHINES[]` variables, respectively. Note that the index of `MACHINES[]` starts from 0.
```
# filename: variables.sh

SSH_KEY_LOC="/users/fadhil/.ssh/id_rsa"
SSH_USERNAME="fadhil"
MACHINES=(
    "ms1319.utah.cloudlab.us"
    "ms1343.utah.cloudlab.us"
    "ms1322.utah.cloudlab.us"
    "ms1309.utah.cloudlab.us"
    "ms1304.utah.cloudlab.us"
    "ms1340.utah.cloudlab.us"
    "ms1315.utah.cloudlab.us"
    "ms1306.utah.cloudlab.us"
)
HOSTS=(
    "10.10.1.1"                   # the IP address of "pc19.cloudlab.umass.edu"
    "10.10.1.2"
    "10.10.1.3"
    "10.10.1.4"
    "10.10.1.5"
    "10.10.1.6"
)
SERVER_MACHINES=(0 1 2 3 4)      # use 10.10.1.1, 10.10.1.2, 10.10.1.3, 10.10.1.4, and 10.10.1.5 as server machines
CLIENT_MACHINES=(5)              # use 10.10.1.6 as a client machine
```
2. Go to `scripts` directory, then prepare all the machines using `./init_machines.sh`. The script will do the following:
   - Install the necessary programs: `cpuset`, `tc`.
   - Download and install Go 1.19 for amd64 architecture
   - Clone the OPaxos' source code from Github to `/usr/local/griya/`.
   - Compile OPaxos' code (using `./build.sh`) and places the binary at `/usr/local/griya/bin`

## Emulate Wide Area Network

1. Fill the bandwidth (rate limit) and delay in `variables.sh`. The `INTERFACE_NAME` is the network interface name where we install the rate limiter and inject the latency, we assume all machines have the same interface name.

- Set the network interface name where later we will install the rate limiter and inject the latency. Here, we assume we assume all machines in `MACHINES[]` have the same network interface name. You can check the appropriate interface name with `ifconfig`.
```
INTERFACE_NAME="eno1d1"
```
- Set the injected latency (delay). Assuming the same machines as in the previous `variables.sh` file, the variables below add 0.1ms delay for traffic from machine-1 (10.10.1.2) to machine-2 (10.10.1.3), and add 50.7ms delay from machine-1 (10.10.1.2) to machine-4 (10.10.1.5). Remember that we are starting the machine index from 0!
```
INJECTED_LATENCY_1_2="0.1ms"
INJECTED_LATENCY_1_4="50.7ms"
```
- Set the rate limiter (bandwidth). The variable below set the bandwidth for traffic from machine-1 (10.10.1.2) to machine-4 (10.10.1.5).
```
BW_1_4=500                                      # the bandwidth rate limit unit is mbps (not mib/s)
```

2. Install the rate limit and the injected delay.
```
./init_networks.sh
```
> to reset the emulated rate and delay, run `./init_networks.sh reset`.


# Running the Measurements
## A. Secret-Sharing Latency with Various Sizes
1. Go into one of the machine used for the consensus instance using `ssh`. For example:
```
ssh -i <ssh_key_location> <cloudlab_username>@pc19.cloudlab.umass.edu
```

2. Clone the secret-sharing library used in the prototype.
```
git clone https://github.com/fadhilkurnia/shamir.git && cd shamir
```

3. Run the measurement, this may take minutes to finish. Here we use `-cpu 8` to only use 4 physical cores where each core has 2 threads. For each size, the script will do 50 repetitions and record the mean latency in ms, also the standard deviation.
```
go test -run TestPrivacyPreservingEncoding -timeout 99999s
```

4. See the collected data in `data/proc_time_randomizer.cvs`, which should look like the output below. Then move the result file into your local machine.
```
algo,size(bytes),avg_proc_time(ms),std_err(ms),std_dev(ms)
shamir,10,0.0034,0.0002,0.01
shamir,20,0.0033,0.0002,0.01
...
shamir,30,0.0037,0.0001,0.01
shamir,230,0.0042,0.0001,0.01
shamir,240,0.0061,0.0002,0.01
...
```
4. Make a graph from the raw data with the provided python script. The result is named `ss_latency.png`.
```
cd data
python3 gen_plot.py
```

## C. Latency Overhead with Leader
1. Make sure all the machines are prepared.
2. Go to `scripts` directory.
3. Run the measurement with `./run_lat_eval.sh`. The results will be located in the `results/<current_time>_latency` directory.
4. Plot the graph with `python3 gen_lat_plot.py -l results/<current_time>_latency`.
5. Access the graph in `results/<current_time>_latency`, the file name is `latency.png`.

## D. Latency Overhead under Bandwidth Bottleneck
In the CloudLab, there are 2 network interfaces: `control network` and `experimental network`. The control network is a 1Gbps ethernet card, we use that control network to emulate a bandwidth bottlenecked deployment. To use the control network for the inter-node communication, change the `HOSTS` field in the `variables.sh` file into the machine's address as in the `MACHINES` field.

```
...
MACHINES=(
    "pc19.cloudlab.umass.edu"
    "pc06.cloudlab.umass.edu"
    "pc14.cloudlab.umass.edu"
    "pc15.cloudlab.umass.edu"
    "pc18.cloudlab.umass.edu"
)
HOSTS=(
    "pc19.cloudlab.umass.edu"
    "pc06.cloudlab.umass.edu"
    "pc14.cloudlab.umass.edu"
    "pc15.cloudlab.umass.edu"
    "pc18.cloudlab.umass.edu"
)
...
```

1. Make sure all the machines are prepared, and the `HOSTS` is already changed to the control network.
2. Go to `scripts` directory.
3. Run the measurement with `./run_lat_eval.sh`. The results will be located in the `results/<current_time>_latency` directory.
4. Plot the graph with `python3 gen_lat_plot.py -l results/<current_time>_latency`.
5. Access the graph in `results/<current_time>_latency`, the file name is `latency.png`.

## F. Capacity Overhead
For this capacity overhead measurement, change back the `HOSTS` field as what we described at the beginning of this document.
1. Make sure all the machines are prepared.
2. Go to `scripts` directory.
3. Run the measurement with `./run_cap_eval.sh`. The results will be located in the `results/<current_time>_capacity` directory.
4. Plot the graph with `python3 gen_cap_plot.py results/<current_time>_capacity`.
5. Access the graph.

Measuring secret-sharing capacity:
```
> cd opaxos/
> cset shield -e go -- test -test.run TestShamirWorkerThroughput -test.v
> cset shield -e go -- test -test.run TestSSMSWorkerThroughput -test.v
```

## G. Capacity Overhead under Bandwidth Bottleneck
This experiment is similar as the experiment in F, but here we use `./run_cap_bigval_eval.sh` script and we need to change `VAL_SIZE_BYTE` variable in the script.

1. Measuring with 1KB value:
     1. Change the value size: `VAL_SIZE_BYTE=1000`.
     2. Run the measurement with `./run_cap_bigval_eval.sh`, the result will be located in `results/<current_time>_capacity`.

2. Measuring with 5KB value
     1. Change the value size: `VAL_SIZE_BYTE=5000`.
     2. Run the measurement with `./run_cap_bigval_eval.sh`, the result will be located in `results/<current_time>_capacity`.

3. Measuring with 10KB value
    1. Change the value size: `VAL_SIZE_BYTE=10000`.
    2. Run the measurement with `./run_cap_bigval_eval.sh`, the result will be located in `results/<current_time>_capacity`.

4. Measuring with 25KB value
    1. Change the value size: `VAL_SIZE_BYTE=25000`.
    2. Run the measurement with `./run_cap_bigval_eval.sh`, the result will be located in `results/<current_time>_capacity`.

Finally, we combine all the results and generate the graph.

## H. Performance with Different Quorum Size
```
./run_quorum_eval.sh
python gen_quorum_plot.py
```

