# Build an AI Chatbot with Amazon Bedrock

**Project Link:** [View Project](http://nextwork.ai/projects/aws-genai-bedrock-chatbot)

**Author:** Abhinav Barat  
**Email:** ab3299@cornell.edu


## Introducing Today's Project

Creating a simple system to deploy an AI-powered chatbot by foundational models accessed via AWS Bedrock.

---

### Key tools and concepts

The key tools I learned about was Amazon Bedrock, which is a foundry of foundation models, and CloudShell, which is a native terminal inside Bedrock to run scripts and code integrated with Bedrock-native models. I learned how to implement a simple chatbot inside Bedrock's environment, and I learned about implementing guardrails to prevent harmful queries by users, and the importance of building in guardrails into LLM-based projects.

---

### Challenges and wins

This project took me approximately 1 hour.

---

## Discovering Amazon Bedrock

In this step, I'm going to explore Amazon Bedrock's foundational models and chat with nova 2 lite.

![Image](Amazon-Bedrock/AI-Chatbot/images/fig1.jpg)

---

### Understanding Foundation Models

A foundation model is a model pre-trained on a large volume of data, allowing users to apply the model to numerous use cases. Amazon Bedrock allows users to pick and choose models based on their needs. 

---

## Chatting with an AI Model

I sent a prompt asking Nova 2 Lite to explain in 3 sentences what cloud computing is. I'd say the response was what I expected, in terms of output style/structure and output information.

![Image]()

---

## Writing My First AI API Call

I'm going to use AWS CloudShell to send an API call to Nova 2 Lite.

![Image]()

---

### Understanding the Converse API

The messages list contains the user field and the content field, which contains the query for the model.

---

## Running the Bedrock Script

The AI gave a 2 sentence response to the cloud computing question, and the response came from the nova 2 lite model, which was called via API call from the python script we wrote.

![Image]()

---

## Building a Multi-Turn Chatbot

We are going to add a system prompt and build a conversation loop to convert the current project into a chatbot.

### System Prompt and Inference Parameters

The system prompt sets the stage for what the conversation will be about and how the LLM should respond. infereConfig configures a few things: temperature controls how varied and creative the answer should be; topP filters word choices, and maxTokens sets the max response length.

![Image]()

---

## Adding Guardrails for Responsible AI

We are adding guardrails to prevent misuse of the chatbot and filter out unwanted topics from user queries.

![Image]()

---

### Testing Content Safety

I tested the guardrail by implementing it into the chatbot loop code, and then querying the bot by asking it to output harmful content, and the guardrail successfully blocked the query, outputting a warning and failure of desired output.

![Image]()

---

## Project Wrap-Up

Thank you!

---

