QMon support multiple redis data structures.
Depending on the `type` of the key, it will use the correct redis length/cardinality method.

* List
* Set
* Hash

See [this][supported-types] for more supported types if any.

[supported-types]: https://github.com/ylogx/qmon/blob/develop/qmon/status.py#L18