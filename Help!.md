Disclaimer This is a living document, we're working on improving it, it may have a few errors still. It's meant as a best effort to provide a quick guide snopers (service node operators) can use to get a better understanding of snode operation to reduce confusion and misconfiguration

# How can I tell if everything is working?

Use lokid's status command to check on the status

### Launcher version
in `loki-launcher client` run `status`

### Debs version
run `lokid status` in your shell

### What to look for
(notice this scrolls horizontally to the right, so be sure to see the end of the 2nd line here)
```
Height: 511452/511452 (100.0%), net hash 18.75 MH/s, v7.1.3(net v15), up to date, 9(out)+10(in) connections, uptime 1d 1h 10m 25s
SN: 1f7a9a4e7d0042dded66adc7a6f8cf0f84acf398d1a61fba46b2efb920712c47 active, proof: 7.7 minutes ago, last pings: 21sec (storage), 2.6min (lokinet)
```
You want to make sure last pings of storage and lokinet are under 10 minutes.

### Debs version
Try restarting your loki-node service:
`systemctl restart loki-node`

### Launcher version
If something is amiss make sure `loki-launcher status` looks good

```
Running status
replacing disk config with running config
Last blockchain (re)start: 2020-04-06T01:19:52.473Z
Last network    (re)start: 2020-04-06T01:19:56.233Z
Last storage    (re)start: 2020-04-07T06:06:01.521Z
┌────────────────┬──────────────────────────────┐
│    (index)     │            Values            │
├────────────────┼──────────────────────────────┤
│    launcher    │      'running as 64070'      │
│   blockchain   │      'running as 64086'      │
│    lokiKey     │     'found at data/key'      │
│    network     │      'running as 64128'      │
│ storageServer  │      'running as 25707'      │
│ blockchain_rpc │ 'running on 127.0.0.1:22023' │
│  storage_rpc   │  'running on 0.0.0.0:22021'  │
│  socketWorks   │        'running at .'        │
└────────────────┴──────────────────────────────┘
```
You want to make sure, you have blockchain, storage and network all running. And that blockchain_rpc and storage_rpc are running. If something is not running, I recommended restarting the launcher.

#### restart using systemd
`sudo systemctl restart lokid`

#### restart non-systemd
`loki-launcher stop` wait for it to stop
`loki-launcher start` wait for it to start

# Why did I get decommissioned

Usually one of the following:
- Your loki-storage did not ping
- Your lokinet did not ping
- Your lokid did not submit an uptime proof within around 2 hours
- Your lokid is not on the correct chain

You can use lokiblocks.com, explorer.loki.aussie-pools.com and/or loki.imaginary.stream to current network height. We recommend checking at least two of these, as they can get off track too.

After you remedy the above problem.
You have to wait a varying amount of time for the network to
1. Submit your uptime proof. In the lokid log or launcher's client mode, you want to look for:

`2020-04-14 09:22:34.406 I Submitted uptime-proof for Service Node (yours): <1f7a9a4e7d0042dded66adc7a6f8cf0f84acf398d1a61fba46b2efb920712c47>`

2. Receive your uptime proof back. In the lokid log or launcher's client mode, you want to look for:

`2020-04-14 09:22:34.518 I Received uptime-proof confirmation back from network for Service Node (yours): <1f7a9a4e7d0042dded66adc7a6f8cf0f84acf398d1a61fba46b2efb920712c47>`

3. Be re-tested by the "obligations quorum"

The "obligations quorum" is 10 random nodes which tests another 50 nodes (including rejoining nodes) each block. To be tested by the "obligations quorum" should not be longer than 20 blocks. They're responsible for both deregistering/decommissioning plus recommissioning (which is why there can be a delay even after you start sending proofs again). The test is from all funded SNs, whether currently active or not.  Active ones can go to decomm or dereg; decommed ones can go to active or dereg.

# Why did I get deregistered
You either
- had no "uptime credits"
- were decomissioned ran out of "uptime credits"

Also see https://docs.loki.network/ServiceNodes/DeregistrationRules/

# How do I get "uptime credits"
Just keep your snode happy and heath and credits will build over time

Also see https://docs.loki.network/ServiceNodes/DeregistrationRules/

# What ports do I need to have open?

- 22020 storage lmq TCP (added 7.x)
- 22021 storage https TCP (added 4.x)
- 22023 blockchain rpc TCP 
- 22025 blockchain quorum TCP (added 6.x)
- 1090 lokinet service UDP (added 6.x)

Please note that the old storage http port in the launcher was 23023 and was changed to 22021 in 1.0.5 to match the debs.

# Is your node on this list?
```
0c66842a5fb034c4679448e6e64fcf3ff60500422dca4db6b778934f60f2481c
5610318b4567381ef4bed4c821ebe45906648eb1820cd0284328e0dfa41d22b7
7b333770e01fed6224d6784a681e4b5cbec950f0f974fdad36d679a28061b850

a70f3eaf9778effeb9b2c30e5672392c1eae14faa5ed6a39e926c4d9bf5aed8f
ea7c8448c6d8ec8359766f9f0a7dafedf83885605f216cfc6df78a7bc91e6ae3
f82551b9a3875ed852c453e19a60252502d951e86dcdc4c6acb099ea5925f0fc
b4c60c397c156ef823409bb69a49ffeedb5bd8c8e9b4c36b63b2fed1b9efc7b5
62ec28bb1b5de06d6f48f1aaa3b23b9762c2ed79ac8423b1bba37e25539bb74e
ac548aa80d9c009ea76e11fcea6b7154fcc51005ecf68539e087ffde15659d18
088e6b8cfd6d4f5bfd24e91f8a663b871515611faecb089e95cccf3f52784a03
ea849c49734bec070ad4db12e824d74ca23042e5d68c627b9b98b2d3343a25e2

2743ac918345a7f53e1ce1a8203f81b99179f1ed9865c22e2b5726a7f07d4509
adf124230779fbd6c3125f3f276c190a35570f02c5fd0b1c25b1a4e7b82522ed
28a706b99d5605a4026a94bce026ea25ff8e89c573b6680e0caad928fb9f5e1c
```
These nodes are misconfigured, please contact us how on to resolve.


# How do I move a service node?
WIP
## launcher version
`loki-launcher export`
`loki-launcher import FILENAME`

alt
```
~/.loki/key
~/.loki/key_ed25519
~/.loki/storage/storage.db
~/.loki/storage/*.pem?
~/.loki/network/encryption.private
~/.loki/network/transport.private
```

## deb version
required files from your data-directory in /var/lib/loki 
```
key
key_ed25519
storage/storage.db
storage/*.pem?
```
and /var/lib/lokinet
```
encryption.private
transport.private
```

# I got decommissioned even though the network received my uptime-proof
This likely means you failed external testing by the "obligations quorum". You need make sure all the latest storage server, lokinet lokid required ports are open and not firewalled on your public IP address (and port forwarded if NAT'd). 