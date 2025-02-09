# What can AI Tasks Be Used For?

Integrating Liferay to AI with **low code** approach. 

AI Tasks can be used for example to integrate Liferay functionalities or workflows to AI or to external AI orchestrators like [n8n](https://n8n.io). 

The AI Task can be accessed through a single REST endpoint `/o/ai-tasks/v1.0/generate/{externalReferenceCodeOfTheAITask}`.

## Example use cases:
* Create chatbots
* Add AI based translation capabilities to Liferay pages, display templates or applications
* Add AI summarization capabilities to Liferay pages, display templates or applications
* Add image/content generation  capabilities to Liferay pages, display templates or applications
* Create RAG chatbots grounded to local Liferay semantic search or for example to Google Search
* Integrate to 3rd party (AI) orchestrators
* Integrate Liferay workflows to AI
* Chat interfaces: extend and create your own nodes and AI function callbacks (tools) to operate with Liferay services directly from the AI Task workflow. For example, create a tool for users to manipulate their user account properties through a chat prompt or a tool to create contents based on chat prompt

# How Does It Work - TL;DR Version

The process is straightforward:
1. Create an AI Task with the provided AI Tasks Admin app
1. Consume the task through AI Tasks `generate` endpoint

 An example text payload `Please tell me a joke` for a task with external reference code `sampleJokingChatbotUsingVertexAI`:

```
curl -X 'POST' \
  'http://localhost:8080/o/ai-tasks/v1.0/generate/sampleJokingChatbotUsingVertexAI' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/json' \
  -H 'x-csrf-token: kPNn0CrS' \
  -d '{
  "input": {
"text": "Please tell me a joke"}
}'
```

If everything was set up correctly, the response, with debug on, should look something like this:

```
{
  "debugInfo": {
    "1": {
      "userMessage": "Please tell me a joke",
      "executionTime": "1921ms",
      "inputTokenCount": 21,
      "systemMessage": "You are a polite assistant and try to help people as good as you can.",
      "finishReason": "STOP",
      "totalTokenCount": 72,
      "outputTokenCount": 51
    }
  },
  "output": {
    "text": "Why did the golfer wear two pants? Because he's afraid he might get a \"Hole-in-one.\" \n\nThis is a classic punny joke!  Let me know if you'd like to hear another one. 😊"
  },
  "took": "1921ms"
}
```

# System Requirements

* Liferay DXP 7.4
* LLM service/account set up

AI Tasks has been built and tested with U128. At least U128 is recommended if building RAG solutions grounding on Liferay semantic search, because of that version+ having the OpenAI and Vertex AI embeddings support. 

# How To Setup - TL;DR Version

1. Have a DXP bundle. U128+ recommended
1. Deploy the AI Tasks modules
1. Set up the LLM API:
   1. [Set up local Ollama](https://ollama.com)
   1. Set up HuggingFace
   1. [Get OpenAI API key](https://platform.openai.com/docs/overview)
   1. [Set up Vertex AI in development environment](https://cloud.google.com/vertex-ai/docs/start/cloud-environment). gcloud CLI is required.
1. Navigate to AI Tasks Admin app in the _Applications_ menu
1. Create a new or import an AI Tasks from our [samples](./samples)
1. If using imported tasks, set up the API keys and other necessary information in the task nodes
1. Use the chat preview in the AI Tasks admin to test the workflow
1. Integrate to the task through REST API. See the [local API test page](http://localhost:8080/o/api?endpoint=http://localhost:8080/o/ai-tasks/v1.0/openapi.json)

# LLM Support
AI Tasks is using [LangChain4J](https://docs.langchain4j.dev) for LLM integration.

Currently supported language models are:

* [HuggingFace Chat Models](https://docs.langchain4j.dev/integrations/language-models/hugging-face/)
* [Ollama Chat Models](https://docs.langchain4j.dev/integrations/language-models/ollama)
* [OpenAI Chat Models](https://docs.langchain4j.dev/integrations/language-models/open-ai/)
* [Google Gemini Chat Models](https://docs.langchain4j.dev/integrations/language-models/google-ai-gemini)

Image models:
* [OpenAI Dall-E](https://docs.langchain4j.dev/integrations/image-models/dall-e)
* [Google Imagen](https://docs.langchain4j.dev/integrations/image-models/imagen)

# Extension Points

Currently there are 3 extension points:
* Nodes
* Tools
* Chat model listeners

See the [SPI module](https://github.com/peerkar/ai-tasks/tree/main/liferay-workspace/modules/ai-tasks-spi/src/main/java/fi/soveltia/liferay/aitasks/spi/task).

# AI Task Components 
(Coming soon)

# Configuration Reference
(Coming soon)

