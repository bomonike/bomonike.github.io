---
layout: post
date: "2026-12-30"
lastchange: "v049 gemma @ai-providers.md"
url: "https://bomonike.github.io/ai-providers"
file: "ai-providers"
title: "AI Providers"
excerpt: "Let's get to know the benchmarks AI companies use to compare each others' versions."
tags: [ai, benchmarks]
comments: true
created: "2024-12-28"
mathjax: true
---
<i>{{ page.excerpt }}</i>
{% include l18n.html %}
{% include _toc.html %}

AI (Artificial Intelligence) is the latest tech Gold Rush.
The richest countries, richest billionaires, and largest companies in the world are all investing heavily
toward a "winner take all" dominance.

## AI Vendors and their LLM Brands

<table border="1" cellpadding="4" cellspacing="0">
<tr><th>Country</th><th>Vendor</th><th>LLM brand</th><th><a href="#Clients">Clients</a></th></tr>
<tr valign="top"><td>China</td><td>Alibaba</td><td>Qwen</td></tr>
<tr valign="top"><td>US</td><td>ai21 (Allen AI)</td><td><a target="_blank" href="https://allenai.org/olmo">Olmo</a></td></tr>
<tr valign="top"><td>-</td><td>aion-labs</td><td>aion-2.0</td></tr>
<tr valign="top"><td>US</td><td>Amazon</td><td>Nova</td></tr>
<tr valign="top"><td>US</td><td>Anthropic</td><td><a target="_blank" href="https://bomonike.github.io/anthropic-claude/">Claude</a></td><td><a target="_blank" href="https://claude.ai/new">WebChat</a></td></tr>
<tr valign="top"><td>US</td><td>Apple</td><td>MM1, ReALM</td><td><a href="#Apple">fm CLI</a></td></tr>
<tr valign="top"><td>China</td><td>Baidu</td><td>Ernie</td></tr>
<tr valign="top"><td>China</td><td>Bytedance</td><td>seed</td></tr>
<tr valign="top"><td>China</td><td>Cerebras</td><td>-</td></tr>
<tr valign="top"><td>France</td><td>Cohere</td><td>-</td></tr>
<tr valign="top"><td>-</td><td>Contexual</td><td>-</td></tr>
<tr valign="top"><td>China</td><td>DeepSeek</td><td>R1,R2,V3</td><td><a target="_blank" href="https://chat.deepseek.com">WebChat</a></td></tr>
<tr valign="top"><td>US</td><td>ElevenLabs</td><td>-</td></tr>
<tr valign="top"><td>-</td><td>FAL</td><td>-</td></tr>
<tr valign="top"><td>US</td><td><a target="_blank" href="#Fireworks.ai">Fireworks.ai</a></td><td>KwaiKAT-Coder</td></tr>
<tr valign="top"><td>-</td><td>Florian</td><td><a target="_blank" href="https://open.substack.com/pub/robotic/p/latest-open-artifacts-14-nvidias">Parakeet 3</a></td><td> speech-to-text</td></tr>
<tr valign="top"><td>US</td><td>Google</td><td>Gemini public, Gemma local</td><td><a target="_blank" href="https://www.youtube.com/watch?v=nov9uoIQt6g&pp=ugUEEgJlbg%3D%3D">Remy, Antigravity IDE</a></td></tr>
<tr valign="top"><td>US</td><td>IBM</td><td>granite</td></tr>
<tr valign="top"><td>-</td><td>Jina</td><td>-</td></tr>
<tr valign="top"><td>US</td><td>Proton</td><td>Lumo</td></tr>
<tr valign="top"><td><a target="_blank" href="https://lumo.proton.me/guest">WebChat</a></td><td>-</td><td><a target="_blank" href="https://www.youtube.com/watch?v=5RIQw_Fdxzg">VIDEO</a>: privacy1</td></tr>
<tr valign="top"><td>-</td><td><a target="_blank" href="https://leonardo.ai">Leonardo.ai</a></td><td>-</td><td>img & video gen using Alibaba's video model</td></tr>
<tr valign="top"><td>US</td><td>Meta</td><td>Llama, <a href="#Muse">Muse Spark</a></td><td>Instagram</td></tr>
<tr valign="top"><td>US</td><td>Microsoft</td><td>Phi</td></tr>
<tr valign="top"><td>Singapore</td><td><a target="_blank" href="https://www.minimax.io/news/minimax-m2">MiniMax</a></td><td>M2, Hailuo, Speech</td></tr>
<tr valign="top"><td>France</td><td>Mistral</td><td>Medium, Large</td></tr>
<tr valign="top"><td>-</td><td>Moonshot</td><td><a target="_blank" href="https://www.kimi.com/">Kimi</a></td></tr>
<tr valign="top"><td>-</td><td>Morph</td><td>Morph</td></tr>
<tr valign="top"><td>US</td><td>NVIDIA</td><td><a target="_blank" href="https://research.nvidia.com/labs/nemotron/Nemotron-3/">Nemotron</a></td></tr>
<tr valign="top"><td>-</td><td>nousresearch</td><td>hermes-llama</td></tr>
<tr valign="top"><td>US</td><td>OpenAI</td><td>GPT</td><td><a target="_blank" href="https://chatgpt.com">ChatGPT</a>, OpenClaw, Cursor</td><td>Largest context length of 2m for highest price.</td></tr>
<tr valign="top"><td>-</td><td><a target="_blank" href="https://perplexity.ai/">Perplexity.ai</a></td><td>Sonar</td><td>Comet browser</td></tr>
<tr valign="top"><td>US, Paris</td><td><a target="_blank" href="https://poolside.ai/">poolside.ai</a></td><td><a target="_blank" href="https://poolside.ai/blog/introducing-laguna-xs2-m1">laguna</a></td><td>pool</td><td>Free on OpenRouter</td></tr>
<tr valign="top"><td>-</td><td>prime-intellect</td><td>intellect-3</td><td>-</td></tr>
<tr valign="top"><td>-</td><td><a target="_blank" href="https://reka.ai">reka.ai</a></td><td>reka-edge/flash</td><td>-</td></tr>
<tr valign="top"><td>China</td><td>Tencent</td><td>Hy3</td></tr>
<tr valign="top"><td>-</td><td>Together.ai</td><td>-</td></tr>
<tr valign="top"><td>US</td><td>Starlink(xAI)</td><td><a href="#Grok">Grok</a></td></tr>
<tr valign="top"><td>US</td><td><a target="_blank" href="https://mimo.xiaomi.com/">Xiaomi</a></td><td><a target="_blank" href="https://mimo.xiaomi.com/index#blog">mimo</a></td></tr>
<tr valign="top"><td>China</td><td><a target="_blank" href="https://www.z.ai/">Z.Ai (Zhipu)</a></td><td>glm</td><td><a target="_blank" href="https://chat.z.ai/">Webchat</a></td></tr>
</table>

Andromeda commodity futures market

Devstral



<a href="Clients"></a>

## Clients to Access

* CLI on Terminal
* IDE GUI app (VSCode add-in, etc.)
* Website
* API access provides a way to <strong>batch</strong> work at discounted pricing.

* <a target="_blank" href="https://www.linkedin.com/labs/crosscheck/">LinkedIn's CrossCheck</a> provides a prompt UI that goes to two different LLMs so you can compare (crosscheck).

<a name="Models"></a>

## PROTIP: Model API Availability

This is an analysis of major AI models and techniques to programmatically make API calls from your local machine.

<a target="_blank" href="https://res.cloudinary.com/dcajqrroq/image/upload/v1778005873/ai-providers-flow_bjhjn0.png"><img alt="ai-providers-flow.png/pptx" src="https://res.cloudinary.com/dcajqrroq/image/upload/v1778005873/ai-providers-flow_bjhjn0.png" /></a>

This applies to locally run models running behind a local <strong>firewall</strong>.

The first to market in 2023 was the <strong>OpenAI</strong> API accessing its <strong>Codex</strong> model in it own cloud service. Today, some use OpenAI's model to <strong>evaluate</strong> code generated by other models.

The OpenAI API client can also be used to access other clouds simply by changing the <strong>API and endpoint URL</strong> such as to <strong>NVIDIA's NIM cloud</strong>'s <strong>Nemotron</strong> models. 

NVIDIA also hosts in its AI cloud services, other provider's models, such as IBM, Meta, and others.
Some are offered <strong>free</strong>, albeit for limited rates.

OpenAI's API client can also emulate <strong>xAI's API</strong> as if Grok models are called using xAI's own API client. Training with conversations on Twitter make Grok the most conversational and up-to-date, as well as least sychophantic on sensitive subjects. But it's not available free nor locally.

OpenAI's API client can also emulate the <strong>Claude</strong> API client accessing the Anthropic AI cloud. But remember that using API cloud emulation eats token the same rate BUT adds <strong>latency from compatibility layer overhead</strong> and loses Anthropic-native capabilities such as top_k, metadata, etc. That may cause subtle behavioral differences. The very latest model may not be available.

Claude's models are currently recognized as best for prose and coding. 
Clude's cloud and client tools require a <strong>$100/month</strong> subscription, but also allow access to other models, some for <strong>free</strong>. 
This strategy has resulted in Anthropic making billions.

The DeepSeek model on DeepSeek's cloud is 30 times less expensive than Claude, so someone created a <strong>Proxy</strong> service that routes Claude API calls to DeepSeek's cloud service. Yes, that is a security concern so I recommend <strong>blocking</strong> it. BTW, AFAIK, none of these services provide for two-way client certificates to ensure that services are who they say they are.

DeepSeek and other models from China, such as Alibaba's <strong>Qwen</strong>, have been accused of being based on data <strong>distilled</strong> from Claude. So it's smaller. There is still doubt about whether one can trust model providers with  proprietary data. So for <strong>privacy</strong>, organizations created a shortage of Mac Minis to run behind an in-house firewall.

<strong>Google's</strong> models were trained from all the books it has been scanning for decades, along with YouTube and searches. Google has one of the first APIs to their <a target="_blank" href="https://bomonike.github.io/ai-benchmarks/">top-ranked LLMs</a>. Google also open-sourced the Gemini models in its cloud as <strong>Gemma4</strong> models for being <strong>pulled</strong> inside the <strong>firewall</strong> to as local models run, at no cost, via the <strong>Ollama</strong> service.

You can individually go to the websites of DeepSeek, Qwen, Kimi, Mistral, and others to download models to run in <strong>privacy</strong> offline, and program API calls to each, separately.

OpenAI's API can simplify access to the <strong>OpenRouter.ai</strong> gateway service enables a single API (and <a target="_blank" href="https://openrouter.ai/chat">chat</a>) interface to use LLMs from 60+ authors, including <a target="_blank" href="https://openrouter.ai/docs/guides/get-started/free-models-router-playground">free</a> <a target="_blank" href="https://openrouter.ai/openrouter/free/api">models</a> and even <strong>AWS</strong> and its vast cloud Bedrock SageMaker ecosystem.

<strong>OpenRouter</strong> provides pass-through billing to abstract away the complexity of managing separate accounts, authentication, and billing to 370 models from 60+ providers. It can automatically route requests to the <strong>fastest or cheapest provider</strong>, including 30 free models. It provides a common security, observability, and tracing interface, which allows for easy A/B testing and comparison between different models. For that, it takes a 5.5% fee when you buy credits. However, this may limit the speed of access and impose usage limits to free LLMs. 

OpenAI was hosted exclusively in Microsoft's <strong>Azure cloud</strong> until April 2026 when it also appeared among models Amazon makes available on its <strong>AWS cloud</strong>.

There are now <a target="_blank" href="https://pinggy.io/blog/best_ai_llm_routers_openrouter_alternatives/">several LLM routers</a>:
   * https://router.orq.ai/ analyzes each prompt and routes it to the most cost-effective among its 413 models among 25 providers who meet quality requirements. It operates in Singapore, APAC, Europe, US to satisfy data sovereignty laws. My program orq-models.py needed to use tricky CSS tricks to obtain a list of 413 models.
   * https://ngrok.ai
   <br /><br />

<hr />

<a name="Capabilities"></a>

## Capabilities

* Files
* Text (translation)
* Image (search, reverse search, .png, .jpg, etc.)
* Speech
* Audio (.mp3)
* Video (.mp4)
<br /><br />


<a name="Apple"></a>

## Apple foundation model

<a target="_blank" href="https://www.youtube.com/watch?v=c2DoWnnK8eQ/">VIDEO</a>: In MacOS 27 Golden Gate <a target="_blank" href="https://developer.apple.com/videos/play/wwdc2026/334/">launched on September 28, 2026</a>, Apple provides its own 3-billion-parameter foundation model LLM accessed by Apple's "fm" CLI and Python SDK to process AI on-Device AI. The LLM is considered tiny context for slow response text-only processing.

1. <a target="_blank" href="https://www.macworld.com/article/673697/what-version-of-macos-can-my-mac-run.html">macOS compatibility checker</a>. machines from 2019.
   All M-series Macs are compatible with Apple Intelligence-powered features. AI-powered Siri voice features, such as more expressive voice and advanced dictation, require M3 and at least 12GB RAM.

1. Upgrade to Golden Gate
1. Agree to terms:
   ```
   sudo fm license
   ```
   Response "command is not found", you're likely not upgraded to v27.

1. For a list of commands & examples:
   ```
   fm
   ```
   <pre>
   Apple Foundation Models CLI
   &nbsp; 
   USAGE
     % fm <command> [options]
   &nbsp; 
   COMMANDS
       available     Check model availability                               ⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣠⠞⠛⠳⣄⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
       chat          Start an interactive chat session                      ⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⢀⣀⣿⡀⠀⢀⣽⣀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
       count-tokens  Count tokens in a prompt or instructions               ⠀⠀⠀⠀⠀⠀⠀⠀⠀⣀⣤⠴⠚⠋⢁⡼⠛⠛⠛⢧⡈⠙⠓⠦⣤⣀⠀⠀⠀⠀⠀⠀⠀⠀⠀
       license       Show and agree to the Legal Notice & Terms             ⢠⡶⠒⠲⣦⣠⡴⠞⠋⠉⠀⠀⠀⣴⠟⠀⠀⠀⠀⠀⠹⣆⠀⠀⠀⠈⠙⠲⠦⣄⣠⠖⠒⢦⡀
       respond       Generate a response to a prompt                        ⢿⡀⠀⠀⣸⣇⠀⠀⠀⠀⠀⣠⡾⠁⠀⠀⠀⠀⠀⠀⠀⠈⢳⡄⠀⠀⠀⠀⠀⣨⣇⠀⠀⢀⡿
       schema        Generate a structured output generation schema         ⠈⠛⠲⠚⢿⡍⠙⠳⢦⣤⣴⠋⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠙⣦⣠⠴⠖⠋⢁⡽⠓⠒⠋⠁
       serve         Start a Chat Completions API server                    ⠀⠀⠀⠀⠀⠹⣦⡀⣠⠟⠉⠛⠲⢦⣄⣠⡴⠶⢦⣄⣠⡤⠖⠛⠉⠳⣄⠀⣴⠋⠀⠀⠀⠀⠀
                                                                            ⠀⠀⠀⠀⠀⠀⢈⣿⣏⠀⠀⠀⠀⠀⢈⣿⠀⠀⠀⣿⡁⠀⠀⠀⠀⠀⣸⣿⡁⠀⠀⠀⠀⠀⠀
    MODELS                                                                 ⠀⠀⠀⠀⠀⣴⠟⠀⠙⣧⣀⣤⠶⠚⠋⠙⠳⠶⠞⠋⠙⠓⠦⣤⣀⡴⠋⠀⠹⣄⠀⠀⠀⠀⠀
       system        On-device Apple Foundation Model (default)             ⢀⣤⠶⢦⣾⣃⣤⡴⠞⠋⠻⣄⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⣠⠟⠙⠒⠦⣄⡈⣳⡤⠤⢤⡀
                                                                            ⣿⠁⠀⠀⢹⡏⠀⠀⠀⠀⠀⠙⢷⡀⠀⠀⠀⠀⠀⠀⠀⢀⡾⠃⠀⠀⠀⠀⠀⢉⡏⠀⠀⠀⡷
    EXAMPLES                                                               ⠘⠷⠦⠶⠟⠙⠳⢦⣤⣀⠀⠀⠀⠻⣦⠀⠀⠀⠀⠀⣴⠏⠀⠀⠀⣀⣠⠴⠒⠋⠙⠦⠤⠞⠁
       % fm respond 'What is Swift?'                                        ⠀⠀⠀⠀⠀⠀⠀⠀⠀⠉⠛⠲⢦⣄⡈⢳⣤⠤⣤⡞⢁⣠⡤⠖⠋⠉⠀⠀⠀⠀⠀⠀⠀⠀⠀
       % fm respond --stream 'Summarize this article'                       ⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠈⠉⣿⠁⠀⠈⣻⠉⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
       % fm chat --instructions 'You are a coding assistant'                ⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠙⢦⣤⠴⠋⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀
       % fm count-tokens 'Hello world'
       % fm schema object --name Person --string name --int age
   &nbsp;   
      Run 'fm <em>command</em> --help' for more information on a command.
   </pre>
1. REMEMBER: Try examples without typing the "%".
   ```
   fm count-tokens 'hello world'
   ```
   <pre>
   Token count: 3
   </pre>
1. Get the AI prompt:
   ```
   fm chat --instructions "You are a coding assistant"
   ```
1. Within the AI prompt, to save a conversation (as a GUID) to resume later:
   ```
   /save
   /exit
   ```
1. For one-shot or scripted prompts:
   ```
   fm respond --instructions 'summarize this text' 
   ```

1. If you're enrolled as a Developer, add to the command:
   ```
   --model pcc
   ```
   https://developer.apple.com/documentation/foundationmodels/adding-server-side-intelligence-with-private-cloud-compute

1. The default model is "system". To use Apple's Private Cloud Compute (PCC) model in the cloud for prompts that need reasoning or exceed the local model’s practical context capacity (with a 32,000-token shared context window):
   ```
   /model pcc
   ```
   Use pcc to analyze a long code diff or log bundle; 
   Reason through a multi-step architecture decision;
   Work from an image plus detailed instructions;
   

1. For 
   ```
   fm respond --instructions 'extract unique entities and output JSON' --model pcc --image screenshot.png
   ``` 

1. fm chat --instructions 'what time is it in madrid, spain'
   no real-time data.

1. Get JSON
   ```
   fm schema object --name Person --string name --int age
   ```
   QUESTION: schema.org

https://apple.github.io/python-apple-fm-sdk/
https://github.com/apple/python-apple-fm-sdk
Python bindings run the Apple’s Foundation Models framework in Swift under the hood, 
https://developer.apple.com/design/human-interface-guidelines/generative-ai


<a name="Claude"></a>

## Anthropic's Claude

I have an entire <a target="_blank" href="https://bomonike.github.io/anthropic-claude/">
section to Anthropic and its Claude technologies</a>.

<a name="Grok"></a>

## OpenRouter models

<a target="_blank" href="https://github.com/ai-shifu/ChatALL/issues/1028">This GitHub Issue</a>
lists 65 free models and 254 paid models available on OpenRouter.ai.

The list is available as a <a target="_blank" href="https://openrouter.ai/api/v1/models">JSON file</a> and <a target="_blank" href="https://openrouter.ai/models?q=free-models-router">webpage</a>.

PROTIP: I generated a Python program to create a CSV or JSON file at
<a target="_blank" href="https://github.com/wilsonmar/python-samples/blob/main/openrouter-models.py">
openrouter-models.py</a> - last run on {{ page.date }} found 370 models among 60 providers.


Column	Description
* model_id	Unique identifier for the model when making API calls
* name	Human-readable display name
* provider	Primary provider or organization offering the model
* context_length	Maximum tokens the model can process (input + reasoning)
* pricing_prompt	Cost per 1,000 input tokens (in USD)
* pricing_completion	Cost per 1,000 output tokens (in USD)
* is_free	TRUE if both input and output costs are $0
* modalities	Supported input types (text, image, audio, video, file)
<br /><br />

<pre>
PROVIDER                            MODELS
==================================================
ai21                                     1
aion-labs                                4
alfredpros                               1
alibaba                                  1
allenai                                  2
alpindale                                1
amazon                                   5
anthracite-org                           1
anthropic                               14
arcee-ai                                 7
baidu                                    7
bytedance                                1
bytedance-seed                           4
cognitivecomputations                    1
cohere                                   4
deepcogito                               1
deepseek                                13
essentialai                              1
google                                  26
gryphe                                   1
ibm-granite                              2
inception                                1
inclusionai                              2
inflection                               2
kwaipilot                                1
liquid                                   3
mancer                                   1
meta-llama                              14
microsoft                                3
minimax                                  8
mistralai                               25
moonshotai                               5
morph                                    2
nex-agi                                  1
nousresearch                             6
nvidia                                  11
openai                                  65
openrouter                               5
perplexity                               5
poolside                                 2
prime-intellect                          1
qwen                                    51
rekaai                                   2
relace                                   2
sao10k                                   5
stepfun                                  1
switchpoint                              1
tencent                                  2
thedrummer                               4
tngtech                                  1
undi95                                   1
upstage                                  1
writer                                   1
x-ai                                    11
xiaomi                                   5
z-ai                                    13
~anthropic                               3
~google                                  2
~moonshotai                              1
~openai                                  2
</pre>

"~" in front of model names (such as "~google/gemini-flash-latest") ???

<a name="orq.ai"></a>

## orq.ai models & providers

Count of models by provider (alphabetically):

<pre>
==================================================
PROVIDER                            MODELS
==================================================
alibaba                                 41
anthropic                               15
aws                                     36
azure                                   25
bytedance                                4
cerebras                                 7
cohere                                  22
contextualai                             3
deepseek                                 2
elevenlabs                               5
fal                                      4
google                                  38
google-ai                               22
groq                                    16
jina                                    12
leonardoai                               4
minimax                                  7
mistral                                 35
moonshotai                               6
openai                                  67
orq                                      1
perplexity                               4
togetherai                               7
xai                                     19
zai                                     11
==================================================
</pre>

The .csv file adds location and model description.

<pre>
================================================================================================
PROVIDER        TYPE         MODEL ID                                     IN $/M     OUT $/M   FREE
================================================================================================
openai          chat         o1-pro                                      $150.00     $600.00       
openai          chat         gpt-5.4-pro                                  $30.00     $180.00       
openai          chat         gpt-5.2-pro                                  $21.00     $168.00       
openai          chat         gpt-5-pro                                    $15.00     $120.00       
leonardoai      image        leonardo-diffusion-xl                        $80.00      $80.00       
leonardoai      image        leonardo-kino-xl                             $80.00      $80.00       
leonardoai      image        leonardo-lightning-xl                        $80.00      $80.00       
leonardoai      image        leonardo-vision-xl                           $80.00      $80.00       
openai          chat         o3-pro                                       $20.00      $80.00       
anthropic       chat         claude-opus-4-0                              $15.00      $75.00       
anthropic       chat         claude-opus-4-1                              $15.00      $75.00       
anthropic       chat         claude-opus-4-20250514                       $15.00      $75.00       
anthropic       chat         claude-opus-4.1-20250805                     $15.00      $75.00       
aws             chat         anthropic/claude-opus-4.1 (US)               $15.00      $75.00       
google          chat         anthropic/claude-opus-4-1@20250805           $15.00      $75.00       
google          chat         anthropic/claude-opus-4@20250514             $15.00      $75.00       
azure           chat         o1                                           $15.00      $60.00   
...
</pre>

<a name="Poolside"></a>

## Poolside

<a target="_blank" href="https://poolside.ai/">poolside.ai</a>
Founded in 2023 to run airgapped in AWS only on PostgeSQL.

Train free models using proprietary synthetic data for reinforcement learning.

<a target="_blank" href="https://www.youtube.com/watch?v=V7wvTHgZiwg">VIDEO</a>:
for internal infra (Northrup Grumman)

Eiso Kent, CTO
   * <a target="_blank" href="https://www.youtube.com/watch?v=rNvCdJkrDes">VIDEO</a> Future of AI: A Vision from poolside @Nexus Luxembourg 2025 (toward AGI for devs)
   * <a target="_blank" href="https://www.youtube.com/shorts/9EZqym5BPvU">Short</a>

Jason Warner, CEO
   * <a target="_blank" href="https://www.youtube.com/watch?v=zK4lfuP8Ytc&pp=ygULcG9vbHNpZGUgYWk%3D">VIDEO AWS</a>
   * <a target="_blank" href="https://www.youtube.com/watch?v=OGCG_QkCcZo">At AI Engineer</a> about ADA used by govt. 

<a target="_blank" href="https://www.youtube.com/watch?v=ZW7E0ytuQME&pp=ugUHEgVlbi1HQg%3D%3D">
Inside Poolside’s Mission to Reinvent Enterprise Software Engineering</a>

Install (no brew):
```
curl -fsSL https://downloads.poolside.ai/pool/install.sh | sh
```
Installs to <tt>$HOME/.local/bin/pool</tt>

In VS Code or Visual Studio, use the native Poolside Assistant integration.
In Zed, JetBrains, Neovim, and other ACP-compatible editors with pool acp.
ACP (Agent Client Protocol)

https://docs.poolside.ai/

Shimmer
https://shimmer.poolside.ai/login


<a name="Grok"></a>

## XAI's Grok models

Elon Musk's XAI Grok series of LLMs <strong>do not have free usage</strong>.

It can be accessed using OpenAI's API.

<a target="_blank" href="https://docs.x.ai/developers/models#batch-api-pricing">
ppm = price_per_million</a> prices, as of {{ page.date }}:

| model_id | context<br />tokens | features | input_ppm | output_ppm |
| -------- | -------------- | -------- | --------: | ---------: |
| grok-4.20-0309-reasoning | 2m | reasoning, tool calls, structured output | $1.25 | $2.50 |
| grok-4.20-0309-non-reasoning | 2m | tool calls, structured output | $1.25 | $2.50 |
| grok-4.20-multi-agent-0309 | 2m | multi-agent collaboration | $2.00 | $6.00 |
| grok-4-1-fast-reasoning | 2m | reasoning, vision, tool calls, structured output | $0.20 | $0.50 |
| grok-4-1-fast-non-reasoning | 2m | vision, tool calls, structured output | $0.20 | $0.50 |
| grok-code-fast-1 | 256k | code optimization, reasoning, tool calls | $0.20 | $1.50 |
| grok-4-0709 | 256k | reasoning, tool calls, structured output | $3.00 | $15.00 |
| grok-3 | 131k | tool calls, structured output | $3.00 | $15.00 |
| grok-3-mini | 131k | reasoning, tool calls, structured output | $0.30 | $0.50 |
| grok-4.3 | 1 million | general purpose | $1.25 | $2.50 |
| grok-2-image-1212 | — | image generation | — | — |
| grok-2-vision-1212 | 8k | image understanding | $5.00 | $15.00 |
| grok-2-vision-latest | 32k | image understanding | — | — |

| model_id | context_tokens | features | price| 
| -------- | -------------- | -------- | --------- | 
| grok-imagine-image | — | image generation | $0.02 / image | 
| grok-imagine-image-pro | — | high-quality image generation | $0.07 / image |
| grok-imagine-video | — | video generation | $0.05 / second |

PROTIP: I generated a Python program to create a CSV or JSON file at
<a target="_blank" href="https://github.com/wilsonmar/python-samples/blob/main/deepseek-rates.py">
deepseek-rates.py</a>


<a name="Muse"></a>

## Meta Llama vs Muse Spark

Meta's Llama 4 uses Meta’s Community License with conditions for large-scale commercial deployments.

Muse Spark API was <a target="_blank" href="https://ai.meta.com/blog/introducing-muse-spark-msl/">announced quietly on April 8, 2026</a>, with a price tag instead of a download link, in a complete reversal of the free open-source Llama models.

<a target="_blank" href="https://wavespeed.ai/blog/posts/is-there-muse-spark-api-2026/">
The API & docs are available only to  a private API preview to select users”</a> 

use Muse Spark right now through meta.ai or the Meta AI app. Free. Requires a Meta account (Facebook or Instagram login). The model runs in Instant and Thinking modes through the chat interface, with a Contemplating mode rolling out later.

Meta worked with a 1,000 doctors on Muse, which beat all other models on the HealthBench Hard.
Muse is from Meta Superintelligence Labs, Meta's new elite research division led by Alexandr Wang after his $14.3 billion acquihire from Scale AI. 

See https://ai.gopubby.com/meta-just-killed-open-source-ai-696275b740ab

https://dev.to/o96a/metas-muse-spark-has-16-tools-and-a-secret-weapon-your-instagram-posts-37mg
Meta's Muse Spark Has 16 Tools and a Secret Weapon: Your Instagram Posts

"Meta's tools pull from your Instagram posts, let you manipulate images you generated, run Python against them, and spawn sub-agents. That's not a chatbot. That's an operating system for multimodal workflows."

Simon Willison <a target="_blank" href="https://gist.github.com/simonw/e1ce0acd70443f93dcd6481e716c4304#response-1">poked around the meta.ai interface</a> and extracted the complete tool catalog. <a target="_blank" href="https://dev.to/o96a/the-tool-harness-meta-didnt-tell-you-about-92h">The highlights</a>:

   * browser.search / browser.open / browser.find — Web search and page analysis. Standard pattern now, but solid.
   * meta_1p.content_search — This is the sleeper. Semantic search across Instagram, Threads, and Facebook posts you have access to, filtered by author, celebrity mentions, comments, likes. Posts since January 2025 only. This turns your social graph into queryable context.
   * container.python_execution — Full Code Interpreter with Python 3.9, pandas, numpy, matplotlib, scikit-learn, OpenCV, Pillow, PyMuPDF. Files persist at /mnt/data/.
   * container.visual_grounding — This is Segment Anything integrated directly into the chat. Give it an image path and object names, get back bounding boxes, point coordinates, or counts. Yes, it can literally count whiskers on a generated raccoon.
   * container.create_web_artifact — Generate HTML/JS artifacts or SVG graphics, rendered inline Claude Artifacts style.
   * subagents.spawn_agent — The sub-agent pattern. Spawn independent agents for research or delegation.
   * media.image_gen — Image generation (likely Emu or an updated version) with artistic/realistic modes.
   * And the rest: file editing tools, Meta content download, third-party account linking (Google Calendar, Outlook, Gmail).


## References

https://www.cybergym.io/ found that OpenAI's GPT5.5 found 82% vs 83% by Mythos.
Evaluating AI Agents' Real-World Cybersecurity Capabilities at Scale 

https://www.armorcode.com/blog/the-mythos-moment-is-real-the-fix-it-faster-response-is-not
The Mythos Moment is Real. The Fix-It-Faster Response isn’t.

https://www.youtube.com/watch?v=T7bQ86m5AEk
Warp open source office hours: why open source?

https://www.interconnects.ai/p/2025-open-models-year-in-review
2025 Open Models Year in Review

<hr />
<sub>{{ page.lastchange }} created {{ page.created }}</sub>
