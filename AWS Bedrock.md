Amazon Bedrock

# What is AWS Bedrock?

Amazon Bedrock is a serverless AWS service that lets you build, customize, and scale generative AI applications and agents using a single API—without managing GPUs or underlying infrastructure.

## Core capabilities

- **Model access & routing:** Switch between 100+ foundation and open-weight models—such as Amazon Nova, Amazon Ergo, Anthropic Claude, DeepSeek, Meta's Llama, OpenAI models, and xAI Grok—through unified runtime APIs (including Converse, Invoke, Messages, and Responses). It also supports smart routing, prompt caching, and batch inference to trim cost and latency.
- **Data grounding & customization:** Connect models to private documents via Knowledge Bases (managed Retrieval-Augmented Generation, or RAG), automate document processing with Bedrock Data Automation, and adapt models using fine-tuning, continued pre-training, or distillation.
- **AI agents:** Build and deploy multi-step agents (including via Amazon Bedrock AgentCore) that reason, call tools/APIs, and interact with external systems.
- **Security & governance:** Enforce content filters, topic blocks, PII redaction, and grounding checks with Guardrails, alongside AWS IAM/VPC controls, encryption, and zero-operator access defaults.
- **Evaluation & prototyping:** Compare models, manage prompts, and test workflows in playgrounds (or no-code tools like PartyRock) before wiring them into services like S3, Lambda, or SageMaker.

**What are the available models with in Amazon Bedrock**
The Amazon Nova models are available in Amazon Bedrock:

- **Nova Micro:** A text-only model offering the lowest latency responses at very low cost, ideal for applications requiring fast processing of text inputs
- **Nova Lite:** A cost-effective multimodal model that rapidly processes image, video, and text inputs, suitable for interactive and high volume applications
- **Nova Pro:** A highly capable multimodal model balancing accuracy, speed, and cost for a wide range of tasks, including video summarization and software development
- **Nova Premier:** The most advanced multimodal model for complex tasks and model distillation the enables creation of specialized versions of other Nova models
- **Nova Canvas:** A cost-effective image generation model that creates professional-grade images from text or image prompts, with built-in editing features and safety controls
- **Nova Reel:** A video generation model that creates high-quality videos from text and images, and offers control over visual style, pacing, and camera motion
- **Nova Sonic:** A state-of-the-art speech model that enables real-time, human-like voice conversations with low latency and support for expressive voices

In addition, the **Amazon Titan family of FMs** are available in Amazon Bedrock and have been trained on AWS curated datasets.
