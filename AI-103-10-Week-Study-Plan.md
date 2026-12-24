# 10-Week Microsoft AI-103 Certification Study Plan

> **Target:** Microsoft Certified: Azure AI Apps and Agents Developer Associate  
> **Exam:** AI-103  
> **Study cadence:** Monday–Saturday, approximately 90 minutes per day  
> **Duration:** 10 weeks (60 study sessions)  
> **Primary outcome:** Prepare for AI-103 and build an enterprise-oriented AI portfolio project.

---

## Important exam details — verify before booking

This plan is based on Microsoft's published AI-103 certification page and study guide, checked on **25 December 2026**. Microsoft can revise exam objectives, learning paths, prices and product names.

- Certification: [Azure AI Apps and Agents Developer Associate](https://learn.microsoft.com/en-us/credentials/certifications/azure-ai-apps-and-agents-developer-associate/)
- Exam code: **AI-103**
- Exam duration currently listed: **100 minutes**
- Exam level: **Intermediate**
- Microsoft describes the expected candidate as an AI engineer/developer with Python application development experience and familiarity with general AI, generative AI and Azure.
- The Philippines-localized certification page currently displays **US$83**. The final amount is determined by the exam region and shown during Pearson VUE checkout. Check the price again before paying.
- Microsoft recommends registering with a **personal Microsoft account** so the credential history is not tied to an employer or school account.
- Microsoft role-based certifications generally require annual renewal; renewal is available online at no cost.

**Official references:**
- [Certification and exam details](https://learn.microsoft.com/fil-ph/credentials/certifications/azure-ai-apps-and-agents-developer-associate/)
- [AI-103 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-103)
- [Microsoft Credentials — renewal](https://learn.microsoft.com/en-us/credentials/certifications/renew-your-microsoft-certification)

> **Important correction:** Use the current AI-103 study guide as the source of truth. Do not rely on older AI-102 course notes or old exam-weight summaries.

---

## 1. Program overview

![10-week AI-103 roadmap](assets/ai103-roadmap.png)

### Weekly rhythm

| Day | Focus | Typical activity |
|---|---|---|
| Monday | Learn | New concepts and Microsoft Learn modules |
| Tuesday | Learn | Continue concepts; take notes |
| Wednesday | Build | Small guided implementation |
| Thursday | Build | Extend and test the implementation |
| Friday | Apply | Add the skill to the portfolio project |
| Saturday | Review | Practice questions, recap and self-assessment |
| Sunday | Rest / catch up | No new topic unless catching up |

### Daily time budget (90 minutes)

| Activity | Time |
|---|---:|
| Microsoft Learn / technical reading | 25 min |
| Hands-on coding | 40 min |
| Notes and recall | 15 min |
| Practice questions | 10 min |
| **Total** | **90 min** |

If a lab requires more than 40 minutes, finish it in the next session rather than rushing through it.

---

## 2. AI-103 exam domains

Microsoft's study guide lists the following ranges. The chart uses the midpoint of each range only to make the relative emphasis easier to visualize; it is **not** a promise of the exact number of questions.

![AI-103 exam domain weights](assets/ai103-exam-domains.png)

| Exam domain | Published range |
|---|---:|
| Plan and manage an Azure AI solution | 25–30% |
| Implement generative AI and agentic solutions | 30–35% |
| Implement computer vision solutions | 10–15% |
| Implement text analysis solutions | 10–15% |
| Implement information extraction solutions | 10–15% |

**Study priority:** Spend the most effort on generative AI/agents and planning, managing, securing and monitoring Azure AI solutions. Do not skip the smaller domains.

Source: [AI-103 official study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-103).

---

# 3. Daily curriculum

## Week 1 — Python and Azure AI foundations

**Objective:** Prepare the development environment and gain enough Python and Azure familiarity to work through AI examples.

| Day | Assignment | Deliverable |
|---|---|---|
| Monday | Install Python, VS Code, Git and Azure CLI. Review Python syntax, variables, collections and control flow. | Working development environment |
| Tuesday | Study functions, classes, modules, packages, virtual environments and exception handling. | Small Python application |
| Wednesday | Learn HTTP, REST APIs, JSON, environment variables and API authentication. | API integration exercise |
| Thursday | Review Azure subscriptions, resource groups, regions, resource providers, identity and access concepts. | Azure environment notes |
| Friday | Explore Microsoft Foundry projects, models, deployments and the Foundry portal. | First Foundry project or documented walkthrough |
| Saturday | Build a small Python application that calls a deployed model; handle errors and configuration safely. | Working AI chat prototype |
| Sunday | Rest or catch up. | — |

**Resources**
- [Python documentation](https://docs.python.org/3/tutorial/)
- [Python on Microsoft Learn](https://learn.microsoft.com/en-us/training/modules/python-create-first/)
- [Azure architecture and services learning path](https://learn.microsoft.com/en-us/training/paths/azure-fundamentals-describe-azure-architecture-services/)
- [Microsoft Foundry documentation](https://learn.microsoft.com/en-us/azure/ai-foundry/)

**Week 1 exit check**
- [ ] Can create and activate a Python virtual environment.
- [ ] Can call a REST API and parse JSON.
- [ ] Can explain subscriptions, resource groups and regions.
- [ ] Can describe the purpose of a Foundry project and model deployment.

## Week 2 — Planning and managing Azure AI solutions

**Objective:** Learn to select, configure, secure, monitor and manage Azure AI services.

| Day | Assignment | Deliverable |
|---|---|---|
| Monday | Compare large language models, small language models and multimodal models. Match models to tasks and constraints. | Model selection matrix |
| Tuesday | Study Foundry services, model deployments, quotas, capacity, rate limits and deployment choices. | Deployment plan |
| Wednesday | Learn Microsoft Entra ID concepts, role-based access control, managed identities and secret management. | Secure access design |
| Thursday | Study networking, scaling, cost controls, reliability and application configuration. | Infrastructure notes |
| Friday | Study responsible AI, content safety, prompt injection risks, safeguards and human approval. | Safety checklist |
| Saturday | Design the architecture for the Enterprise AI Knowledge Assistant portfolio project. | Architecture diagram and short design note |
| Sunday | Rest or catch up. | — |

**Resources**
- [AI-103 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-103)
- [Microsoft Foundry documentation](https://learn.microsoft.com/en-us/azure/ai-foundry/)
- [Azure identity documentation](https://learn.microsoft.com/en-us/entra/identity/)
- [Azure Well-Architected Framework](https://learn.microsoft.com/en-us/azure/well-architected/)

**Week 2 exit check**
- [ ] Can choose a model based on task, quality, latency and cost.
- [ ] Can explain deployment, quota and rate-limit considerations.
- [ ] Can explain managed identity and least-privilege access.
- [ ] Can identify safety, monitoring and cost controls for an AI app.

## Week 3 — Generative AI application development

**Objective:** Build applications that use generative AI models reliably.

| Day | Assignment | Deliverable |
|---|---|---|
| Monday | Understand tokens, context windows, temperature and other generation parameters. | Model configuration notes |
| Tuesday | Study system instructions, user prompts, prompt templates and prompt engineering. | Reusable prompt library |
| Wednesday | Implement structured outputs and schema-constrained JSON responses. | Structured API response |
| Thursday | Implement tool/function calling and connect a model to a safe mock business API. | AI tool integration |
| Friday | Study evaluation concepts: relevance, groundedness, quality, safety and hallucination detection. | Evaluation test cases |
| Saturday | Add generative AI functionality to the portfolio project; document configuration and error handling. | Functional AI application |
| Sunday | Rest or catch up. | — |

**Resources**
- [AI-103 certification learning page and training paths](https://learn.microsoft.com/en-us/credentials/certifications/azure-ai-apps-and-agents-developer-associate/)
- [Azure OpenAI documentation](https://learn.microsoft.com/en-us/azure/ai-services/openai/)
- [Microsoft Foundry documentation](https://learn.microsoft.com/en-us/azure/ai-foundry/)

**Week 3 exit check**
- [ ] Can explain tokens and context-window constraints.
- [ ] Can write and test system and user prompts.
- [ ] Can request structured output and validate it.
- [ ] Can describe tool calling and evaluate model responses.

## Week 4 — Retrieval-Augmented Generation (RAG)

**Objective:** Build an assistant that answers questions using a controlled enterprise knowledge source.

| Day | Assignment | Deliverable |
|---|---|---|
| Monday | Learn embeddings, vector representations, similarity and semantic retrieval. | Embedding exercise |
| Tuesday | Study Azure AI Search indexes, fields, vector fields and indexers. | Search index design |
| Wednesday | Implement document ingestion, text extraction, chunking and indexing. | Document ingestion pipeline |
| Thursday | Implement vector search and hybrid search; compare retrieval results. | Retrieval API |
| Friday | Connect retrieved content to a model and require grounded answers with source references. | RAG pipeline |
| Saturday | Add source citations and test the assistant with a representative question set. | Working document assistant |
| Sunday | Rest or catch up. | — |

**Resources**
- [Azure AI Search documentation](https://learn.microsoft.com/en-us/azure/search/)
- [Vector search overview](https://learn.microsoft.com/en-us/azure/search/vector-search-overview)
- [Hybrid search overview](https://learn.microsoft.com/en-us/azure/search/hybrid-search-overview)
- [RAG solution guidance](https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview)

**Week 4 exit check**
- [ ] Can explain chunking and embedding trade-offs.
- [ ] Can distinguish vector, keyword, semantic and hybrid search.
- [ ] Can trace a question through retrieval, prompt construction and generation.
- [ ] Can test whether citations actually support the answer.

## Week 5 — AI agent development

**Objective:** Move from a simple chatbot to an agent that can use tools and knowledge sources.

| Day | Assignment | Deliverable |
|---|---|---|
| Monday | Understand agent instructions, goals, tools, conversation state and boundaries. | Agent design |
| Tuesday | Create a basic agent using the current Foundry agent development workflow. | Working agent |
| Wednesday | Implement tool calling with a small, controlled custom function. | Agent with a tool |
| Thursday | Connect the RAG retrieval capability to the agent. | Knowledge-enabled agent |
| Friday | Study conversation history, state management, memory and context limits. | Stateful agent |
| Saturday | Build an agent that answers questions and performs a safe, controlled business operation. | Functional agent prototype |
| Sunday | Rest or catch up. | — |

**Resources**
- [Develop AI apps and agents on Azure](https://learn.microsoft.com/en-us/credentials/certifications/azure-ai-apps-and-agents-developer-associate/)
- [Microsoft Foundry agents documentation](https://learn.microsoft.com/en-us/azure/ai-foundry/agents/)

**Week 5 exit check**
- [ ] Can explain the difference between a chatbot and an agent.
- [ ] Can define a tool schema and validate tool inputs.
- [ ] Can connect an agent to retrieval.
- [ ] Can constrain tools and prevent unauthorized actions.

## Week 6 — Advanced agents and orchestration

**Objective:** Understand orchestration, human oversight, evaluation and operational monitoring.

| Day | Assignment | Deliverable |
|---|---|---|
| Monday | Study orchestration patterns and when multiple agents are justified. | Workflow diagram |
| Tuesday | Prototype a multi-agent workflow with clearly separated responsibilities. | Multi-agent prototype |
| Wednesday | Implement approval gates and human oversight for consequential actions. | Approval mechanism |
| Thursday | Study tracing, token usage, latency, errors and dependency failures. | Observability plan |
| Friday | Study safety evaluation, agent quality and failure analysis. | Evaluation suite |
| Saturday | Improve the portfolio agent and test timeouts, invalid tool calls and incomplete context. | Hardened prototype |
| Sunday | Rest or catch up. | — |

**Resources**
- [AI-103 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-103)
- [Microsoft Foundry documentation](https://learn.microsoft.com/en-us/azure/ai-foundry/)
- [Azure Monitor documentation](https://learn.microsoft.com/en-us/azure/azure-monitor/)

**Week 6 exit check**
- [ ] Can explain when multi-agent orchestration is useful and when it is unnecessary.
- [ ] Can implement a human approval step.
- [ ] Can trace a failed agent run.
- [ ] Can evaluate agent behavior with repeatable test cases.

## Week 7 — Computer vision and multimodal solutions

**Objective:** Understand visual inputs, multimodal reasoning and related Azure AI capabilities.

| Day | Assignment | Deliverable |
|---|---|---|
| Monday | Study image analysis, image understanding and visual input handling. | Image analysis exercise |
| Tuesday | Explore object detection and visual recognition concepts. | Detection prototype or documented lab |
| Wednesday | Learn OCR and extracting text from images. | OCR exercise |
| Thursday | Explore multimodal models and question answering grounded in image content. | Image question-answering prototype |
| Friday | Review the vision-related AI-103 objectives, including image/video generation and editing concepts where listed in the current guide. | Domain notes |
| Saturday | Add a visual/document-image analysis feature to the portfolio project. | Integrated vision feature |
| Sunday | Rest or catch up. | — |

**Resources**
- [AI-103 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-103)
- [Azure AI Vision documentation](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/)
- [Microsoft Foundry documentation](https://learn.microsoft.com/en-us/azure/ai-foundry/)

**Week 7 exit check**
- [ ] Can distinguish OCR from image understanding.
- [ ] Can identify when a multimodal model is appropriate.
- [ ] Can explain how to ground visual answers in evidence.
- [ ] Can identify the relevant services from an exam scenario.

## Week 8 — Text analysis and speech

**Objective:** Understand text and speech processing, including how these capabilities can be integrated into AI applications.

| Day | Assignment | Deliverable |
|---|---|---|
| Monday | Study language detection, sentiment analysis and key phrase extraction. | Text analysis API |
| Tuesday | Study named entity recognition and personally identifiable information detection. | Entity extraction exercise |
| Wednesday | Explore text classification and custom text analysis concepts. | Classification prototype |
| Thursday | Learn speech-to-text and text-to-speech workflows. | Speech integration |
| Friday | Study speech translation and audio-enabled agent interactions. | Voice assistant prototype |
| Saturday | Integrate a relevant text or speech feature into the portfolio project. | Enhanced assistant |
| Sunday | Rest or catch up. | — |

**Resources**
- [Azure AI Language documentation](https://learn.microsoft.com/en-us/azure/ai-services/language-service/)
- [Azure AI Speech documentation](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/)
- [AI-103 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-103)

**Week 8 exit check**
- [ ] Can distinguish sentiment analysis, key phrase extraction and entity recognition.
- [ ] Can explain speech-to-text and text-to-speech.
- [ ] Can identify when to use a language service versus a generative model.
- [ ] Can explain privacy and data-handling considerations.

## Week 9 — Information extraction and document processing

**Objective:** Process enterprise documents and extract structured, grounded information.

| Day | Assignment | Deliverable |
|---|---|---|
| Monday | Study Azure AI Document Intelligence and document processing scenarios. | Document extraction API |
| Tuesday | Implement OCR and document layout analysis. | Layout extraction |
| Wednesday | Extract tables, fields and key-value pairs. | Structured document data |
| Thursday | Study Azure Content Understanding and multimodal extraction workflows. | Content extraction workflow |
| Friday | Connect extracted content to the RAG ingestion pipeline. | Improved knowledge ingestion |
| Saturday | Complete an end-to-end document processing workflow and test difficult documents. | Document intelligence feature |
| Sunday | Rest or catch up. | — |

**Resources**
- [Azure AI Document Intelligence](https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/)
- [Azure AI Content Understanding](https://learn.microsoft.com/en-us/azure/ai-services/content-understanding/)
- [AI-103 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-103)

**Week 9 exit check**
- [ ] Can explain OCR, layout extraction and field extraction.
- [ ] Can choose an appropriate document processing approach.
- [ ] Can produce structured output for downstream applications.
- [ ] Can connect document extraction to RAG and agent workflows.

## Week 10 — Exam preparation and final review

**Objective:** Identify knowledge gaps, review the official skills measured and decide whether you are ready to schedule the exam.

| Day | Assignment | Deliverable |
|---|---|---|
| Monday | Review planning, model selection, deployment, security, monitoring and management. | Domain 1 review |
| Tuesday | Review generative AI, RAG, agents, tools and orchestration. | Domain 2 review |
| Wednesday | Review computer vision and multimodal workflows. | Domain 3 review |
| Thursday | Review text analysis and information extraction. | Domains 4–5 review |
| Friday | Take the official practice assessment; classify incorrect answers by objective. | Weakness report |
| Saturday | Revisit weak areas, use the exam sandbox and decide whether to schedule. | Exam readiness decision |
| Sunday | Rest. | — |

**Resources**
- [AI-103 certification page and practice assessment](https://learn.microsoft.com/en-us/credentials/certifications/azure-ai-apps-and-agents-developer-associate/)
- [Official AI-103 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/ai-103)
- [Microsoft exam sandbox](https://learn.microsoft.com/en-us/credentials/certifications/exam-sandbox)

**Do not book solely because the 10 weeks are over.** Book when you can explain the exam objectives, complete hands-on tasks and consistently perform well on practice assessments.

---

# 4. Portfolio project — Enterprise AI Knowledge Assistant

Build one project throughout the 10 weeks instead of creating disconnected demos.

![Enterprise AI Knowledge Assistant reference architecture](assets/portfolio-architecture.png)

### Suggested technology stack

| Component | Technology |
|---|---|
| Web UI | React + TypeScript |
| Application API | ASP.NET Core |
| AI service / SDK exercises | Python |
| AI platform | Microsoft Foundry |
| Retrieval | Azure AI Search |
| Source documents | Azure Blob Storage |
| Hosting | Azure Container Apps |
| Monitoring | Azure Application Insights |

This is a learning architecture, not a mandatory Microsoft reference architecture. Validate service availability, current SDKs, security and pricing before deploying.

### Features to implement

- [ ] Upload and process enterprise documents.
- [ ] Extract document text and metadata.
- [ ] Generate embeddings and index document chunks.
- [ ] Search using keyword, vector and hybrid retrieval.
- [ ] Answer questions with grounded source citations.
- [ ] Create an agent that can call controlled tools.
- [ ] Add access control and audit logging.
- [ ] Add human approval for consequential actions.
- [ ] Monitor response quality, latency, errors and token usage.
- [ ] Add repeatable evaluation tests.

### Suggested project milestones

| Target | Milestone |
|---|---|
| End of Week 2 | Architecture and secure development environment |
| End of Week 3 | Basic generative AI application |
| End of Week 4 | RAG pipeline |
| End of Week 5 | Tool-enabled agent |
| End of Week 6 | Orchestration, safety and monitoring |
| End of Week 7–9 | Vision, text and document extraction capabilities |
| End of Week 10 | Documented, demo-ready portfolio project |

---

# 5. Daily progress tracker

Use the following checklist to track the 60 study sessions. Mark a day complete only after finishing its assignment and recording what you learned.

### Week 1 — Python and Azure foundations
- [ ] Monday
- [ ] Tuesday
- [ ] Wednesday
- [ ] Thursday
- [ ] Friday
- [ ] Saturday

### Week 2 — Planning and managing Azure AI
- [ ] Monday
- [ ] Tuesday
- [ ] Wednesday
- [ ] Thursday
- [ ] Friday
- [ ] Saturday

### Week 3 — Generative AI applications
- [ ] Monday
- [ ] Tuesday
- [ ] Wednesday
- [ ] Thursday
- [ ] Friday
- [ ] Saturday

### Week 4 — RAG and enterprise search
- [ ] Monday
- [ ] Tuesday
- [ ] Wednesday
- [ ] Thursday
- [ ] Friday
- [ ] Saturday

### Week 5 — AI agent development
- [ ] Monday
- [ ] Tuesday
- [ ] Wednesday
- [ ] Thursday
- [ ] Friday
- [ ] Saturday

### Week 6 — Advanced agents and orchestration
- [ ] Monday
- [ ] Tuesday
- [ ] Wednesday
- [ ] Thursday
- [ ] Friday
- [ ] Saturday

### Week 7 — Computer vision and multimodal
- [ ] Monday
- [ ] Tuesday
- [ ] Wednesday
- [ ] Thursday
- [ ] Friday
- [ ] Saturday

### Week 8 — Text analysis and speech
- [ ] Monday
- [ ] Tuesday
- [ ] Wednesday
- [ ] Thursday
- [ ] Friday
- [ ] Saturday

### Week 9 — Information extraction
- [ ] Monday
- [ ] Tuesday
- [ ] Wednesday
- [ ] Thursday
- [ ] Friday
- [ ] Saturday

### Week 10 — Exam preparation
- [ ] Monday
- [ ] Tuesday
- [ ] Wednesday
- [ ] Thursday
- [ ] Friday
- [ ] Saturday

---

# 6. Exam readiness checklist

Before booking AI-103, verify that you can:

- [ ] Explain the five official exam domains.
- [ ] Select appropriate Foundry models and services for a scenario.
- [ ] Configure deployments, identity, security and monitoring.
- [ ] Build a generative AI application using Python.
- [ ] Implement RAG and choose appropriate retrieval strategies.
- [ ] Build agents that use tools, knowledge and conversation state.
- [ ] Explain orchestration and human approval patterns.
- [ ] Implement or select appropriate computer vision capabilities.
- [ ] Implement text analysis and speech workflows.
- [ ] Extract structured information from documents.
- [ ] Evaluate AI quality, safety, groundedness and operational performance.
- [ ] Complete the official practice assessment and review every weak area.

---

# 7. Budget and exam booking

The Philippines-localized Microsoft certification page currently displays **US$83** for AI-103. The price can change, and the final price at Pearson VUE checkout is authoritative.

| Item | Budget |
|---|---:|
| Microsoft Learn training | Free |
| Practice assessment | Free |
| Exam | Check current Philippines checkout price |
| Azure labs | Variable; use budgets and delete unused resources |
| Optional paid course | Not required |

**Useful links**
- [AI-103 certification — Philippines](https://learn.microsoft.com/fil-ph/credentials/certifications/azure-ai-apps-and-agents-developer-associate/)
- [Schedule through Pearson VUE](https://learn.microsoft.com/en-us/credentials/certifications/)
- [Azure pricing calculator](https://azure.microsoft.com/en-us/pricing/calculator/)
- [Azure cost management](https://learn.microsoft.com/en-us/azure/cost-management-billing/)

---

# 8. Career positioning after certification

A useful career progression to target:

```mermaid
flowchart TD
    A["Senior Software Engineer"] --> B["AI Application Engineer"]
    B --> C["AI Solutions Engineer"]
    C --> D["AI Solutions Architect"]
    A --> E["AI Platform / Cloud Developer"]
    E --> C
```

The certification is one part of the evidence. Your portfolio should show that you can design, build, secure, evaluate, deploy and operate AI applications.

## Recommended next certification

After AI-103, consider **[Azure AI Cloud Developer Associate (AI-200)](https://learn.microsoft.com/en-us/credentials/certifications/azure-ai-cloud-developer-associate/)** if you want to deepen your backend, containerization, Azure data, messaging, monitoring and production deployment skills.

Do not study for AI-103 and AI-200 at the same time. Complete the first certification and assess your target job descriptions before choosing the next one.

---

## Personal study notes

Use this section as a running journal.

### Week 1 notes
_Write your questions, blockers and lessons here._

### Week 2 notes
_Write your questions, blockers and lessons here._

### Week 3 notes
_Write your questions, blockers and lessons here._

### Week 4 notes
_Write your questions, blockers and lessons here._

### Week 5 notes
_Write your questions, blockers and lessons here._

### Week 6 notes
_Write your questions, blockers and lessons here._

### Week 7 notes
_Write your questions, blockers and lessons here._

### Week 8 notes
_Write your questions, blockers and lessons here._

### Week 9 notes
_Write your questions, blockers and lessons here._

### Week 10 notes
_Write your questions, blockers and lessons here._

---

**Plan review date:** 25 December 2026  
**Primary exam:** AI-103  
**Target duration:** 10 weeks  
**Primary learning source:** Microsoft Learn  
**Primary practical outcome:** Enterprise AI Knowledge Assistant
