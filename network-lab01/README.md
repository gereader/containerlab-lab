# Network Lab - Containerlab + NetBox

Lab files for the containerlab and NetBox setup described in my blog post.

[Find the full blog post](https://blog.gereader.xyz/)

## Files

- `topology/lab01.yml` - Containerlab topology definition
- `topology/rt1.cfg` - Nokia SR Linux configuration for router 1
- `topology/rt2.cfg` - Nokia SR Linux configuration for router 2

## Usage

Deploy the lab:
```bash
sudo containerlab deploy -t topology/lab01.yml
```

Test connectivity:
```bash
ssh admin@clab-lab01-rt1
ping 10.0.0.1 network-instance default
```

Clean up:
```bash
sudo containerlab destroy -t topology/lab01.yml
```

## Requirements

- OrbStack with Ubuntu environment
- Containerlab installed
- Docker running