As it can be useful to monitor the backup process, Bivac publishes a Prometheus endpoint which returns the following metrics:

```bash
$ curl -H "Authorization: Bearer $BIVAC_SERVER_PSK" $BIVAC_REMOTE_SERVER/metrics
# HELP bivac_backupExitCode Status of the last backup
# TYPE bivac_backupExitCode gauge
bivac_backupExitCode{hostname="testing",volume_id="canary",volume_name="canary"} 0.0
```