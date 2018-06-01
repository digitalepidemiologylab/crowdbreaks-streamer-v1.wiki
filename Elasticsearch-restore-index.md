# Setting up privileges

# Restoring indices
Easiest is to use Kibana's Dev Tools for this. 
In order to view all snapshot repositories types
```
GET _snapshot
```
View all snapshots in repository `manual`
```
GET _snapshot/manual
```
Restore snapshot `snapshot_1` in repository `manual`
```
POST _snapshot/manual/snapshot_1/_restore
```
Restore snapshot `snapshot_1` in repository `manual` and rename snapshotted index from `original_name` to `original_name_restored`. 
```
POST _snapshot/manual/snapshot_1/_restore
{
    "rename_pattern":"original_name",
    "rename_replacement":"original_name_restored"
}
```
This can be useful if you also need to change the mapping of name. In that case create a new index `original_name` with the new mapping. Then reindex the data to this new index:
```
POST _reindex 
{
  "source": {
    "index": "original_name_restored"
  },
  "dest": {
    "index": "original_name"
  }
}
```
Afterwards, `original_name_restored` can be deleted.