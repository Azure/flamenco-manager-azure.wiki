Once Flamenco Manager has been deployed, it is possible to create more Batch Pools by editing `flamenco_manager_azure.yaml` updating the subfields:

```
batch:
  poolID: <poolID>
  vmSize: <vmSize>
  targetDedicatedNodes: 0
  targetLowPriorityNodes: 0
```

After that, running `./flamenco-manager-azure` will create a new Batch Pool.