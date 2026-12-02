# DashyNMS Server operator guide

These guides cover deploying and running LibreNMS with the DashyNMS Server image, from the first start to upgrades and backups. Every example uses the Compose templates in this repository, and every address and hostname is a placeholder.

## Get started

- [Quickstart](Quickstart): a full server on one host in a few minutes.
- [Connect DashyNMS apps](Connect-DashyNMS-apps): point DashyNMS Desktop, Mobile and MCP at your server.

## Deploy

- [Full server](Full-server): settings, publishing the web UI, and your own LibreNMS settings.
- [First-boot helper](First-boot-helper): create the first administrator and a `global-read` API token without the web installer.
- [Remote probes](Remote-probes): poll remote sites with probes that report to a central server.
- [Existing MariaDB and Redis](Existing-MariaDB-and-Redis): use database and Redis servers you already run.
- [Syslog and SNMP traps](Syslog-and-SNMP-traps): what the image does and doesn't receive.

## Operate

- [Sizing and tuning](Sizing-and-tuning): memory, workers and when to add a probe.
- [Backups](Backups): what to back up and how to restore it.
- [Upgrades](Upgrades): move to a new LibreNMS release.
- [Troubleshooting](Troubleshooting): start-up errors, health checks and LibreNMS validation.
