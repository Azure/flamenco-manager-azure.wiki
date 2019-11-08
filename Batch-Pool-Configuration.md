Once Flamenco Manager has been deployed, it's possible to create more Batch Pools by editing `flamenco_manager_azure.yaml` and redacting the following section from the file:

```
batch:
  accountID: <do not edit>
  poolID: <poolID>
  vmSize: <vmSize>
  targetDedicatedNodes: 0
  targetLowPriorityNodes: 0
```

After that, by running `./flamenco-manager-azure` it will be possible to create a new Batch Pool.