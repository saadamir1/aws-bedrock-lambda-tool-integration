# AWS Bedrock + Lambda Tool Integration (Claude 3 Sonnet)

This demo shows how an AWS Bedrock model (Claude 3 Sonnet) can automatically call
a Lambda function as an external **tool** to fetch real-time data during a
conversation — implementing the “LLM + Tools” pattern.

---

## 🧠 Key Concepts

| Feature                | Description                                                                                                 |
| ---------------------- | ----------------------------------------------------------------------------------------------------------- |
| **Tool Specification** | A JSON schema (`toolSpec`) describing the Lambda’s name, purpose, and expected input.                       |
| **Automatic Tool Use** | The model uses the tool automatically when needed (`toolChoice: auto`).                                     |
| **Lambda Invocation**  | The Python script detects a `toolUse` block in Claude’s response, calls the Lambda, and sends results back. |
| **Chained Reasoning**  | Claude combines the real data with reasoning to give a natural final answer.                                |

---

## ⚙️ Flow Overview

1. Define a tool spec (`getWeather`) describing the Lambda input schema.
2. Send Claude a natural query like:
   > “What’s the weather in Islamabad?”
3. If it decides to use the tool, it returns a `toolUse` block with lat/lon.
4. The script:
   - Invokes the Lambda (`getWeather`)
   - Sends the tool result back to Claude
5. Claude integrates the real data and responds conversationally.

---
