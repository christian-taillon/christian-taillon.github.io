---
layout: page
title: "ParetoPi"
permalink: /paretopi
---
> **Archived project.** The repository is read-only, so check the current [Pareto Anywhere](https://github.com/reelyactive/pareto-anywhere) documentation before you use these steps.

Scripts for running the open-source Pareto Anywhere on a Raspberry Pi to track Bluetooth beacons.

This project used both [barnowl-hci](https://github.com/reelyactive/barnowl-hci) and [Pareto Anywhere](https://github.com/reelyactive/pareto-anywhere). It can also be run with [Docker](https://github.com/reelyactive/pareto-anywhere).

## Guided Installation
Clone the project:

```bash
git clone https://github.com/christian-taillon/pareto-pi.git
cd pareto-pi
```

Run the scripts in order and follow the prompts:

```
step1_install_pareto-anywhere.sh
step2_listen_with_onboard_radio.sh
step3_configure_barnowl-hci-forwarder_as_service.sh
step4_run_barnowl-hci-forwarder_as_service.sh
step5_configure_pareto-anywhere-pi_service.sh
step6_run_pareto-anywhere-pi_as_service.sh
```

To send the data to Elastic or another tool, see the [Pareto Anywhere README](https://github.com/reelyactive/pareto-anywhere).

## Examples
### Machine-readable output
![machine](https://github.com/christian-taillon/pareto-pi/blob/main/img/pareto-machine-readable.png?raw=true)
### Web interface
![gui](https://github.com/christian-taillon/pareto-pi/blob/main/img/pareto-context-example.png?raw=true)
### Device
![Raspberry Pi running Pareto Anywhere](https://github.com/christian-taillon/pareto-pi/blob/main/img/device.png?raw=true)
