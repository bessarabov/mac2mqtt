# Changelog for mac2mqtt

```
1.5.0   2026-12-26
        [Minor]
        * Added optional TLS encryption for MQTT connections via mqtt_ca_file (thanks to @GDXFred)

1.4.0   2024-03-10
        [Minor]
        * Added go.mod, go.sum and new GitHub Action to create binaries for Apple Silicon Macs & Intel-based Macs

1.3.1   2021-04-24
        [Patch]
        * Sending battery state every 60 seconds instead of 1

1.3.0   2021-04-24
        [Minor]
        * Sending information about battery charge percent to MQTT topic PREFIX + /status/battery

1.2.0   2021-04-13
        [Minor]
        * New command /command/shutdown

1.1.0   2021-04-12
        [Minor]
        * New command /command/displaysleep to turn off mac display

1.0.0   2021-04-12
        [Major]
        * First public release
```
