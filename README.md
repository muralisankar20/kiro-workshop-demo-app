# Poem Agent

An interactive AI-powered poem agent built with the [Strands Agents SDK](https://github.com/strands-agents/sdk-python) and Amazon Bedrock. Ask it for a poem on any topic, optionally providing a URL for inspiration, and it will craft one for you.

## Prerequisites

- **Python 3.10+**
- **AWS account** with access to Amazon Bedrock and the `us.amazon.nova-2-lite-v1:0` model enabled
- **AWS credentials** configured in your environment (e.g. via `aws configure`, environment variables, or an IAM role)

## Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/muralisankar20/kiro-workshop-demo-app.git
   cd kiro-workshop-demo-app
   ```

2. **Create and activate a virtual environment** (recommended)

   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Linux/macOS
   # .venv\Scripts\activate   # Windows
   ```

3. **Install dependencies**

   ```bash
   pip install strands-agents strands-agents-tools
   ```

4. **Configure AWS credentials**

   Make sure your environment has valid AWS credentials with Bedrock access. The simplest options:

   ```bash
   # Option A: AWS CLI profile
   aws configure

   # Option B: Environment variables
   export AWS_ACCESS_KEY_ID=<your-access-key>
   export AWS_SECRET_ACCESS_KEY=<your-secret-key>
   export AWS_REGION=us-east-1
   ```

   > **Note:** Ensure the `us.amazon.nova-2-lite-v1:0` model is enabled in your AWS account. You can enable it in the [Amazon Bedrock console](https://console.aws.amazon.com/bedrock/) under **Model access**.

## Running the Agent

```bash
python example-strands-poem-agent.py
```

You will see an interactive prompt:

```
Poem Agent - Enter 'quit' to exit
--------------------------------------------------

What would you like a poem about?
```

### Example Prompts

- `Write a short poem about the ocean`
- `Write a poem about Kiro autonomous agent based on the information on https://kiro.dev/autonomous-agent/`
- `Write a haiku about coffee`

Type `quit`, `exit`, or `q` to exit the agent.

## How It Works

| Component | Description |
|-----------|-------------|
| **Strands Agent** | Orchestrates the conversation loop and tool usage |
| **BedrockModel** | Calls Amazon Bedrock (Nova 2 Lite) for text generation |
| **word_count tool** | Custom tool that counts words in a given text |
| **http_request tool** | Built-in Strands tool that fetches web pages so the agent can use online content for inspiration |

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `NoCredentialError` | Run `aws configure` or set `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` environment variables |
| `AccessDeniedException` | Ensure the Nova 2 Lite model is enabled in your Bedrock console |
| `ModuleNotFoundError` | Run `pip install strands-agents strands-agents-tools` |
