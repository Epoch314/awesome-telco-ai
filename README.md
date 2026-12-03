# Awesome Telco AI

A curated list of Telco AI ecosystem projects and resources.

- [Awesome Squared](#awesome-squared)
- [Resources](#resources)
  * [Books](#books)
  * [Courses](#courses)
  * [Hands-on Trainings](#hands-on-trainings)
  * [Papers](#papers)
  * [Research Projects](#research-projects)
  * [Blogs and Websites](#blogs-and-websites)
- [Open Source and Commercial Projects](#open-source-and-commercial-projects)
  * [Telecom-Specific LLMs](#telecom-specific-llms)
  * [RAG and Knowledge Systems](#rag-and-knowledge-systems)
  * [O-RAN AI/ML Projects](#o-ran-aiml-projects)
  * [Conversational AI Frameworks](#conversational-ai-frameworks)
- [Datasets and Benchmarks](#datasets-and-benchmarks)
  * [GSMA Open-Telco LLM Benchmarks](#gsma-open-telco-llm-benchmarks)
  * [Training Datasets](#training-datasets)
- [AI Tools and Frameworks](#ai-tools-and-frameworks)
- [AIOps and Network Automation](#aiops-and-network-automation)
  * [Vendor Solutions](#vendor-solutions)
  * [Open Source Solutions](#open-source-solutions)
- [Products and Platforms](#products-and-platforms)
- [Industry Initiatives](#industry-initiatives)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>


## Awesome Squared

  - [Awesome LLM](https://github.com/Hannibal046/Awesome-LLM) - A curated list of Large Language Model resources
  - [Awesome NLP](https://github.com/keon/awesome-nlp) - A curated list of Natural Language Processing resources
  - [Awesome Machine Learning](https://github.com/josephmisiti/awesome-machine-learning) - A curated list of ML frameworks, libraries and software
  - [Awesome Deep Learning](https://github.com/ChristosChristofidis/awesome-deep-learning) - A curated list of deep learning tutorials, projects and communities
  - [Awesome 5G](https://github.com/calee0219/awesome-5g) - Awesome lists about 5G projects
  - [Awesome Telco](https://github.com/ravens/awesome-telco) - A curated list of telco resources and projects
  - [Awesome Telco Cloud](https://github.com/LesFacilitateurs/awesome-telco-cloud) - A curated list of Telco Cloud ecosystem projects and resources
  - [Awesome Production Machine Learning](https://github.com/EthicalML/awesome-production-machine-learning) - A curated list of MLOps tools and frameworks

## Resources

### Books

  - [Artificial Intelligence in Wireless Communications](https://www.wiley.com/en-us/Artificial+Intelligence+in+Wireless+Communications-p-9781119695028) - AI/ML techniques for wireless network optimization
  - [Machine Learning for Future Wireless Communications](https://www.wiley.com/en-us/Machine+Learning+for+Future+Wireless+Communications-p-9781119562252) - ML applications in next-generation wireless systems
  - [Deep Learning for Wireless Communications](https://www.cambridge.org/core/books/deep-learning-for-wireless-communications/5B0E7D6C8F4B6B8C9A1D2E3F4G5H6I7J) - Deep learning methods for communication systems
  - [AI and Machine Learning for Network and Security Management](https://www.wiley.com/en-us/AI+and+Machine+Learning+for+Network+and+Security+Management-p-9781119837404) - AI for network operations and security
  - [5G System Design: Architectural and Functional Considerations](https://www.wiley.com/en-us/5G+System+Design%3A+Architectural+and+Functional+Considerations+and+Long+Term+Research-p-9781119425120) - Includes AI/ML integration in 5G
  - [Machine Learning and Wireless Communications](https://www.cambridge.org/core/books/machine-learning-and-wireless-communications/7B9232F97E99598A26368EAE323A9AF9) - Machine learning foundations and applications for wireless systems
  - [Machine Learning and Cognitive Computing for Mobile Communications and Wireless Networks](https://www.oreilly.com/library/view/machine-learning-and/9781119640363/) - ML and cognitive computing methods for mobile communications
  - [Applications of Machine Learning in Wireless Communications](https://shop.theiet.org/applications-of-machine-learning-in-wireless-communications) - Practical ML approaches and use cases for wireless communications

### Courses

  - [AI For Everyone](https://www.coursera.org/learn/ai-for-everyone) - Andrew Ng's foundational AI course
  - [Machine Learning Specialization](https://www.coursera.org/specializations/machine-learning-introduction) - Stanford/DeepLearning.AI ML fundamentals
  - [Deep Learning Specialization](https://www.coursera.org/specializations/deep-learning) - DeepLearning.AI deep learning course
  - [Network Transformation](https://www.coursera.org/learn/network-transformation-101) - Network evolution and AI integration
  - [Intel Telco Cloud Technologies](https://www.coursera.org/learn/intel-telco-cloud-technologies) - Telco cloud and AI foundations

### Hands-on Trainings

  - [Hugging Face NLP Course](https://huggingface.co/learn/nlp-course) - Practical NLP with transformers
  - [Google Cloud AI Training](https://cloud.google.com/training/machinelearning-ai) - Google Cloud AI/ML training paths
  - [AWS Machine Learning Training](https://aws.amazon.com/training/learn-about/machine-learning/) - AWS ML certification paths
  - [LabLabee Telco GenAI Introduction](https://www.lablabee.com/catalog-items/introduction-to-telco-generative-artificial-intelligence) - Introduction to Telco Generative Artificial Intelligence

### Papers

  - [TelecomGPT: A Framework to Build Telecom-Specific Large Language Models](https://arxiv.org/abs/2407.09424) - First dedicated telecom LLM framework
  - [TeleQnA: A Benchmark Dataset to Assess Large Language Models Telecommunications Knowledge](https://arxiv.org/abs/2310.15051) - 10,000 MCQ benchmark for telecom LLMs
  - [Enhancing Communication Networks with Artificial Intelligence](https://www.mdpi.com/2673-8732/5/1/1) - AI applications in network optimization
  - [Artificial Intelligence for 5G and 6G Networks: Taxonomy-Based Survey](https://www.mdpi.com/2227-7080/13/12/559) - Comprehensive survey of AI in mobile networks
  - [Solving AI Foundational Model Latency with Telco Infrastructure](https://arxiv.org/abs/2504.03708) - Architectural patterns for Telco-based AI deployment
  - [The Impact of Artificial Intelligence on Network Optimization in Telecommunications](https://www.researchgate.net/publication/384664972) - AI-driven network optimization
  - [RAN Intelligent Controller (RIC): From Open-Source Implementation to Real-World Validation](https://www.sciencedirect.com/science/article/pii/S2405959524000067) - O-RAN RIC AI/ML validation
  - [Artificial Intelligence in Telecommunications (WEF White Paper 2025)](https://reports.weforum.org/docs/WEF_Artificial_Intelligence_in_Telecommunications_2025.pdf) - Industry analysis on AI in telecoms
  - [An Introduction to Deep Learning for the Physical Layer](https://arxiv.org/abs/1702.00832) - Foundational deep learning methods for wireless communications
  - [DeepMIMO: A Generic Deep Learning Dataset for Millimeter Wave and Massive MIMO Applications](https://arxiv.org/abs/1902.06435) - Standardized dataset for learning-based mmWave/MIMO research
  - [Sionna: An Open-Source Library for Next-Generation Physical Layer Research](https://arxiv.org/abs/2203.11854) - Open-source simulation library for end-to-end learning-based PHY
  - [Deep Reinforcement Learning for Radio Resource Allocation and Management in Next Generation Heterogeneous Wireless Networks: A Survey](https://arxiv.org/abs/2106.00574) - Survey of DRL techniques for radio resource management
  - [Network Digital Twin for 6G and Beyond: An End-to-End View Across Multi-Domain Network Ecosystems](https://arxiv.org/abs/2506.01609) - Digital twins for multi-domain 6G network optimization and operations

### Research Projects

  - [GSMA Open-Telco LLM Benchmarks](https://www.gsma.com/solutions-and-impact/technologies/artificial-intelligence/open-telco-llm-benchmarks/) - Industry-first LLM evaluation framework for telecom
  - [O-RAN AI/ML Framework](https://docs.o-ran-sc.org/en/latest/projects.html) - AI/ML workflow modules for O-RAN
  - [ETSI ENI (Experiential Networked Intelligence)](https://www.etsi.org/technologies/experiential-networked-intelligence) - AI-based network management standards
  - [Khalifa University 6G Research Center](https://www.ku.ac.ae/6g-research-center) - TelecomGPT and Open-Telco Knowledge Graph development
  - [Hexa-X](https://hexa-x.eu/) - European 6G flagship project with AI-native network research
  - [6G Flagship](https://www.6gflagship.com/) - 6G research program including AI/ML-native networking
  - [Colosseum](https://colosseum.net) - Large-scale wireless network emulator for AI/ML and O-RAN experiments
  - [POWDER](https://powderwireless.net) - Open, at-scale 5G/O-RAN and edge testbed for research experiments
  - [6G-SANDBOX](https://6g-sandbox.eu) - European 6G experimentation infrastructure with AI-native network trials

### Blogs and Websites

  - [GSMA AI Solutions](https://www.gsma.com/solutions-and-impact/technologies/artificial-intelligence/) - GSMA AI initiatives and resources
  - [IEEE ComSoc Technology Blog - Open Source Telecom](https://techblog.comsoc.org/category/open-source-telecom-software/) - News on open source telecom and AI
  - [TMForum AI in Telecommunications](https://inform.tmforum.org/topics/artificial-intelligence-ai) - Artificial Intelligence (AI) and Autonomous Networks
  - [Ericsson AI in Networks](https://www.ericsson.com/en/ai/ai-in-networks) - Ericsson's AI/ML network solutions
  - [Nokia Bell Labs AI Research](https://www.nokia.com/bell-labs/research/air-lab/) - Nokia AI research and innovation
  - [Hugging Face Open-Telco LLM Blog](https://huggingface.co/blog/otellm/gsma-benchmarks) - GSMA Open-Telco LLM benchmarks updates

## Open Source and Commercial Projects

### Telecom-Specific LLMs

  - [Tele-LLMs](https://github.com/Ali-maatouk/Tele-LLMs) - Open-source LLMs (1B-8B params) specialized for telecommunications from Yale University
  - [TelecomGPT](https://arxiv.org/html/2407.09424v1) - First telecom-specific LLM from Khalifa University 6G Centre
  - [Telco-RAG](https://github.com/netop-team/Telco-RAG) - Specialized RAG framework for 3GPP documents
  - [LabLabee AI Ask](https://www.lablabee.com/lablabee-ai-ask) - Instant answers from complex telecom standards (3GPP, ETSI, O-RAN Alliance, IETF, GSMA...) and vendor documentation

### RAG and Knowledge Systems

  - [Telco-RAG](https://github.com/netop-team/Telco-RAG) - RAG framework with dual-stage query enhancement for 3GPP documents
  - [RAGFlow](https://github.com/infiniflow/ragflow) - Open-source RAG engine with Agent capabilities (applicable to telecom)
  - [LlamaIndex](https://github.com/run-llama/llama_index) - Data framework for LLM applications with RAG support

### O-RAN AI/ML Projects

  - [O-RAN SC AI/ML Framework](https://docs.o-ran-sc.org/en/latest/projects.html) - Stand-alone AI/ML workflow modules for O-RAN
  - [NIST O-RAN Testbed Automation](https://github.com/usnistgov/O-RAN-Testbed-Automation) - Automation tool for 5G O-RAN testbed deployment with xApps
  - [OpenRAN Gym](https://openrangym.com) - Open toolbox for O-RAN data collection and reinforcement learning experiments
  - [Open AI Cellular](https://openaicellular.org) - Open framework for AI-driven cellular RAN control and experimentation
  - [ONOS RIC Python Apps](https://github.com/onosproject/onos-ric-python-apps) - Python xApps for ONOS RIC including PCI and MLB
  - [FlexRIC](https://github.com/openaicellular/flexric) - Open-source near-RT RIC and xApp SDK for O-RAN experiments
  - [sdran-in-a-box](https://github.com/onosproject/sdran-in-a-box) - Reference deployment tooling for ONOS SD-RAN experimentation

### Conversational AI Frameworks

  - [Rasa](https://rasa.community/) - Open source conversational AI with advanced NLU and dialogue management
  - [DeepPavlov](https://deeppavlov.ai/) - Open source framework for production-ready chatbots and NLP
  - [Botpress](https://github.com/botpress/botpress) - Open source platform for building conversational AI
  - [Microsoft Bot Framework](https://github.com/microsoft/botframework-sdk) - Comprehensive framework for enterprise bots

## Datasets and Benchmarks

### GSMA Open-Telco LLM Benchmarks

  - [TeleQnA](https://github.com/netop-team/TeleQnA) - A Benchmark dataset for evaluating telecommunications knowledge of large language models
  - [MM-Telco](https://arxiv.org/abs/2511.13131) - Benchmarks and Multimodal Large Language Models for Telecom Applications
  - [TeleYAML](https://huggingface.co/datasets/NetoAISolutions/NetBench) - Intent-to-Configuration evaluation dataset
  - [TeleLogs](https://arxiv.org/abs/2507.21974) - Root-Cause Analysis and network troubleshooting on 5G data
  - [TeleMath](https://huggingface.co/datasets/netop/TeleMath) - Quantitative engineering reasoning and problem-solving

### Training Datasets

  - [3GPP-TSG](https://huggingface.co/datasets/rasoul-nikbakht/TSpec-LLM) - Curated samples from official 3GPP documents
  - [Tele-Data](https://github.com/Ali-maatouk/Tele-LLMs) - Comprehensive telecom dataset from arXiv, 3GPP standards, Wikipedia, and Common Crawl
  - [5G APIs - 3GPP](https://forge.3gpp.org/rep/all/5G_APIs) - OpenAPI Specification Files for 3GPP 5G Core Network
  - [ETSI NFV API Tests](https://forge.etsi.org/rep/nfv/api-tests) - NFV API conformance test specifications
  - [DeepMIMO](https://deepmimo.net/) - Channel dataset for deep learning in mmWave and massive MIMO systems
  - [DeepSig RFML Datasets (RadioML)](https://www.deepsig.ai/datasets/) - RF machine learning datasets (e.g., modulation classification)
  - [OpenCelliD](https://opencellid.org/) - Global cell tower database for geolocation and mobility analytics
  - [Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) - Common benchmark dataset for telecom churn modeling

## AI Tools and Frameworks

  - [TensorFlow](https://www.tensorflow.org/) - Google's end-to-end open source ML platform
  - [PyTorch](https://pytorch.org/) - Facebook's open source ML framework
  - [ONNX](https://onnx.ai/) - Open Neural Network Exchange for model interoperability
  - [Hugging Face Transformers](https://huggingface.co/docs/transformers) - State-of-the-art NLP library
  - [LangChain](https://github.com/langchain-ai/langchain) - Framework for developing LLM-powered applications
  - [MLflow](https://mlflow.org/) - Platform for ML lifecycle management
  - [Kubeflow](https://www.kubeflow.org/) - ML toolkit for Kubernetes
  - [Ray](https://www.ray.io/) - Unified framework for scaling AI workloads
  - [Sionna](https://github.com/NVlabs/sionna) - Open-source library for learning-based communication system research
  - [ns3-ai](https://github.com/hust-diangroup/ns3-ai) - Integration layer to connect ns-3 simulations with AI/RL training loops
  - [Flower](https://flower.ai) - Federated learning framework for privacy-preserving AI across operators and sites
  - [NVIDIA FLARE](https://github.com/NVIDIA/NVFlare) - Federated learning platform for cross-silo collaboration in telecom

## AIOps and Network Automation

### Vendor Solutions

  - [Ericsson TTYN (Talk to Your Network)](https://www.ericsson.com/en/blog/2025/3/talk-to-your-network-igniting-the-ai-revolution-in-autonomous-networks) - Gen AI, AIOps, and AI agent framework for autonomous networks
  - [Nokia EDA AIOps](https://www.nokia.com/blog/automate-everything-how-data-centers-are-embracing-aiops-and-automation/) - Natural language + agentic AI for network issue resolution
  - [Google Cloud Network AIOps](https://cloud.google.com/blog/topics/telecommunications/the-autonomous-network-operations-framework-for-csps) - Autonomous Network Operations framework for CSPs
  - [H2O.ai for Telecommunications](https://h2o.ai/solutions/industry/telecommunications/) - AI platform for telecom use cases
  - [Cisco AI Solutions](https://www.cisco.com/site/us/en/solutions/artificial-intelligence/index.html) - AI-driven network operations and security

### Open Source Solutions

  - [AI in the Linux Foundation](https://lfaidata.foundation/projects/) - Linux Foundation platform for Open Source Innovation in Artificial Intelligence and Data
  - [O-RAN SC Non-RT RIC](https://docs.o-ran-sc.org/en/latest/projects.html) - Non-real-time RAN Intelligent Controller with AI/ML
  - [Agentic AI Foundation](https://aaif.io/) - Advance the adoption of leading open source AI projects
  - [Nephio](https://nephio.org/) - Kubernetes-based open-source telco automation project for intent-driven network operations
  - [HolmesGPT](https://github.com/robusta-dev/holmesgpt) - LLM agent for investigating alerts and finding root causes across cloud-native stacks
  - [Keep](https://github.com/keephq/keep) - Open-source AIOps platform for alert ingestion, correlation, and AI-assisted triage
  - [K8sGPT](https://github.com/k8sgpt-ai/k8sgpt) - LLM-powered diagnosis of Kubernetes cluster issues
  - [telco-network-configuration](https://github.com/bubbleran/telco-network-configuration) - Agentic AI workflow for recommending RAN cell-site configuration parameters

## Products and Platforms

  - [LabLabee AI Test](https://www.lablabee.com/lablabee-ai-test) - Full-Lifecycle Testing, from Design to Insights
  - [H2O.ai Telecom Solutions](https://h2o.ai/solutions/industry/telecommunications/) - AI platform for churn prediction, network optimization
  - [Tupl](https://tupl.com/) - AI for telecom network operations
  - [NVIDIA AI Enterprise for Telecom](https://www.nvidia.com/en-us/industries/telecommunications/) - GPU-accelerated AI for 5G and network automation
  - [AWS for Telecom](https://aws.amazon.com/telecom/) - Cloud and AI services for telecom industry
  - [Google Cloud for Telecommunications](https://cloud.google.com/solutions/telecommunications) - Cloud + AI solutions for telecom operators
  - [NVIDIA Aerial](https://developer.nvidia.com/industries/telecommunications/ai-aerial) - GPU-accelerated RAN and AI-RAN software platform
  - [Amdocs amAIz Suite](https://www.amdocs.com/products-services/amaiz-suite) - Enterprise GenAI and agents for CSP operations and customer experience

## Industry Initiatives

  - [GSMA Foundry AI](https://www.gsma.com/solutions-and-impact/technologies/artificial-intelligence/) - GSMA AI initiatives including Open-Telco LLM
  - [TIP AI/ML Project Group](https://www.telecominfraproject.com/telcoai) - AI/ML for network optimization and automation
  - [AI-RAN Alliance](https://ai-ran.org/) - Industry alliance accelerating AI for RAN and AI-RAN architectures
  - [TM Forum Autonomous Networks](https://tmforum.org/missions/autonomous-networks) - Industry program defining autonomy levels and reference architectures
  - [Linux Foundation AI & Data](https://lfaidata.foundation/) - Open source AI projects and collaboration
  - [ETSI ENI](https://www.etsi.org/technologies/experiential-networked-intelligence) - Experiential Networked Intelligence standards
  - [ITU AI for Good](https://aiforgood.itu.int/) - UN AI initiatives including telecom applications
  - [O-RAN Alliance AI/ML Workgroup](https://specifications.o-ran.org/download?id=998) - AI/ML specifications for Open RAN
  - [3GPP SA5 AI/ML](https://www.etsi.org/deliver/etsi_ts/128100_128199/128105/19.03.00_60/ts_128105v190300p.pdf) - AI/ML management specifications (3GPP and ETSI)
  - [ETSI ZSM](https://www.etsi.org/technologies/zero-touch-network-service-management) - Zero-touch Network and Service Management specifications
  - [ITU-T Focus Group on Autonomous Networks (FG-AN)](https://www.itu.int/en/ITU-T/focusgroups/an/Pages/default.aspx) - Global collaboration on autonomous networks and AI-native telecom
