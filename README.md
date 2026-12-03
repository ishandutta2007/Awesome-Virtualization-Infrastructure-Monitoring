# Awesome-Virtualization-Infrastructure-Monitoring

# Top Virtualization Infrastructure Monitoring Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Hypervisor Performance, Capacity Planning & VM Observability*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Virtualization Infrastructure Monitoring**. These tools provide visibility into VMware vSphere, Microsoft Hyper-V, Nutanix AHV, and KVM environments—covering host and VM performance, storage I/O, capacity forecasting, and dependency mapping.

**Examples** include Dynatrace, SolarWinds VMAN, Veeam ONE, LogicMonitor, Datadog, Turbonomic, ControlUp, eG Innovations, PRTG, Zabbix, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a genuinely strong open-source foundation, though the landscape differs from other categories in this series. **Zabbix** is a mature, widely deployed monitoring platform with native VMware hypervisor discovery and VM metric collection . **Grafana** paired with **Prometheus** (or VictoriaMetrics) provides a highly customizable dashboarding and alerting layer that many organizations use as a self-hosted alternative to commercial virtualization monitors. The trade-off versus SaaS is depth of hypervisor-specific analytics—commercial tools like SolarWinds VMAN and Turbonomic offer predictive capacity planning and automated remediation that open-source stacks require more assembly to approximate.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Dynatrace](https://www.dynatrace.com/)**  
  AI-driven observability platform with automatic discovery of VMware, Hyper-V, and container environments via OneAgent deployment. Maps server health to user experience impact, with no manual configuration for new VMs .

- **[SolarWinds Virtualization Manager (VMAN)](https://www.solarwinds.com/virtualization-manager)**  
  Purpose-built virtualization monitoring for VMware vSphere, Nutanix AHV, and Hyper-V; consolidates thousands of hypervisor counters into a single interface with capacity planning, storage I/O analysis, and one-click remediation. Starts at $3,165 .

- **[Veeam ONE](https://www.veeam.com/)**  
  Monitoring and reporting for VMware vSphere, Hyper-V, and Veeam Backup environments; combines virtual infrastructure health with data protection status, business view categorization (by department, SLA, etc.), and capacity planning reports .

- **[LogicMonitor](https://www.logicmonitor.com/)**  
  Agentless monitoring platform with automatic discovery of VMs, hypervisors, and hosts across VMware, Hyper-V, and Nutanix; AI-powered dynamic thresholds, topology mapping, and remote access without installing clients .

- **[Datadog](https://www.datadoghq.com/)**  
  Observability platform with ESXi and vSphere integrations for host and VM metrics including CPU utilization, memory consumption, disk I/O, and network throughput; correlates virtualization data with application and infrastructure telemetry .

- **[Turbonomic (IBM)](https://www.ibm.com/products/turbonomic)**  
  Application resource management platform that continuously analyzes virtualization environments and generates automated actions (resize, move, provision, suspend) to optimize performance and cost; recently added Turbonomic-as-Code via Terraform for policy management .

- **[ControlUp](https://www.controlup.com/)**  
  Autonomous Endpoint Management platform with deep virtualization monitoring for VDI and DaaS environments; agentic AI drives automated remediation, with over 14 million weekly fixes executed across customer deployments .

- **[eG Innovations](https://www.eginnovations.com/)**  
  AIOps-powered performance monitoring with end-to-end correlation across application, virtualization, and infrastructure tiers; domain-aware root cause analysis and automated corrective actions .

- **[PRTG (Paessler)](https://www.paessler.com/)**  
  Agent-based monitoring with 250+ native sensor types including Hyper-V, VMware, XenServer, and Azure VM sensors; real-time alerts and capacity planning dashboards with wide platform compatibility .

- **[Zabbix](https://www.zabbix.com/)**  
  Enterprise-grade open-source monitoring platform (also listed under open-source below for its self-hosted nature); commercial Zabbix Cloud and enterprise support available for organizations wanting managed deployment without building infrastructure.

## Open-Source GitHub Projects

- **[Zabbix](https://github.com/zabbix/zabbix)**  
  Mature, GPL-licensed monitoring platform with native VMware hypervisor discovery, VM metrics collection, and low-level discovery rules that automatically generate hosts for detected VMs. Supports Hyper-V via WMI/performance counters and KVM via libvirt. Widely deployed in enterprise and homelab environments; requires database backend and server infrastructure .

- **[Grafana](https://github.com/grafana/grafana)**  
  The de facto open-source dashboarding and visualization platform (AGPL-3.0). Pairs with Prometheus, VictoriaMetrics, InfluxDB, or Zabbix as data sources to build custom virtualization dashboards. Rich alerting, templating, and panel types; requires assembling the data collection layer separately.

- **[Prometheus](https://github.com/prometheus/prometheus)**  
  Open-source metrics collection and alerting toolkit (Apache-2.0) with exporters for VMware (via `vmware_exporter` or `telegraf`), Hyper-V (via Windows exporter), and KVM/libvirt. The foundation for many self-hosted virtualization monitoring stacks.

- **[VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics)**  
  High-performance, cost-efficient time-series database (Apache-2.0) compatible with Prometheus; suitable for large-scale virtualization metric retention where Prometheus alone may struggle with cardinality.

### Additional Strong Open-Source Options

- **virt-top** — A `top(1)`-like CLI utility for displaying virtualization stats via libvirt, capable of showing stats across different virtualization systems. Lightweight and useful for quick host-level inspection .
- **Netdata** — Real-time performance monitoring with VM and container awareness; excellent for per-second granularity and anomaly detection, though less focused on hypervisor-specific capacity analytics than commercial VMAN.
- **LibreNMS** — Auto-discovering network monitoring system with basic virtualization support; better suited for network-adjacent virtualization monitoring than deep hypervisor analytics.

**Frameworks for building custom systems**: For a **production-ready self-hosted stack**, combine **Zabbix** for hypervisor discovery and metric collection with **Grafana** for dashboards and alerting. For **Prometheus-native environments**, use `vmware_exporter` or Telegraf for collection and **VictoriaMetrics** for long-term retention. For **quick CLI inspection**, **virt-top** provides libvirt-based visibility without infrastructure overhead. None of these match the predictive capacity planning, automated remediation, or cross-stack AI correlation of SolarWinds VMAN, Turbonomic, or Dynatrace—those capabilities require commercial tooling or significant custom development.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Scope note**: This list spans different monitoring layers—full-stack observability (Dynatrace, Datadog), virtualization-specific monitoring (SolarWinds VMAN, Veeam ONE), autonomous optimization (Turbonomic, ControlUp), and general-purpose monitoring (Zabbix, PRTG, LogicMonitor). These are not direct substitutes; a general monitoring tool may lack hypervisor-specific capacity analytics, while a virtualization-specific tool may not correlate with application performance.
- Zabbix is listed in both sections: it is fully open-source and self-hostable, but commercial cloud and enterprise support are available. The open-source edition requires you to manage server infrastructure, database, and scaling.
- Open-source virtualization monitoring typically requires more assembly than commercial tools: you may need to configure exporters, define discovery rules, and build dashboards from scratch. Commercial tools ship with pre-built virtualization dashboards and alerts out of the box.
- Licensing varies: **Zabbix** is GPL-2.0, **Grafana** is AGPL-3.0, **Prometheus** and **VictoriaMetrics** are Apache-2.0. AGPL licensing may have implications for embedding in commercial products.

---

**Made for virtualization administrators, infrastructure engineers, SREs, and homelab operators evaluating monitoring options for VMware, Hyper-V, and KVM environments.**  
Let's make virtualization monitoring more open, observable, and self-hostable.
