# Awesome Telco AI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of models, benchmarks, datasets, tools and standards for applying AI to telecommunication networks, from the radio to the core to operations, and from 5G factories to 6G.

This list focuses on resources that are **specific to telecom**. For general ML and LLM tooling, see the related lists at the end.

Long-form analysis lives on the [Epoch314 blog](https://epoch314.github.io/) — the citable layer behind this map, with the signal on [X @IamEpoch314](https://x.com/IamEpoch314).

## Contents

- [Start Here](#start-here)
- [Telecom Foundation Models](#telecom-foundation-models)
  - [Wireless and RF Foundation Models](#wireless-and-rf-foundation-models)
  - [Telecom World Models](#telecom-world-models)
- [Benchmarks and Leaderboards](#benchmarks-and-leaderboards)
- [Datasets](#datasets)
  - [Standards and Telecom Text Corpora](#standards-and-telecom-text-corpora)
  - [Radio and Channel Data](#radio-and-channel-data)
  - [Mobile Traffic and Network KPIs](#mobile-traffic-and-network-kpis)
  - [Network Security](#network-security)
- [RAN, O-RAN and AI-RAN](#ran-o-ran-and-ai-ran)
  - [RAN Intelligent Controllers and xApps](#ran-intelligent-controllers-and-xapps)
  - [Open RAN and Core Stacks](#open-ran-and-core-stacks)
- [6G](#6g)
- [Industrial and Private 5G](#industrial-and-private-5g)
- [Simulation and ML Tooling](#simulation-and-ml-tooling)
- [Inference and Deployment](#inference-and-deployment)
- [Agents, RAG and MCP](#agents-rag-and-mcp)
- [Voice AI](#voice-ai)
- [Decision Models](#decision-models)
- [Context Layers, Ontologies and Agent Governance](#context-layers-ontologies-and-agent-governance)
- [AIOps and Network Automation](#aiops-and-network-automation)
- [Testbeds and Research Programs](#testbeds-and-research-programs)
- [Standards and Industry Bodies](#standards-and-industry-bodies)
- [Learning](#learning)
  - [Surveys and Papers](#surveys-and-papers)
  - [Books](#books)
  - [Courses and Trainings](#courses-and-trainings)
  - [Communities, Venues and Challenges](#communities-venues-and-challenges)
- [Commercial Platforms](#commercial-platforms)

## Start Here

Awesome Telco AI is the open map of AI for telecom networks: models, benchmarks, datasets, AI-RAN, agents, context governance and field evidence. It is curated for people who need signal, not vendor theatre.

**If you research Telco AI:** start with **Telecom Foundation Models**, compare claims in **Benchmarks and Leaderboards**, then check what data exists in **Datasets**. Read the Large Language Models for Telecom overview, compare models on the GSMA Open Telecom LLM Leaderboard, and evaluate with TeleQnA before believing a demo.

**If you build or operate networks:** start with **RAN, O-RAN and AI-RAN**, then **AIOps and Network Automation** and **Testbeds and Research Programs**. Experiment with Sionna for the radio, OpenRAN Gym for O-RAN control, and look for field numbers before accepting an AI-RAN claim.

**If you build agents for telecom:** start with **Agents, RAG and MCP**, then **Context Layers, Ontologies and Agent Governance**. Build a 3GPP assistant with Telco-RAG, validate generated configuration before action, and treat meaning, provenance and permissions as part of the control plane.

**If you work on 6G or private 5G:** start with **6G**, **Industrial and Private 5G** and **Standards and Industry Bodies**. Separate deployed systems, field trials and roadmap language; the difference matters.

Contributions are welcome when a resource is specific to telecom, backed by a primary source, and clear about evidence or limits. Generic ML tooling stays out.

## Telecom Foundation Models

- [AT&T OTel](https://huggingface.co/att) - Family of open-weight telecom LLMs, embedding and reranker models.
- [LWM (Large Wireless Model)](https://huggingface.co/wi-lab/lwm) - Foundation model for wireless channels, pretrained on DeepMIMO data.
- [netFound](https://github.com/SNL-UCSB/netFound) - Foundation model for network traffic (UCSB).
- [NetLLM](https://github.com/duowuyms/NetLLM) - Adapting LLMs to networking tasks (SIGCOMM 2024).
- [ORANSight-2.0](https://arxiv.org/abs/2503.05200) - Family of foundational LLMs specialized for O-RAN.
- [Tele-LLMs](https://github.com/Ali-maatouk/Tele-LLMs) - Open-source 1B-8B LLMs specialized for telecommunications (Yale).
- [TelecomGPT](https://arxiv.org/abs/2407.09424) - Framework to build telecom-specific LLMs (Khalifa University).

### Wireless and RF Foundation Models

- [LEMMO](https://github.com/N1rv4n4/LEMMO) - Large EM model for long raw IQ recordings, with a 1.38 TB signal corpus.
- [LWM-Spectro](https://huggingface.co/wi-lab/lwm-spectro) - Spectrogram foundation model with per-protocol experts (Arizona State).
- [MERLIN](https://arxiv.org/abs/2603.08174) - Multimodal LLM for electromagnetic signals, robust at low SNR, with EM-Bench.
- [PReD](https://arxiv.org/abs/2603.28183) - EM foundation model for signal perception, recognition and decision, with PReD-Bench.
- [Radio-FM](https://arxiv.org/abs/2608.05793) - IQ foundation model pretrained on 15 radio datasets.
- [RF-Analyzer](https://arxiv.org/abs/2605.04676) - Live SDR test of whether RF VLMs trained on synthetic data transfer over the air.
- [RF-GPT](https://arxiv.org/abs/2602.14833) - Vision-language model that answers questions on RF spectrograms (Khalifa University).
- [RFGPT-S1](https://arxiv.org/abs/2612.14949) - Turns an RF language model into calibrated one-pass decisions within a few radio frames.
- [WavesFM](https://github.com/AhmedTarek62/wavesfm) - Multimodal wireless foundation model for IQ, spectrograms and CSI (University of Calgary).

### Telecom World Models

- [Against the Monolithic Wireless World Model](https://arxiv.org/abs/2605.16689) - Counter-view arguing for composable, agentic stacks (TUM, IBM Research).
- [Agentic World Modeling for 6G](https://arxiv.org/abs/2511.02748) - What-if KPI forecasting under PRB actions for O-RAN near-RT control.
- [Mobile Network Control with a World Model](https://arxiv.org/abs/2607.17747) - Uncertainty-aware world model for cell energy saving (Ericsson Research).
- [MobiWM](https://arxiv.org/abs/2604.08199) - World model for cell traffic under power and tilt changes, on 31,900 cells (Tsinghua).
- [RadioDreamer](https://arxiv.org/abs/2610.29382) - Action-conditioned radio map forecasting and imagination-based planning.
- [RAN-JEPA](https://arxiv.org/abs/2610.17584) - JEPA world model for cell sleep control, tested on a 4-cell 5G testbed (Tsinghua AIR).
- [Telecom World Models](https://arxiv.org/abs/2604.06882) - Three-layer design joining field, dynamics and LLM layers for 6G (Khalifa University).

## Benchmarks and Leaderboards

- [GSMA Open Telecom LLM Leaderboard](https://huggingface.co/spaces/otellm/open-telecom-llm-leaderboard) - Industry ranking of LLMs on telecom benchmarks.
- [MM-Telco](https://arxiv.org/abs/2511.13131) - Multimodal benchmarks and models for telecom applications.
- [NetConfEval](https://github.com/NetConfEval/NetConfEval) - Benchmark for LLM-driven network configuration (CoNEXT 2024).
- [ORAN-Bench-13K](https://github.com/prnshv/ORAN-Bench-13K) - 13,952 multiple-choice questions from 116 O-RAN specifications.
- [τ²-bench](https://github.com/sierra-research/tau2-bench) - Dual-control telecom support benchmark where agent and simulated user both use tools.
- [TeleCom-Bench](https://arxiv.org/abs/2605.18025) - Measures how far LLMs are from industrial telecom applications.
- [TeleLogs](https://huggingface.co/datasets/netop/TeleLogs) - Root-cause analysis and troubleshooting on 5G data (GSMA benchmark).
- [TeleMath](https://huggingface.co/datasets/netop/TeleMath) - Quantitative telecom engineering reasoning (GSMA benchmark).
- [TeleQnA](https://github.com/netop-team/TeleQnA) - 10,000 questions assessing LLM telecom knowledge (GSMA benchmark).
- [TeleYAML](https://huggingface.co/datasets/NetoAISolutions/NetBench) - Intent-to-configuration evaluation (GSMA benchmark).

## Datasets

### Standards and Telecom Text Corpora

- [3GPP 5G APIs](https://forge.3gpp.org/rep/all/5G_APIs) - OpenAPI specification files for the 3GPP 5G core.
- [ETSI NFV API Tests](https://forge.etsi.org/rep/nfv/api-tests) - NFV API conformance test specifications.
- [GSMA 3GPP Knowledge Graph](https://huggingface.co/datasets/otellm/3gpp_knowledgeGraph) - Knowledge graph built from 3GPP specifications.
- [SPEC5G](https://github.com/SysNetS/SPEC5G) - 5G protocol specification dataset for NLP tasks.
- [Tele-Data](https://huggingface.co/datasets/AliMaatouk/Tele-Data) - Telecom corpus from arXiv, 3GPP, Wikipedia and Common Crawl.
- [TSpec-LLM](https://huggingface.co/datasets/rasoul-nikbakht/TSpec-LLM) - All 3GPP documents from Release 8 to 19, prepared for LLMs.

### Radio and Channel Data

- [DeepMIMO](https://deepmimo.net/) - Ray-traced channel datasets for mmWave and massive MIMO learning.
- [DeepSense 6G](https://www.deepsense6g.net/) - Real-world multi-modal dataset (mmWave, camera, LiDAR, radar, GPS).
- [DeepSig RadioML](https://www.deepsig.ai/datasets/) - RF datasets for modulation classification.
- [OpenCelliD](https://opencellid.org/) - Open global database of cell tower locations.

### Mobile Traffic and Network KPIs

- [5G Production Traces](https://github.com/uccmisl/5Gdataset) - Throughput and channel traces from a commercial 5G network.
- [Colosseum O-RAN Dataset](https://github.com/wineslab/colosseum-oran-commag-dataset) - RAN KPI traces for training xApps.
- [NetMob 2023](https://netmob2023challenge.networks.imdea.org/) - City-scale traffic of 68 mobile services across 20 French cities.
- [Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) - Common benchmark for churn modeling.
- [Telecom Italia Big Data Challenge](https://dataverse.harvard.edu/dataverse/bigdatachallenge) - Milan and Trentino mobile activity data for traffic forecasting.

### Network Security

- [5G-NIDD](https://ieee-dataport.org/documents/5g-nidd-comprehensive-network-intrusion-detection-dataset-generated-over-5g-wireless) - Intrusion detection dataset captured on a real 5G network.
- [CAIDA Datasets](https://www.caida.org/catalog/datasets/overview/) - Internet topology, traffic and outage data.
- [CIC Datasets](https://www.unb.ca/cic/datasets/) - Intrusion detection benchmarks (CIC-IDS2017, CIC-DDoS2019, 5G sets).
- [MAWI Traffic Archive](https://mawi.wide.ad.jp/mawi/) - Long-running backbone packet traces for anomaly detection.
- [UNSW-NB15](https://research.unsw.edu.au/projects/unsw-nb15-dataset) - Standard network intrusion detection dataset.

## RAN, O-RAN and AI-RAN

### RAN Intelligent Controllers and xApps

- [dApp Library](https://github.com/wineslab/dApp-library) - Real-time dApps running alongside the RAN (Northeastern).
- [EdgeRIC](https://github.com/ucsdwcsng/EdgeRIC-A-real-time-RIC) - Real-time RIC for sub-millisecond AI control of the MAC layer.
- [FlexRIC](https://gitlab.eurecom.fr/mosaic5g/flexric) - Flexible near-RT RIC and xApp SDK (Mosaic5G/OAI).
- [O-RAN SC xApp Python Framework](https://github.com/o-ran-sc/ric-plt-xapp-frame-py) - Official framework for writing Python xApps.
- [ONOS RIC Python Apps](https://github.com/onosproject/onos-ric-python-apps) - Python xApps for ONOS RIC, including PCI and MLB.
- [Open AI Cellular](https://www.openaicellular.org/) - Open framework for AI-driven cellular RAN control.
- [OpenRAN Gym](https://openrangym.com) - Toolbox for O-RAN data collection and reinforcement learning experiments.
- [sdran-in-a-box](https://github.com/onosproject/sdran-in-a-box) - Reference deployment for ONOS SD-RAN experimentation.
- [srsRAN O-RAN SC RIC](https://github.com/srsran/oran-sc-ric) - Ready-to-run near-RT RIC for building xApps against srsRAN.
- [xDevSM](https://github.com/wineslab/xDevSM) - Framework simplifying xApp development on O-RAN SC.

### Open RAN and Core Stacks

- [NIST O-RAN Testbed Automation](https://github.com/usnistgov/O-RAN-Testbed-Automation) - Automated 5G O-RAN testbed deployment with xApps.
- [NVIDIA Aerial](https://developer.nvidia.com/topics/telecommunications/ai-aerial) - GPU-accelerated RAN and AI-RAN software platform.
- [OCUDU](https://gitlab.com/ocudu) - Linux Foundation open-source CU/DU, successor of the srsRAN Project.
- [OCUDU Testmode](https://docs.ocudu.org/tutorials/testmode/) - Load-test gNB-DU without radio hardware via ru_dummy, ru_emu and testmode.
- [Open5GS](https://github.com/open5gs/open5gs) - Popular open-source 5G core, common in AI/ML testbeds.
- [OpenAirInterface 5G](https://gitlab.eurecom.fr/oai/openairinterface5g) - Open 5G RAN and core stack used by most AI-RAN testbeds.

## 6G

- [3GPP Release 20](https://www.3gpp.org/specifications-technologies/releases/release-20) - Early 6G study items (radio, architecture, AI/ML), ahead of normative work in Rel-21.
- [CENTRIC](https://centric-sns.eu/) - EU SNS project designing an AI-native air interface for 6G, with open datasets and code.
- [ISAC Survey: Dual-functional Wireless Networks for 6G](https://arxiv.org/abs/2108.07165) - Widely cited integrated sensing and communications survey.
- [ITU-R M.2160](https://www.itu.int/rec/R-REC-M.2160) - IMT-2030 framework defining 6G usage scenarios, including AI and sensing.
- [Large AI Model-Based Semantic Communications](https://arxiv.org/abs/2307.03492) - Using large AI models for knowledge-based semantic communication.
- [Large Multi-Modal Models for AI-Native Wireless](https://arxiv.org/abs/2402.01748) - Vision paper on multimodal foundation models for AI-native 6G.
- [Next G Alliance](https://www.nextgalliance.org/) - North American initiative publishing 6G roadmaps and reports.
- [NVIDIA Aerial Omniverse Digital Twin](https://github.com/NVIDIA/aerial-omniverse-digital-twin) - Ray-traced RAN digital twin for simulating and training AI-native 6G systems.
- [SNS JU](https://smart-networks.europa.eu/) - EU Smart Networks and Services Joint Undertaking funding 6G research and trials.

## Industrial and Private 5G

- [3GPP TS 22.104](https://www.3gpp.org/dynareport/22104.htm) - Service requirements for cyber-physical control in vertical domains (URLLC, TSN, NPN).
- [5G Campus Network QoS Dataset](https://zenodo.org/records/13754300) - Delay and throughput traces from open-source gNB campus testbeds.
- [5G Campus Networks Measurement Traces](https://ieee-dataport.org/open-access/5g-campus-networks-measurement-traces) - PCAP traces from a 5G SA and NSA campus network study.
- [5G-ACIA](https://5g-acia.org/) - 5G Alliance for Connected Industries and Automation.
- [Aether](https://aetherproject.org/) - Open-source private 5G connected-edge platform built on SD-Core.
- [EdgeX Foundry](https://github.com/edgexfoundry/edgex-go) - LF Edge platform for collecting industrial device data at the edge.
- [ETSI MEC](https://www.etsi.org/technologies/multi-access-edge-computing) - Multi-access Edge Computing standards for hosting AI at the network edge.
- [free5GC](https://github.com/free5gc/free5gc) - Open-source 5G core in Go, widely used for private 5G testbeds.
- [ML Intrusion Detection for OPC UA over Private 5G](https://arxiv.org/abs/2603.23416) - Experimental study on an industrial private 5G testbed.

## Simulation and ML Tooling

- [Flower](https://flower.ai) - Federated learning framework for privacy-preserving AI across operators and sites.
- [mobile-env](https://github.com/stefanbschneider/mobile-env) - Gymnasium environment for cell selection and resource allocation.
- [ns-O-RAN](https://openrangym.com/ran-frameworks/ns-o-ran) - Simulator coupling ns-3 mmWave with the O-RAN E2 interface.
- [ns3-ai](https://github.com/hust-diangroup/ns3-ai) - Connects ns-3 simulations with AI and RL training loops.
- [ns3-gym](https://github.com/tkn-tub/ns3-gym) - Wraps ns-3 as an OpenAI Gym environment for reinforcement learning.
- [NVIDIA FLARE](https://github.com/NVIDIA/NVFlare) - Federated learning platform for cross-silo collaboration.
- [Sionna](https://github.com/NVlabs/sionna) - Library for learning-based physical layer research and ray tracing.

## Inference and Deployment

Telcos deploy on-premise: core, edge, RAN sites and sovereign clouds. Inference tools belong here when they help place, size, serve or govern models under latency, residency, energy and failure-domain constraints.

### Inference Engines

- [llama.cpp](https://github.com/ggml-org/llama.cpp) - Lightweight LLM inference on CPU and edge hardware with minimal setup.
- [SGLang](https://github.com/sgl-project/sglang) - Serving framework with RadixAttention prefix reuse for shared-context workloads.
- [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM) - NVIDIA library for optimized LLM inference on NVIDIA GPUs.
- [vLLM](https://github.com/vllm-project/vllm) - High-throughput LLM serving engine with PagedAttention and continuous batching.

### Serving and Orchestration

- [KServe](https://github.com/kserve/kserve) - Kubernetes-native model serving with autoscaling and LLMInferenceService.
- [llm-d](https://github.com/llm-d/llm-d) - Kubernetes-native distributed inference with cache-aware routing above vLLM.
- [NVIDIA Dynamo](https://github.com/ai-dynamo/dynamo) - Datacenter-scale inference orchestration with disaggregated prefill and decode.
- [Ray Serve](https://github.com/ray-project/ray) - Scalable model serving and composition on Ray for production APIs.
- [Triton Inference Server](https://github.com/triton-inference-server/server) - Multi-framework inference server for GPU, CPU and edge deployments.

### Edge and On-Premise Runtimes

- [Ollama](https://github.com/ollama/ollama) - Local model runtime for private, on-premise LLM deployment and testing.
- [ONNX Runtime](https://github.com/microsoft/onnxruntime) - Cross-platform inference runtime for ONNX models on CPU, GPU and edge.
- [OpenVINO](https://github.com/openvinotoolkit/openvino) - Intel toolkit for optimized inference on CPU, GPU and NPU edge devices.

### Sizing and Placement

- [LLM Memory Calculator](https://sebastianraschka.com/llm-architecture-gallery/memory-calculator/) - Estimates LLM inference memory for sizing models at edge, RAN or core.

## Agents, RAG and MCP

- [Batfish](https://github.com/batfish/batfish) - Network configuration analysis, useful to validate LLM-generated configs.
- [Infrahub MCP Server](https://github.com/opsmill/infrahub-mcp) - MCP server for Infrahub network data, with branch-isolated writes and human approval.
- [Juniper Junos MCP Server](https://github.com/Juniper/junos-mcp-server) - Vendor MCP server for Junos devices.
- [NetBox MCP Server](https://github.com/netboxlabs/netbox-mcp-server) - MCP server exposing NetBox inventory and IP data to agents.
- [telco-network-configuration](https://github.com/bubbleran/telco-network-configuration) - Agentic workflow recommending RAN cell-site parameters.
- [Telco-RAG](https://github.com/netop-team/Telco-RAG) - RAG framework with dual-stage query enhancement for 3GPP documents.

## Voice AI

Voice belongs here when it carries a call, an assistant or an alert: live translation, network voice agents, IVR and emergency communication under latency, language and residency constraints.

### Speech Recognition

- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) - CTranslate2 Whisper inference for fast on-premise call transcription.
- [whisper.cpp](https://github.com/ggml-org/whisper.cpp) - Whisper inference on CPU and edge hardware for private voice workloads.
- [WhisperX](https://github.com/m-bain/whisperX) - Word timestamps and diarization for searchable call recordings.

### Speech Synthesis

- [Coqui TTS](https://github.com/idiap/coqui-ai-TTS) - Multilingual TTS and voice conversion, maintained Idiap fork of Coqui.
- [Kokoro](https://github.com/hexgrad/kokoro) - Small open-weight TTS model for low-latency voice assistants.
- [Piper](https://github.com/rhasspy/piper) - Fast local neural TTS for edge and on-premise voice services.

### Diarization and Codecs

- [EnCodec](https://github.com/facebookresearch/encodec) - Neural audio codec for compressing speech for AI pipelines.
- [Moshi](https://github.com/kyutai-labs/moshi) - Full-duplex speech model for real-time spoken dialogue.
- [Opus](https://opus-codec.org/) - Open low-latency audio codec used across VoIP and WebRTC.
- [pyannote.audio](https://github.com/pyannote/pyannote-audio) - Speaker diarization toolkit for who spoke when in calls.

### Real-Time Voice Agents

- [LiveKit](https://github.com/livekit/livekit) - WebRTC infrastructure for real-time voice and video agents.
- [Pipecat](https://github.com/pipecat-ai/pipecat) - Framework for building real-time voice and multimodal agents.

## Decision Models

Decision models return probabilities over caller-defined answers instead of generating text. They belong here when they route requests, triage tickets or alarms, gate agent actions, or escalate low-confidence cases to a larger model or a human. Pin versions, calibrate thresholds on labelled operator data, and check licence and data residency before production use.

### Open and Self-Hosted

- [Base Labs Decision Models](https://docs.baseten.co/inference/model-apis/decision-models) - Open and hosted System One family for ticket routing with probability thresholds.
- [Clef](https://huggingface.co/Cloudflare/clef) - Apache-2.0 Cloudflare decision models for routing, escalation and guardrail gates.
- [Decision 3.0 (d3)](https://vllm-sr.ai/docs/model-runtime/supported-models/overview/) - Apache-2.0 multimodal decision models served behind a System One API.
- [Drex](https://www.nace.ai/drex) - Decision models for calibrated choice, scoring and next-action selection.
- [GLiDE](https://docs.fastino.ai/concepts/models) - Fastino structured decision models for routing, tool selection and escalation.
- [GLiNER2.5-Decide](https://fastino.ai/models/fastino-models) - Compact Apache-2.0 classifier for caller-supplied labels, CPU and air-gapped use.
- [Kev](https://github.com/jaredpalmer/kev) - Apache-2.0 Jev-compatible decision models for self-hosted calibration work.
- [Laya](https://github.com/NandhaKishorM/laya) - Small Apache-2.0 encoders for pick-one, score and yes-no triage decisions.
- [Liquid AI d1](https://docs.liquid.ai/lfm/models/decision-models) - Hosted and open decision models for routing, triage, guardrails and voice.
- [NVIDIA Nemotron 3.5 Decision](https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents) - Open 8B decision model for routing, triage, policy gates and escalation.
- [Perplexity Decider](https://docs.perplexity.ai/docs/decisions/decisions) - Open and hosted decider for routing, grading, guardrails and span extraction.
- [Strands Decider](https://github.com/strands-labs/strands-decider) - Apache-2.0 deciders with code, training recipes and calibrated escalation.

### Hosted APIs

- [Alibaba Cloud decision-model](https://www.alibabacloud.com/help/en/model-studio/decision-model-stable) - Hosted decision model for ticket routing, moderation and agent routing.
- [Gemini Decision 2](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) - Hosted multimodal decisions for call triage, tool selection and policy checks.
- [Jev](https://typesafe.ai/blog/dont-call-it-a-decision-model) - TypeSafe System One judgments for triage, routing and human-review escalation.
- [Microsoft-Decision-1.1](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/how-to/use-foundry-models-microsoft-decision) - Hosted Foundry decision model for routing, severity and workflow gates.
- [OpenAI Decisions API](https://openai.com/index/decisions-api/) - Hosted predicate, choice and score decisions for routing and escalation.
- [SubQ Snap](https://subq.ai/snap) - Long-context hosted decisions over incident histories, logs and runbooks.

### Decision Benchmarks

- [Artificial Analysis Decision Index](https://artificialanalysis.ai/methodology/decision-index) - Independent decision benchmark with cost and time per task; check version.
- [Decision Index (Hugging Face)](https://huggingface.co/datasets/multimodalart/decision-index-leaderboard) - Open typed-decision leaderboard and kit; qualify version and public score.

## Context Layers, Ontologies and Agent Governance

Enterprise context resources belong here only when they transfer to telecom: OSS/BSS, network operations, standards, private 5G, or agent control. Generic RAG and chatbot tooling stay out.

Inclusion test: for a telco object — site, cell, slice, service, customer, incident — can it say what it means, where the information came from, who may access it, how it was validated, and how it maps to telco standards and systems?

### Build the Semantic Map

- [AWS Context Ontology Accelerator](https://aws.github.io/context-ontology-accelerator/) - Open-source accelerator for AI-assisted ontology induction with human review, built on OWL, RDF and SHACL, stored in a customer-owned knowledge graph and exposed through MCP.
- [LinkML](https://linkml.io/linkml/data/validating-data.html) - Schema language generating JSON Schema, SHACL, RDF and validators.
- [Morph-KGC](https://morph-kgc.readthedocs.io/en/latest/documentation/) - RML engine materializing RDF knowledge graphs from heterogeneous sources.
- [NVIDIA Auto Ontology](https://github.com/NVIDIA/auto-ontology) - Open library that drafts an ontology from schemas, metadata and query history, reconciles definitions across systems, and serves context to agents through MCP, CLI and API. Expert certification remains essential.
- [Ontop](https://github.com/ontop/ontop) - Virtual knowledge graph answering SPARQL over relational databases via ontology mappings.
- [ROBOT](https://robot.obolibrary.org/reason) - Ontology workflow automation for reasoning, validation, reporting and releases.

### Govern and Share Context

- [AWS Context](https://aws.amazon.com/fr/data/context/) - Governed context graph across data, documents and applications, with review policies, access controls and source references for agent answers.
- [Databricks Unity Ontology](https://github.com/unitycatalog/unitycatalog/tree/ontology) - Governed ontology and context layer in Unity Catalog, with MCP/APIs; initial OSS prototype branch.
- [DataHub](https://github.com/datahub-project/datahub) - Metadata graph with lineage, glossary, ownership, policies and agent context delivery.
- [Open Policy Agent](https://www.openpolicyagent.org/docs) - Policy-as-code engine for agent actions, access decisions and audit trails.
- [OpenFGA](https://openfga.dev/docs/concepts) - Relationship-based authorization for fine-grained agent access to network objects.
- [OpenLineage](https://openlineage.io/) - Open lineage standard and libraries for dataset, job and run provenance.
- [OpenShell](https://github.com/ai-openshell/openshell) - CNCF sandbox runtime enforcing agent isolation, credentials and Cedar policies.

### Telco Anchors and Validation

- [Infrahub](https://github.com/opsmill/infrahub) - Graph source of truth for network objects, schema, lineage and versioned change review.
- [pySHACL](https://github.com/RDFLib/pySHACL) - SHACL validator checking RDF context graphs against explicit shape constraints.
- See **Datasets** for the GSMA 3GPP Knowledge Graph and standards corpora.
- See **Agents, RAG and MCP** for NetBox MCP, Batfish and other source-of-truth or validation tools.
- See **Standards and Industry Bodies** for CAMARA, TM Forum, 3GPP and related semantic anchors.

## AIOps and Network Automation

- [HolmesGPT](https://github.com/HolmesGPT/holmesgpt) - LLM agent investigating alerts and root causes in cloud-native stacks.
- [K8sGPT](https://github.com/k8sgpt-ai/k8sgpt) - LLM-powered diagnosis of Kubernetes cluster issues.
- [Keep](https://github.com/keephq/keep) - Open-source AIOps platform for alert correlation and triage.
- [Nephio](https://nephio.org/) - Kubernetes-based intent-driven telco network automation.
- [O-RAN SC Non-RT RIC](https://docs.o-ran-sc.org/en/latest/projects.html) - Non-real-time RIC hosting AI/ML workflows (rApps).

## Testbeds and Research Programs

- [6G Flagship](https://www.6gflagship.com/) - 6G research program including AI-native networking.
- [6G-SANDBOX](https://6g-sandbox.eu) - European 6G experimentation infrastructure.
- [Colosseum](https://colosseum.sites.northeastern.edu/) - Large-scale wireless network emulator for AI/ML and O-RAN experiments.
- [Hexa-X-II](https://hexa-x-ii.eu/) - European 6G flagship project with AI-native network research.
- [POWDER](https://powderwireless.net) - Open, at-scale 5G, O-RAN and edge testbed.

## Standards and Industry Bodies

- [3GPP AI/ML for NR Air Interface](https://www.3gpp.org/technologies/ai-ml-nr) - Release 18 to 20 work on CSI, beam management and positioning.
- [3GPP TS 28.105](https://www.etsi.org/deliver/etsi_ts/128100_128199/128105/19.03.00_60/ts_128105v190300p.pdf) - AI/ML management specification (SA5).
- [AI-RAN Alliance](https://ai-ran.org/) - Industry alliance for AI-for-RAN and AI-on-RAN architectures.
- [CAMARA](https://camaraproject.org/) - Open network APIs, with work on exposing them to AI agents via MCP.
- [ETSI ENI](https://www.etsi.org/technologies/artificial-intelligence-automation/) - Experiential Networked Intelligence and other ETSI AI standards.
- [ETSI ZSM](https://www.etsi.org/technologies/ict-infrastructure-operations/) - Zero-touch network and service management.
- [GSMA Open-Telco LLM Benchmarks](https://www.gsma.com/solutions-and-impact/technologies/artificial-intelligence/open-telco-llm-benchmarks/) - GSMA program behind the telecom LLM benchmarks.
- [IETF MCP for Network Management](https://datatracker.ietf.org/doc/draft-yang-nmrg-mcp-nm/) - Draft on applying MCP to network management.
- [ITU-T FG-AN](https://www.itu.int/en/ITU-T/focusgroups/an/Pages/default.aspx) - Focus group on autonomous networks.
- [Linux Foundation AI & Data](https://lfaidata.foundation/) - Open-source AI and data projects.
- [O-RAN Alliance AI/ML Workflow Specification](https://specifications.o-ran.org/download?id=998) - AI/ML workflow description and requirements for Open RAN.
- [TIP AI/ML Project Group](https://www.telecominfraproject.com/telcoai) - AI/ML for network optimization and automation.
- [TM Forum Autonomous Networks](https://tmforum.org/missions/autonomous-networks) - Autonomy levels and reference architectures.

## Learning

### Surveys and Papers

- [An Introduction to Deep Learning for the Physical Layer](https://arxiv.org/abs/1702.00832) - Foundational paper on end-to-end learned communications.
- [Artificial Intelligence for 5G and 6G Networks: Taxonomy-Based Survey](https://www.mdpi.com/2227-7080/13/12/559) - Survey of AI in mobile networks.
- [Artificial Intelligence in Telecommunications (WEF 2025)](https://reports.weforum.org/docs/WEF_Artificial_Intelligence_in_Telecommunications_2025.pdf) - Industry analysis of AI in telecom.
- [Deep Reinforcement Learning for Radio Resource Allocation: A Survey](https://arxiv.org/abs/2106.00574) - DRL techniques for radio resource management.
- [Large Language Model (LLM) for Telecommunications: A Comprehensive Survey](https://arxiv.org/abs/2405.10825) - Principles, key techniques and opportunities.
- [Large Language Models for Networking](https://arxiv.org/abs/2311.17474) - Applications, enabling techniques and challenges.
- [Large Language Models for Telecom: Forthcoming Impact on the Industry](https://arxiv.org/abs/2308.06013) - Widely cited overview of LLMs in telecom.
- [Network Digital Twin for 6G and Beyond](https://arxiv.org/abs/2506.01609) - End-to-end view of digital twins across network domains.
- [RAN Intelligent Controller: From Open-Source Implementation to Real-World Validation](https://www.sciencedirect.com/science/article/pii/S2405959524000067) - O-RAN RIC AI/ML validation.
- [Solving AI Foundational Model Latency with Telco Infrastructure](https://arxiv.org/abs/2504.03708) - Architectural patterns for telco-hosted AI inference.

### Books

- [AI and Machine Learning for Network and Security Management](https://www.wiley.com/en-us/AI+and+Machine+Learning+for+Network+and+Security+Management-p-9781119835875) - AI for network operations and security (Wiley-IEEE Press).
- [Applications of Machine Learning in Wireless Communications](https://shop.theiet.org/applications-of-machine-learning-in-wireless-communications) - Practical ML use cases for wireless (IET).
- [Artificial Intelligence for Future Networks](https://www.wiley.com/en-us/Artificial+Intelligence+for+Future+Networks-p-9781394227921) - AI/ML in B5G and 6G architectures (Wiley-IEEE Press).
- [Machine Learning and Wireless Communications](https://www.cambridge.org/core/books/machine-learning-and-wireless-communications/7B9232F97E99598A26368EAE323A9AF9) - ML foundations and applications for wireless (Cambridge).
- [Machine Learning for Future Wireless Communications](https://www.wiley.com/en-us/Machine+Learning+for+Future+Wireless+Communications-p-9781119562252) - ML in next-generation wireless systems (Wiley).
- [Wireless Communications and Machine Learning](https://www.cambridge.org/highereducation/books/wireless-communications-and-machine-learning/89C6FA4941FDB08A242870C4A56E4B2B) - Textbook covering deep learning for channel modeling and estimation (Cambridge).

### Courses and Trainings

- [Intel Telco Cloud Technologies](https://www.coursera.org/learn/intel-telco-cloud-technologies) - Telco cloud and AI foundations.
- [Learn Harness Engineering](https://github.com/walkinglabs/learn-harness-engineering) - Harness course for reliable agents; state, scope and verification for network agents.
- [Network Transformation](https://www.coursera.org/learn/network-transformation-101) - Network evolution and AI integration.
- [Sionna Tutorials](https://nvlabs.github.io/sionna/) - Notebooks on learned PHY, ray tracing and link-level simulation.

### Communities, Venues and Challenges

- [GSMA AI Telco Troubleshooting Challenge](https://zindi.world/competitions/the-ai-telco-troubleshooting-challenge) - Competition on LLM-based network troubleshooting.
- [IEEE ComSoc Machine Learning for Communications ETI](https://mlc.committees.comsoc.org) - Community hub for ML in communications.
- [IEEE ComSoc Technology Blog](https://techblog.comsoc.org/category/open-source-telecom-software/) - News on open-source telecom software and AI.
- [IEEE ICMLCN](https://ieee-icmlcn.org/) - Conference on machine learning for communication and networking.
- [IEEE TMLCN](https://www.comsoc.org/publications/journals/ieee-tmlcn) - Journal on machine learning in communications and networking.
- [ITU AI for Good ML Challenges](https://aiforgood.itu.int/machine-learning-challenges/) - Yearly global competitions (formerly the AI/ML in 5G Challenge) with operator-provided problems.

## Commercial Platforms

Vendor offerings, listed for reference. They are not endorsements.

- [Amdocs amAIz](https://www.amdocs.com/products-services/amaiz-suite) - GenAI and agents for CSP operations and customer experience.
- [AWS for Telecom](https://aws.amazon.com/telecom/) - Cloud and AI services for operators.
- [Cisco AI](https://www.cisco.com/site/us/en/solutions/artificial-intelligence/index.html) - AI-driven network operations and security.
- [Ericsson Talk to Your Network](https://www.ericsson.com/en/blog/2025/3/talk-to-your-network-igniting-the-ai-revolution-in-autonomous-networks) - GenAI and agent framework for autonomous networks.
- [Google Cloud for Telecommunications](https://cloud.google.com/solutions/telecommunications) - Cloud and AI solutions, including autonomous network operations.
- [H2O.ai for Telecommunications](https://h2o.ai/solutions/industry/telecommunications/) - AI platform for churn, network optimization and more.
- [LabLabee AI](https://www.lablabee.com/) - Telecom AI assistant for standards and AI-driven testing.
- [Nokia EDA](https://www.nokia.com/blog/automate-everything-how-data-centers-are-embracing-aiops-and-automation/) - Natural-language and agentic AI for network operations.
- [NVIDIA for Telecommunications](https://www.nvidia.com/en-us/industries/telecommunications/) - GPU-accelerated AI for 5G and network automation.
- [Tupl](https://tupl.com/) - AI for telecom network operations.

## Related Lists

- [Awesome 5G](https://github.com/calee0219/awesome-5g) - 5G projects and resources.
- [Awesome LLM](https://github.com/Hannibal046/Awesome-LLM) - Large language model resources.
- [Awesome Machine Learning](https://github.com/josephmisiti/awesome-machine-learning) - ML frameworks and libraries.
- [Awesome Production Machine Learning](https://github.com/EthicalML/awesome-production-machine-learning) - MLOps tools and frameworks.
- [Awesome Telco](https://github.com/ravens/awesome-telco) - Telecom resources and projects.
- [Awesome Telco Cloud](https://github.com/Epoch314/awesome-telco-cloud) - Telco cloud projects and resources.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.
