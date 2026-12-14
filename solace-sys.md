---
layout: post
date: "2026-12-13"
lastchange: "v002 from solace-sys @solace-sys.md"
url: "https://bomonike.github.io/solace-sys"
file: "solace-sys"
title: "Solace Systems"
excerpt: "Combine AI with traditional messaging and HMI (Ignition)."
tags: [EDA, AI]
comments: true
created: "2026-12-11"
---
<i>{{ page.excerpt }}</i>
{% include _toc.html %}

<em>Click "OVERVIEW" to minimize the Index</em>

* <a href="#Summary">Summary</a>
* <a href="#Architecture">Architecture</a>
* <a href="#Socials">Socials</a>
* <a href="#Locations">Locations</a>
* <a href="#Accounts">Accounts</a>
* <a href="#Repos">Repos</a>
* <a href="#AgentInstall">Agent Dev Platform Client Install Releases</a>
* <a href="#Ignition">Ignition</a>
* <a href="#Customization">Customization</a>
* <a href="#Tutorials">Tutorials</a>
* <a href="#Models">Default LLM Models</a>
* <a href="#FAA-SWIM">FAA-SWIM</a>

<hr />

<a id="Summary"></a>

## My summary of Solace.com

Several enterprises (FAA, United, etc) have deployed Solace (since its founding in 2011) to reduce time-to-insight and operational resilience based on analysis of historical and live metrics of <strong>real-time</strong> data processing shown as custom dashboards and alerts.

Solace enables intelligent routing of messages. 
One key differentiation is that Solace has been around long enough to support 200+ legacy protocols that enterprises (through acquisitions over time) now need to ingest, such as Slack, SAP, Boomi, MS Teams, etc. This avoids vendor lock-in.
<a target="_blank" href="https://youtu.be/otnuveMyOXs?t=366">VIDEO<img alt="" src=""></a>

??? <a target="_blank" href="https://github.com/hafio/solace-ibmmq-connector-helper">IBMMQ</a>, etc.

??? HighByte MCP

to bridge IT-OT divide.

??? proactive, predictive
??? trouble-shooting complex systems

That capability provides the governance that Agentic AI systems need to enable fast communication among departments.

Solace enables <strong>autonomous AI agents</strong> to work in production with the full range of traditional "deterministic" messaging and event streaming middleware on private or public clouds.

<a target="_blank" href="https://www.youtube.com/watch?v=a2xu3remaxc">YOUTUBE</a>: ontology for IoT such as Ignition.

<a target="_blank" href="https://www.youtube.com/watch?v=otnuveMyOXs">VIDEO</a>:

<a target="_blank" href="https://res.cloudinary.com/dcajqrroq/image/upload/v1796772902/solace-iot-1844x1064_ifnxkz.png"><img alt="solace-iot-1844x1064.png" src="https://res.cloudinary.com/dcajqrroq/image/upload/v1796772902/solace-iot-1844x1064_ifnxkz.png"></a>

Solace Event Portal enables governance by integrating an event-driven architecture (EDA) that 
runs MCP and runtime platform Agent2Agent (A2A) communication patterns with CQRS (Command Query Responsibility Segregation) in enterprises whuch need multiple publish/subscribe (PubSub) messaging protocols — including Apache Kafka, IBM MQ, RabbitMQ, and cloud-native brokers.

The Solace Event Brokers (formerly PubSub+) choreography and orchestration backbone speaks AMQP, Kafka, MQTT, REST and WebSocket across distributed environments. Solace routes events (topics) dynamically with enterprise-grade QoS using in-memory caching, partitioned queues, and replay capabilities. 

fault-tolerant asynchronous 
 
* Diskless Event Mesh streaming (Kafka) 


<a id="Architecture"></a>

## Architecture

The <a target="_blank" href="https://solace.com/whats-new/fall-26-edition-unbound/">
webpage for their Fall ’26 Edition</a> highlights <a target="_blank" href="https://solace.com/blog/what-building-three-generations-of-an-agentic-ai-platform-taught-us/">the 3rd gen since 2023</a>:

Solace's workflow capability employs both agentic AI and deterministic tool steps.

<a target="_blank" href="https://res.cloudinary.com/dcajqrroq/image/upload/v1796524873/solace-arch-1805x672_p5benx.png"><img alt="solace-arch-1805x672.png" src="https://res.cloudinary.com/dcajqrroq/image/upload/v1796524873/solace-arch-1805x672_p5benx.png"></a>

<a target="_blank" href="https://www.youtube.com/watch?v=otnuveMyOXs">VIDEO</a>: "Industrial AI Framework demo" by Gaurav Suman, Marketing


<a id="Socials"></a>

### Socials

* 100K subscribers on <a target="_blank" href="https://www.youtube.com/@Solacedotcom">YouTube acct</a>
* <a target="_blank" href="https://www.glassdoor.com/Overview/Working-at-Solace-EI_IE458812.11,17.htm">67% of employees recommend</a> on Glassdoor.
* 61 followers on github.com/SolaceSamples 
* 29 followers on https://github.com/solacese/ by Sales Engineering
* 53 followers on https://github.com/SolaceProducts
   * https://github.com/SolaceProducts/solace-agent-mesh

* https://github.com/makvoid/faa-swim-consumer-js
* https://solace.com/services/#subscriptions
* https://community.solace.com/
* https://github.com/solacelabs  https://solace.dev
* 41,881 subscriberbs to https://www.linkedin.com/newsletters/in-real-time-7042156973236092928/ written by <a target="_blank" href="https://www.linkedin.com/in/anthonysheehan/">Tony Sheehan</a>, Senior Director, Global Marketing, Solace


<a id="Locations"></a>

## Locations and people

Founded founded 2001 in Ottawa, Canada 
In Ottawa are:
* <a target="_blank" href="https://www.linkedin.com/in/pourshahid/">Ali Pourshahid</a>, Chief Product Officer

But sales jobs are at New York:
* <a target="_blank" href="https://www.linkedin.com/in/joshuacarroll101/">Josh Carroll</a> (NYC), Chief Technology Officer

* <a target="_blank" href="https://www.linkedin.com/in/jonathan-schabowsky/">Jonathan Schabowsky</a>, VP & CTO, Federal 
* <a target="_blank" href="https://www.linkedin.com/in/tkthetechie/">Thomas Kunnumpurath</a>, Engineering Leader | Full Stack Developer | Open Source Contributor |  Technical Evangelist | Blogger | Speaker
* Vincent Rontani
* <a target="_blank" href="https://www.linkedin.com/in/grvsmn/">Gaurav Suman</a>, Marketing


<a id="AgentInstall"></a>

## Install Agent GUI

1. Set up an event broker service. https://docs.solace.com/Get-Started/Getting-Started-Try-Broker.htm

https://solace.com/solace-eda-icons/#Downloads



<a id="Accounts"></a>

## Open accounts

Trial accounts you can deploy 1 free Developer event streaming service.


<a id="Repos"></a>

## Repos

Of 116 repos in https://github.com/orgs/SolaceDev/repositories 
* several Terraform modules for Solace appliance to abstract jndi configuration
* https://github.com/SolaceDev/solace-public-workflows provides Reusable GitHub Actions workflows and actions for Solace repositories providing standardized CI/CD patterns for security scanning, compliance, and configuration management.
* https://github.com/SolaceDev/solace-dev-tutorials makes use of <a target="_blank" href="https://wilsonmar.github.io/gatsby/">Gatsby</a> to create https://tutorials.solace.dev for programming languages Go, Python, C, C#, JS, Node, Java JNI JMS, (but not Rust). Begin with Hello World. and API 
* https://tutorials.solace.dev/semp/ implements SEMPv2 (Solace Element Management Protocol version 2) RESTful management Solace Event Brokers configured, monitored, and acted on using <a target="_blank" href="https://docs.solace.com/Admin/SEMP/SEMP-API-Ref.htm">an API spce</a>. 
* It complements the Solace Event Broker CLI and Broker Manager. See <br />https://docs.solace.com/Admin/SEMP/Using-SEMP.htm
* ??? opentelemetry



<a id="Releases"></a>

## Agent Dev Platform Client Install Releases

1. With no brew, <a target="_blank" href="https://solace.com/products/agent-mesh/download/">download</a> and <a target="_blank" href="https://docs.solace.com/Agent-Mesh/Framework/installing/desktop.htm/">install the Agent Mesh dev platform</a>. The 
   * v2.563.1 Silicon dmg for macOS 11 (Big Sur) is 433.6 MB
   * v2.660.0 Silicon dmg for macOS 11 (Big Sur) is 474.1 MB

   PROTIP:
   https://github.com/SolaceProducts/solace-agent-mesh/releases

1. <tt>open -a "/Applications/Solace Agent Mesh.app"</tt>
1. In the "Agent Mesh Powered by Claude" app

   https://docs.solace.com/Agent-Mesh/Framework/getting-started/index.htm

   The desktop footprint is one Go static binary of all components and three pods in Kubernetes for scalable production use.

1. In User Account, Diagnostics, "Open Diagnostics Folder", OBSERVE: The path is<br />
   <tt>~/Library/Application Support/sam/</tt>

   PROTIP:
   https://github.com/SolaceProducts/solace-agent-mesh

1. Create config. file at: <tt>~/Library/Application Support/sam/.env</tt>

   REMEMBER: SAM = <strong>Solace Agent Mesh</strong>, a framework for building AI applications where multiple specialized AI agents work together to solve complex problems. It uses the event messaging of Solace Platform for true scalability and reliability.

1. Use the web-based tool to build the container run command or compose YAML file controlling Solace Event Brokers:

   https://github.com/solacecommunity/solace-container-command-builder
   
1. <a target="_blank" href="https://res.cloudinary.com/dcajqrroq/image/upload/v1796610914/solace-menu-icons-446x902_t7zsv0.png"><img align="right" width="200" alt="solace-menu-icons-446x902.png" src="https://res.cloudinary.com/dcajqrroq/image/upload/v1796610914/solace-menu-icons-446x902_t7zsv0.png"></a>PROTIP: Memorize icons associated with each menu item so you can save screen space by clicking the arrow to the right of the Solace logo.

1. Click "Agent Mesh" for a list of Agents and Workflows.
   Shown are three default event-driven components:
    
   1. Solace Agent Mesh Builder is used by devs to automate work and build AI-powered <a target="_blank" href="https://docs.solace.com/Agent-Mesh/Framework/building/skills.htm">Skills</a>
    
   2. Orchestrator (AI workforce manager) coordinates tasks across the agent mesh, delegates to peer agents, and answers questions about building with Solace Agent Mesh.
    
   3. Activity Monitor - chat-driven reports on agent and workflow activity, token consumption and its cost, failures and user feedback, scoped to what the caller may read. Kafka (open sourced from inside Linkedin) log aggregator. https://www.youtube.com/watch?v=NifbDYsD2aM

   ??? each agent is not deployed in its own separate executable.

1. Click "Hierarchical". Observe that "Activity Monitor" extends from the <strong>Orchestrator</strong>.

   REMEMBER: Behind the scenes, Agents communicate with each other through an <strong>Event Broker</strong>.
   <a target="_blank" href="https://youtu.be/zyNDEhZzxFc?t=318">VIDEO</a>: As of June 15, 2024 

   Events typically represent the change of state of something that is of interest to the business.

   REMEMBER: Producer events "publish" "messages" to a broker. Metadata about event processing are defined as "topics". The broker sends out messages to consumer agents which have "subscribed" to specific topics.
   
   The beauty of this loose coupling approach is that publishers and subscribers don't know each other exists.

   This approach was previously called "PubSub+".
   Solace instead uses an "event mesh" to describe a network of several brokers. Routing among brokers handles complexity and provides resilience.

1. REMEMBER: Being <strong>"event-driven"</strong> is such an important concept that agents are said to operate in an "Event-Driven Architecture" (EDA) where events are handled by agents.
   
   EDA was created to overcome the "single point of failure" exposure of a hub-and-spoke architecture where every event is processed by a single central broker in an Enterprise Service Bus (ESB).

1. Events in a <strong>workflow</strong>: In the <a target="_blank" href="https://solace.com/products/event-portal/event-portal-getting-started/#MCP_Server">diagram below</a>, events are in the middle column, ordered into a workflow sequence:
   <a target="_blank" href="https://res.cloudinary.com/dcajqrroq/image/upload/v1796613817/solace-samp-workflow-847x607_w0aqd5.png"><img width="200" alt="solace-samp-workflow-847x607.png" src="https://res.cloudinary.com/dcajqrroq/image/upload/v1796613817/solace-samp-workflow-847x607_w0aqd5.png"></a>

   Various services perform the transformations to create each event.

1. <strong>App flow</strong> for each API invocation by the <a target="_blank" href="https://docs.solace.com/API/SDKPerf/SDKPerf.htm">SDKPerf CLI utility</a>:

   1. Connect clients
   1. Add any required subscriptions and/or bind to endpoints
   1. Start publishing
   1. Wait until publishing is done
   1. Remove any subscriptions that were added
   1. Disconnect clients
   1. Cleanup and report stats
   <br /><br />

1. Events brokers are message-oriented middlewear between publishers and subscribers.

   Under the hood, Solace PubSub+ software event brokers actually use HashiCorp Consul internally for cluster management and redundancy. Inside a Solace HA triplet (primary, backup, and monitor nodes), the broker's controlplane process communicates with an embedded Consul instance and watchdog to track node health, manage leader election, and handle automatic failover if a broker goes down.

   Consul Service Mesh (Connect) can run Solace event brokers alongside Consul sidecar proxies to enforce mutual TLS (mTLS), manage traffic routing, and apply intent-based access control policies between event producers, consumers, and the Solace broker.

   Consul is bundled internally and not user-replaceable. There is no single 1:1 open-source drop-in fork for Consul (unlike OpenTofu for Terraform or OpenBao for Vault).

1. Projects
   <a target="_blank" href="https://docs.solace.com/Agent-Mesh/Framework/using-agent-mesh/managing-projects.htm">Projects</a>

   https://solace.com/lp/real-time-data-idc-readout/


1. YAML configuration model

   https://github.com/SolaceDev/confd uses Go & Shell scripts to Manage local application configuration files using templates and data from etcd, consul, etc. (from Kelsy Hightower)

1. The endpoint URL can be OpenAI-compatible, Microsoft Foundry (formerly Azure OpenAI), or Ollama. 

   QUESTION: OpenRouter?
   "Welcome to Solace Products" provides login verification code. 
   WARNING: It takes several minutes to arrive, then be too old to be valid.


<a id="Ignition"></a>

## Ignition

https://www.youtube.com/watch?v=a2xu3remaxc
Event-Driven Architecture for Manufacturing: Beyond MQTT | Solace at ICC (Ignition) 2026 HMI  Sep 25, 2026


<a id="Customization"></a>

## Customization

1. https://youtu.be/otnuveMyOXs?t=523
   in configs/agents/main_orchestrator.yaml

1. ! config.yaml

1. Configure Gateway to Slack
   .../gatways/slack-bot.yaml

   This is so MQTT messages from Ignition can show up in non-technical user slack

1. Use <a target="_blank" href="https://www.linkedin.com/in/benjamin-gottstein-67846a130/">benjamin gottstein</a>'s Solace Agent Mesh toolset (Go) to create and run UTL-X transformers between JSON, XML, CSV, YAML, OData, XSD, JSON Schema, Avro, Protobuf, etc.
   
   https://github.com/benjamingottstein/sam-utlx-toolset

1. <a target="_blank" href="https://youtu.be/otnuveMyOXs?t=577">VIDEO</a>: Custom MCP tools:
   .../Data-ops-controller/src/data_ops_controller/config.yaml referencing tools.py

   QUESTION: Bearer token in yaml?

1. Three Solace Agent Mesh workflow demos built from deterministic tool steps: sanitize, enrich and correlate events - no LLM, with web portals
   ```
   git clone https://github.com/benjamingottstein/sam-toolnode-workflow-demo  
   cd sam-toolnode-workflow-demo
   (https://github.com/solacese/sam-toolnode-workflow-demo.git gone)
   ```

1. https://pypi.org/project/sam-tool-sdk/ Standalone SDK for developing Solace Agent Mesh Python tools, installed by:
   <tt>pip install sam-tool-sdk</tt>


<a id="Tutorials"></a>

## Tutorials

Use their <a target="_blank" href="https://training.solace.com/pages/94/solace-learner-dashboard">free Academy</a> to prepare for <a target="_blank" href="https://training.solace.com/pages/79/technical-certifications">6 Solace certs</a>. 
Begin with <a target="_blank" href="https://training.solace.com/learn/courses/503/solace-essentials">Essentials, 4 hrs</a>

   * Think Event Driven Masterclass 
   * Semi-Private Training Cohorts (Remote) ​

On the <a target="_blank" href="https://www.youtube.com/@BuildItSendItTech">BuildItSendItTech YouTube channel</a> by "Huff Technologies"
* https://www.youtube.com/watch?v=PP1nNlgERQI&list=PLY1Ks8JEfJR57vCkrQK0Y9bn8DKNMMJI_
   * https://www.youtube.com/watch?v=DUTQDb8nxW4 What an Event Broker Does: EP016
   * https://www.youtube.com/watch?v=B3ivl3kBkpA Home Assistant on Farming Simulator FarmOS


   * https://www.youtube.com/watch?v=zyNDEhZzxFc
   Solace PubSub+ Event Broker: The Complete Hands-On Course EP001  
   The free Standad Edition is limited to under 1,000 client connections.
   Adding a license key in .env removes throttling above 10,000 messages/sec.


Agent Mesh Practitioner in agentic AI. Topics (message metadata):
   * Understand the Agent Development Lifecycle (ADLC)
   * Explore Agents, Tools, Entrypoints, the Event Broker, and more
   * Distinguish between Orchestrator-based and Workflow-based coordination
   * See how open standards keep you from getting locked into one model or vendor
   <br /><br />

https://solace.com/services/catalog/?fwp_service_type=advisory%2Csupport
Service Packs

https://solace.com/services/catalog/?fwp_service_type=accelerators
Accelerators


<a id="Models"></a>

## Default LLM Models

1. In System Settings menu item,
1. <a target="_blank" href="https://www.youtube.com/watch?v=V_kT73hQ5c4">VIDEO</a>: Budgets and Model Pricing in SAM
1. <tt>cat budgets/customer-service.yaml</tt>


## A

1. <a target="_blank" href="https://youtu.be/qJ8EsaR4aOU?t=93">YouTube: AI Skills for Solace APIs</a>: Have Claude Claude use plugin AI coding assistant at https://github.com/SolaceProducts/agent-plugins (by <a target="_blank" href="https://www.linkedin.com/in/aelsammak/">Adi</a>) to configure Solace Messaging API in Java and <a target="_blank" href="https://docs.solace.com/API/Messaging-APIs/Python-API/python-home.htm">Python</a> to connect with, publish to, and consume from Solace event brokers.

1. https://docs.solace.com/Agent-Mesh/Framework/administering/observability.htm

API Tools
* Boomi
* Gravitee
* Kong
* Mulesoft
* SAP


<a id="FAA-SWIM"></a>

## FAA SWIM

"NextGen"

https://solace.com/press-center/faa/
Solace adapted its <strong>event mesh</strong> for FAA's SWIM - providing the digital data-sharing backbone of NextGen.
A mesh interconnected network of event brokers (hardware appliances, software brokers, or cloud-managed instances) deployed across on-premises data centers, private clouds, and public cloud regions. It decouples data producers (radars, weather sensors, air traffic control systems) from data consumers (airlines, airports, third-party flight trackers) while normalizing how data moves across organizational boundaries.

https://solace.com/products/platform/
Solace PubSub+ event brokers perform native protocol translation inside the broker engine
Aviation systems span decades of technology—from legacy mainframe-era air traffic control software to modern cloud-native airline mobile apps. Instead of forcing every system to standardize on a single wire protocol or deploying brittle middleware adapters,

Unlike traditional message brokers (such as Apache Kafka) that rely on coarse-grained, static topics or partitions,
Solace treats topics as dynamic, hierarchical metadata strings attached to each message at publish time.

For Quality of Service (QoS) Bridging, the broker automatically translates delivery guarantees across protocols. For instance, bridging a persistent JMS queue message to an AMQP link with cryptographic settlement or a REST POST webhook with retry logic.

* NAS Enterprise Messaging Service (NEMS) core event broker and messaging layer connecting legacy systems, cloud environments, and external partners without requiring fragile point-to-point integrations. It supports multiple open protocols (such as AMQP, JMS, MQTT, and REST) so disparate systems can exchange data seamlessly.

* Real-Time Aviation Data Distribution of live operational data to hundreds of airlines, airports, air navigation service providers (ANSPs), and third-party consumers. This includes:

   * Flight and Traffic Management Data: Flight plans, trajectory updates, and Traffic Flow Management System (TFMS) feeds.

   * Weather Data: Real-time NextGen Weather feeds to help route aircraft around severe conditions.

   * Surveillance and Aeronautical Data: Radar tracks, space-based ADS-B data, airspace status, and Collaborative Decision Making (CDM) milestones.

* SWIM Cloud Services (ESCS) are upgraded under a major partnership extension announced in September 2026:

   * Self-Service Developer Onboarding: Replacing static, manual Word-document specifications with machine-readable AsyncAPI definitions, reducing partner onboarding times from months to days.

   * AI-Ready Data Streams: Providing governed, real-time event streams designed to feed future AI-driven decision-support tools and strategic flight-path optimization.

   * Bidirectional Data Flow: Moving beyond one-way broadcasts from the FAA so authorized data partners (like airlines) can also publish real-time operational data back into SWIM.
   Solace uses SMF (Solace Message Format), a proprietary binary protocol between brokers across the mesh for high-throughput, ultra-low-latency C/C++/Java applications.

Structured Taxonomy: Aviation events are published to multi-level topic strings separated by forward slashes (/), encoding key operational attributes directly into the address. For example:swim/tfms/flight/trajectory/UAL123/KJFK/KLAX/enroute(Domain / Source System / Data Type / Sub-type / Callsign / Origin / Destination / Phase)

Dynamic Mesh Routing (DMR): Brokers in the event mesh automatically exchange subscription tables across WAN links. Events only traverse network links between regions or cloud providers if an active consumer on the far side has subscribed to a matching topic pattern—eliminating wasted bandwidth across expensive aviation WANs.

No Pre-Provisioning Required: Producers can generate millions of unique topic strings dynamically (e.g., one per active flight ID) without administrators having to pre-configure topic partitions or queues.

In the National Airspace System, tens of thousands of messages per second are generated, but an individual airline or regional airport only cares about a tiny fraction of them. Solace performs broker-side filtering so consumers never receive irrelevant data over the network.

Topic Wildcard Subscriptions: Consumers subscribe using two wildcard characters (* for a single level, > for multi-level tail matching) to slice the real-time stream:

Single-Airline Feed: swim/tfms/flight/*/UAL*/> receives all flight and trajectory data for United Airlines flights across all origins and destinations.

Airport-Specific Arrivals: swim/tfms/flight/*/*/*/KORD/* captures all flights arriving at Chicago O'Hare regardless of carrier.

Weather Alerts by Region: swim/weather/sigmet/ZNY/> subscribes only to significant meteorological information within the New York Air Route Traffic Control Center (ARTCC) airspace.

Topic Exceptions (!): Consumers can exclude specific sub-streams from a broad wildcard subscription—for example, subscribing to swim/surveillance/adsb/> while adding an exception for !swim/surveillance/adsb/military/> to enforce data governance and security boundaries.

Header & Payload Selectors: Beyond topic strings, Solace queues can apply SQL-92-like selectors to inspect message headers or user properties (e.g., filtering by altitude > 30000 or severity = 'CRITICAL') before delivering a message to the consumer's connection.

Fan-Out with Queue-Backed Isolation: Multiple consumers can subscribe to overlapping topic patterns, and the broker copies pointers to the underlying message into each consumer's dedicated persistent queue—ensuring a slow consumer (e.g., an airline experiencing a network hiccup) never blocks or slows down real-time radar feeds to other participants.

SCDS provides a metrics dashboard, and a platform for growth in services.

https://www.youtube.com/playlist?list=PLY1Ks8JEfJR5H6LMgs6EJ_SYcDf3IZsjd
Aaron Lee, Dev Advocate


<hr />
<i>{{ page.lastchange }}</i>