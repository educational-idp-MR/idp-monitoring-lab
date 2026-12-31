# 🔬 Telemetry and Observability Workshop in DevOps Environments

[![Status](https://img.shields.io/badge/status-active-success.svg)]()
[![Lab](https://img.shields.io/badge/type-hands--on-blue.svg)]()
[![Difficulty](https://img.shields.io/badge/difficulty-intermediate-yellow.svg)]()

> **Welcome to the observability lab**  
> This workshop will guide you through the hands-on implementation of metrics, logs and dashboards using Prometheus, Grafana and Loki.

---

## ⏱️ Estimated Duration of the Experiment

> **💡 Tip for measuring your time:**  
> This page includes a tool to measure the time spent on each stage. Make sure to start the timer at the beginning of each stage and to press
the finish stage button at the end.

---

## 🎯 Workshop Objectives

By the end of this lab, you will be able to:

- ✅ **Deploy** an application instrumented with telemetry in a cloud environment
- ✅ **Analyze** metrics exposed by applications using Prometheus
- ✅ **Build** interactive dashboards in Grafana to visualize the behavior of the system
- ✅ **Implement** custom metrics based on the business domain
- ✅ **Detect** anomalies and correlate events using metrics and logs
- ✅ **Apply** the scientific method to diagnose and fix problems

---

## 🏗️ Architecture

This lab uses the following components, deployed in a Kubernetes cluster:

![Lab architecture](../resources/arquitectura.png)

*Label at the bottom of the diagram: "Users: Teachers/Students".*

Each student has a Java application that is already configured to expose metrics through the `actuator/prometheus` endpoint. This application already includes the configuration needed to be deployed in Kubernetes.

In addition, the lab teacher provides 3 components:
1. Loki collects and stores the logs of the students' applications
2. Prometheus collects and stores the metrics of the students' applications
3. Grafana integrates with Loki and Prometheus so that visualizations can be created from the stored data.

Both Grafana and the students' applications can be accessed through a load balancer that routes requests to the corresponding application according to the assigned subdomain.

---

## Tips for completing the lab

1. **Follow the order:** Complete the stages in sequence (do not skip steps)
2. **Experiment:** Do not be afraid to explore beyond the instructions

**Ready to start?** 👇

### ➡️ [**Start with Stage 1: Environment Setup**](./1-preparacion_ambiente-idp.md)

---

## 📖 Additional Resources

- 📚 [Prometheus Documentation](https://prometheus.io/docs/)
- 📚 [Grafana Documentation](https://grafana.com/docs/)
- 📚 [PromQL Cheat Sheet](https://promlabs.com/promql-cheat-sheet/)
- 📚 [LogQL Guide](https://grafana.com/docs/loki/latest/logql/)
- 📚 [Spring Boot Actuator Metrics](https://docs.spring.io/spring-boot/docs/current/reference/html/actuator.html#actuator.metrics)

---

<div align="center">

**Good luck and enjoy the lab! 🎉**

</div>
