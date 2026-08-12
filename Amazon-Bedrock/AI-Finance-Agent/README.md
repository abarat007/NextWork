# AI Finance Agent with Amazon Bedrock

**Project Link:** [View Project](http://nextwork.ai/projects/aws-genai-bedrock-agent)

**Author:** Abhinav Barat  
**Email:** ab3299@cornell.edu

---

## Introducing Today's Project!

We are assembling an end-to-end AI Agent to analyze financial trends, results, and outcomes using Amazon Bedrock as the base and Cloudshell for python development and model implementation.

### Key services and concepts

I learned how to store data in an S3 bucket and upload it into a Bedrock AI Agent's context. I also learned how to work with custom Code Interpreter, and handle IAM roles to build and debug the AI agent so that it can securely handle and analyze external data. 

### Challenges and wins

The project took me 2 hours.

---

### Understanding foundation models

A foundation model is a model that is trained on an enormous amount of data, allowing users to apply its capabilities to numerous projects and use-cases. Amazon Nova 2 Lite is a light-weight model that enables seamless agentic usage for text, video, and image agents.

---

### Discovering Bedrock Agents

Agents have the capability to execute code, call API's and analyze results during a workflow. They have the dynamic capabilities to shift logical workflows depending upon the state of the agent at any project step. 

---

## Creating the AI Finance Agent

We are going to use Bedrock Agent to create a personal finance advisor agent, which will output insights and answer queries about my finances.

---

### Crafting the agent instructions

I instructed the agent to analyze the spending data and provide insights on the expenses and suggest budgets. Prompt engineering matters because it gives LLMs context on the topic of interest when the agent runs, allowing it to draw knowledge from a bucket of knowledge that is set via the system prompt.

---

## Analyzing Spending Data with Code Interpreter

We are going to upload a transactions csv file and run it through the agent to get actionable insights. 

---

### How Code Interpreter processed the data

It processed the csv data and categorized each expenditure with final $ totals.

---

## Iterating on Agent Instructions with Traces

We asked the agent to be more precise with final numbers, and being more specific with how we want to break down the percentages by category. 

---

## Enabling Cross-Session Agent Memory

We are adding memory to the agent so that users can use the agent over an extended period of time, without the agent starting over and over with a fresh memory. Cross-session memory is important for an AI agent because it enables the agent to have context on a user's situation, wants, and needs without having to re-learn that context again and again.

---

### Session summarization vs full history

Session summarization saves a snapshot of the information synthesized during a session, so that it can be applied to the next user session.

---

### Testing cross-session recall

It remembered the csv data and all the context associated with it, which allowed the agent to seamlessly answer the question without requiring me to re-upload any data or any additional information about the transactions data. 

---

## Wrapping Up

Thanks!



