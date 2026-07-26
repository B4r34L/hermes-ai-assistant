# Hermes AI: Intelligent Local Network Operations Assistant

## Executive Summary
This repository houses the deployment architecture, extreme quantization profiles, and API integration frameworks for Hermes AI—a localized, private Network Operations (NetOps) assistant. Hermes bridges generative AI with core network infrastructure by interfacing an ultra-optimized Large Language Model (LLM) with OPNsense gateway telemetry and DNS management engines. This allows for automated alerting, natural-language network query resolution, and proactive threat mitigation without relying on third-party cloud models.

## Host Hardware Profile & Constraints
* **Compute / Graphics Processing Unit:** NVIDIA GeForce RTX 2060 (6GB Dedicated GDDR6 VRAM)
* **System Memory:** 40GB RAM
* **The Challenge:** Running a high-capacity parameters model (27B Qwen) natively requires 50+ GB of raw memory allocation, completely exceeding the local 6GB VRAM constraint.
* **The Optimization:** Deployed a highly compressed model variant using **1-bit extreme quantization** processed through the **llama.cpp** inference engine, successfully squeezing the runtime foot-print into existing host resource margins.
