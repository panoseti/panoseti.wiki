# PanoSETI software documentation

This wiki describes the PanoSETI production software above the board level:
* The data acquisition system at observatories.
* Back-end data storage and analysis.

The target audience is PanoSETI scientists and software developers.
The goal is to say what the various pieces of software do,
how to use them, and how they're implemented.

## System Architecture
* [DAQ system overview](wiki/daq-system-overview)
* [Nodes and modules](wiki/Nodes-and-modules)
* Storage
    * [On the head node](wiki/Storage-on-the-head-node)
    * [On DAQ nodes](wiki/Storage-on-daq-nodes)
* [Observing runs](wiki/observing-runs)
* [Metadata: Redis, InfluxDB, Grafana](wiki/metadata)

## Deployment and Operations
* [Deploying the Modernized (2026+) Production Observing Software](https://github.com/panoseti/panoseti/wiki/Deploying-the-Modernized-Control-System)
* [`pseti` CLI Reference](https://github.com/panoseti/panoseti/wiki/PSETI-CLI-Reference)
* [`pseti` Configuration File Editor](https://github.com/panoseti/panoseti/wiki/Configuration-Wizard)
* [Debugging Guide](wiki/Debugging-Guide)
* [Observing Run Transactions](wiki/Observing-Run-Transactions)


## Testing
* [Testing the Control System](wiki/Testing-the-Control-System) — the 5-tier software-only suite (`pseti test sw`)
* [Hardware-in-the-Loop Testing](wiki/Hardware-in-the-Loop-Testing) — real Quabos + DAQ node (`pseti test hw`)
* [CI Testing Infrastructure](wiki/CI-Testing-Infrastructure) — network topology behind the test suites
* [Topology Management](wiki/Topology-Management)
* [gRPC Port Reconfiguration — Testing Log](wiki/gRPC-Port-Reconfiguration-Testing-Log)

## Software Packages (submodules)
* gRPC services (`grpc/` → `panoseti_grpc`)
    * [Overview: service directory, unified server, deployment profiles](wiki/gRPC-Services)
    * [DAQ Control Service](wiki/gRPC-DAQ-Control-Service) — Hashpipe lifecycle, manifests, selective cleanup
    * [DAQ Data Service](wiki/gRPC-DAQ-Data-Service) — real-time science image streaming
    * [Telemetry Service](wiki/gRPC-Telemetry-Service) — device status + log shipping (Redis/InfluxDB/Loki)
    * [ML Inference Service](wiki/gRPC-ML-Inference-Service) — cloud-detection prediction pub-sub
* [Grafana Dashboard Provisioning](wiki/Grafana-Dashboard-Provisioning) (`grafana/`) — dashboards/datasources as code, UI-edit sync workflow
* [pypff — Python PFF I/O Library](wiki/PyPFF-Python-Library) (`pypff/`) — reading/streaming/analyzing PFF files, PFF→Zarr v3 conversion

## Configuration and Control

* [Configuration files](wiki/Configuration-files)
* [Sessions and configuration](wiki/sessions-and-configuration)
* [Interleaving Observation Mode and Automated Configuration Validation](https://github.com/panoseti/panoseti/wiki/Interleaving-Observing-Mode-and-Configuration-Validation)
* [Setting up a head node](wiki/Setting-up-a-head-node)
* [Setting up a DAQ node](wiki/Setting-up-a-daq-node)
* [Implementation notes](wiki/control-system-implementation)


## Data files
* [Panoseti File Format (PFF) and directory structure](wiki/Data-file-format)
* [File names](wiki/Data-file-names)
* [Pixel indexing](wiki/Pixel-indexing)
* [Web interface](wiki/Web-summary)
* [Proposal for storage/computing architecture](wiki/Storage-and-computing-architecture)
* [PANOSETI Analysis Pipeline Storage Spec](https://github.com/panoseti/panoseti_analysis/blob/cf07d2dc62b189726c5504039d0222dd4427eea7/docs/storage_spec.md)
* [PanoSETI PFF to Zarr v3 Specification](https://github.com/panoseti/pypff/blob/5273bc9e8cfedf98d1a6a1b1686d965ec34b408f/docs/zarr_v3_spec.md)

## Data analysis (old, pre 2026)
* [Analysis framework](Analysis-framework)
* Image pulse finding
    * [Introduction](wiki/Pulse-finding:-intro)
    * [Algorithm](wiki/Pulse-finding:-algorithm)
    * [Statistics](wiki/Pulse-finding:-statistics)
    * [Performance](wiki/Pulse-finding:-performance)
* [Generating test data](wiki/Generating-test-data)

## Hardware and firmware documentation

Low-level interfaces:
* [Quabo Packet Interface](wiki/Quabo-packet-interface): Network protocol for talking to Quabos.
* [Quabo TFTP interface](wiki/tftp): API for booting quabos and other FTP-based operations
* [Quabo device driver](wiki/Quabo-device-driver): API for controlling booted quabos
* [Quabo command-line interface](wiki/Quabo-command-line-interface)
* [Controlling the DLI power supply](Controlling-quabo-power)

Other documents (let's try to move these here):
* [PanoSETI sensors for dummies](https://cylon.cass.ucsd.edu/panoseti/index.php?title=File:PANOSETI-sensors-for-dummies-v1.1.pdf): theory of operations of the PanoSETI sensors.
* [The current (Matlab-based) control system](https://docs.google.com/document/d/13E6L5P2fn1H9hSslNtBGOnGZRC9bT2kSQeJGqdXXRIY/edit).
* [Pano Meta-Data](https://cylon.cass.ucsd.edu/panoseti/index.php?title=Pano_metadata): formats of various config files.
* [the panoSETI Google drive](https://drive.google.com/drive/u/0/folders/1jIkIeIugEA_Ws8WvIq_WvLqRyci9w39w).
* [the software page on the PanoSETI wiki](https://cylon.cass.ucsd.edu/panoseti/index.php?title=Softwares).
* [Memos-EE](https://drive.google.com/drive/u/0/folders/1L4PvueAiiRxlq8rAa6Yba257C_HVB6tM).

## Hashpipe
* [Overview](wiki/Hashpipe-Overview)
* [Command line arguments](wiki/Hashpipe)
* Implementation notes
    * [Data buffers](wiki/Data-recorder:-data-buffers)
    * [Input thread](wiki/Data-recorder:-input-thread)
    * [Compute thread](wiki/Data-recorder:-compute-thread)
    * [Output thread](wiki/Data-recorder:-output-thread)
* [Building and debugging the hashpipe program](wiki/Building-and-debugging-the-hashpipe-program)
* [Hashpipe status data](wiki/hashpipe-status-data)

## White Rabbit
* [Introduction](wiki/White-Rabbit-introduction)
* [Filesystem initialization](wiki/White-Rabbit-filesystem-initialization)
* [SFP transceivers for WR](wiki/SFP-transceivers-for-WR)
* [Status check](wiki/White-Rabbit-status-check)

## GNSS Timing
* [Starting, Stopping, and Checking Status of GNSS](wiki/Orchestrating-GNSS)
* [GNSS Configuration](wiki/GNSS-Configuration)
* [Leo Bodnar Configuration](wiki/Leo-Bodnar-Configuration)
* [UBX messages](wiki/Necessary-UBX-Messages)

## Notes
* [GNSS-Antennas-Setup@Lick-20240821](https://weiliu-berkeley.notion.site/test-at-lick-47a7787f93674458b39271b2d29a2bbd)
* [PANOSETI-Dead-Times-for-Bursts-of-Gamma-Rays](wiki/PANOSETI‐Dead‐Times‐for‐Bursts‐of‐Gamma‐Rays)

## PanoSETI at Palomar
* [SSH tunnel setup](wiki/ssh-tunnel-setup)
* [VNC Connection](wiki/vnc-connection)
* [Network Configuration](wiki/network-configuration)


