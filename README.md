# Hermes AI: Intelligent Local Network Operations Assistant

## Executive Summary
This repository houses the deployment architecture, extreme quantization profiles, and API integration frameworks for Hermes AI—a localized, private Network Operations (NetOps) assistant. Hermes bridges generative AI with core network infrastructure by interfacing an ultra-optimized Large Language Model (LLM) with OPNsense gateway telemetry and DNS management engines. This allows for automated alerting, natural-language network query resolution, and proactive threat mitigation without relying on third-party cloud models.

## Host Hardware Profile & Constraints
* **Compute / Graphics Processing Unit:** NVIDIA GeForce RTX 2060 (6GB Dedicated GDDR6 VRAM)
* **System Memory:** 40GB RAM
* **The Challenge:** Running a high-capacity parameters model (27B Qwen) natively requires 50+ GB of raw memory allocation, completely exceeding the local 6GB VRAM constraint.
* **The Optimization:** Deployed a highly compressed model variant using **1-bit extreme quantization** processed through the **llama.cpp** inference engine, successfully squeezing the runtime foot-print into existing host resource margins.

## Operational Capabilities & Infrastructure Integrations

Hermes AI functions as a fully decoupled NetOps orchestration agent. By utilizing localized API hooks and a custom Telegram bot integration framework, it translates natural-language queries into operational actions and acts as an automated incident receiver.

### 1. Advanced Telemetry Telecommunication (Telegram)
* **Real-Time Security Notifications:** Directly consumes security events from the internal alerting pipeline, parsing and dispatching instant Telegram payloads for critical **OPNsense IDS/IPS alerts** and **failed user authentication attempts**.
* **Proactive Operational Reporting:** Monitors upstream routing telemetry, sending immediate operational state flags when **unbound DNS resolution failures** or connectivity state changes are detected.

### 2. Deep Infrastructure Management (API Mesh)
* **Gateway Status Telemetry:** Interfaces directly with the OPNsense core API to read gateway engine runtimes, calculate active interface throughput metrics, and query live system health statistics.
* **Dynamic Access Control Automation:** Utilizes custom API integration modules with the local `AdGuard Home` instance. This allows authorized admin endpoints to dynamically **block or unblock tailored domain services** on demand via natural language text commands.
