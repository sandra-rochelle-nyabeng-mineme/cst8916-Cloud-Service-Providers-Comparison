# Cloud Services Comparison Report : AWS vs Azure vs GCP — Real-Time & Remote Data Applications
<br>

## Sandra Rochelle Nyabeng Mineme
<br>

# 1. Executive Summary

This report provides a comparative analysis of AWS, Azure, and Google Cloud Platform (GCP) focused specifically on services that support real-time and remote data applications. The evaluation covers RESTful API management, GraphQL implementation approaches, WebSocket-based communication, data streaming systems, data ingestion mechanisms, and real-time stream analytics. Across these categories, the goal was to identify how each cloud provider enables low-latency communication, scalable event processing, and continuous data flows.

Key findings from the analysis show that AWS provides the most integrated ecosystem for real-time workloads, with cohesive services such as API Gateway, AppSync, Kinesis, and managed Apache Flink. Azure offers strong enterprise-oriented capabilities, notably through API Management, SignalR, and Stream Analytics, which simplify governance, hybrid deployments, and SQL-based streaming logic. GCP stands out in event-driven design with Pub/Sub, Dataflow, and flexible deployment options for GraphQL and WebSockets, although some real-time components require more configuration compared to AWS.

Based on the comparison, the recommended approach is to choose AWS for applications requiring tightly unified real-time services, Azure for environments that prioritize enterprise governance and hybrid integration, and GCP for workloads centered on large-scale event distribution and data pipeline automation. These recommendations reflect the strengths highlighted in each service category without extending beyond the scope of what was analyzed in the report.
<br>

# 2. Introduction

This report compares the real-time and remote data capabilities of the three major cloud service providers (CSPs): Amazon Web Services (AWS), Microsoft Azure, and Google Cloud Platform (GCP). These providers dominate the global cloud market and offer extensive portfolios covering compute, storage, networking, analytics, AI, security, and developer tooling. AWS is widely recognized for its maturity, breadth of services, and strong focus on scalable, serverless architectures. Azure benefits from deep integration with Microsoft’s ecosystem, making it a preferred choice for enterprises and hybrid cloud environments. GCP emphasizes high-performance data processing, global networking, and innovative managed services built on Google’s internal infrastructure.

Within this broader context, the report examines how each Cloud Service Provider addresses real-time and remote data needs through APIs, GraphQL, WebSockets, streaming, ingestion, and analytics tools. This foundation helps highlight both shared capabilities and important architectural differences across the three platforms.
<br>

# 3. Service Comparison

## a) RESTful API Services 

###  AWS  API Gateway  
Amazon API Gateway is an AWS service that allows developers to create, publish, maintain, monitor, and secure APIs. Amazon API Gateway is a fully managed service that makes it easy for developers to create, publish, maintain, monitor, and secure APIs at any scale. APIs act as the "front door" for applications to access data, business logic, or functionality from your backend services (API management - amazon API gateway - AWS). Using API Gateway, you can create RESTful APIs and WebSocket APIs that enable real-time two-way communication applications. API Gateway supports containerized and serverless workloads, as well as web applications. API Gateway offers Portals that enables you to create fully managed, AWS-native developer portals for your APIs. With API Gateway Portals, you can centrally discover, document, and govern your REST APIs across your AWS infrastructure(Lawton, 2018).  

One of the features that make Amazon API Gateway unique is its ability to act as a front end to dynamically call a collection of Lambda functions. This enables developers to spin up functions as they need them and not have to continuously run an application when it's not needed. On the flip side, developers using this model need to put in more work for APIs on private clouds to set up private connections(Lawton, 2018).

API Gateway is deeply integrated with Lambda and serverless services. It supports REST, HTTP, and WebSocket APIs, lets you set throttling limits, API keys, and integrates with CloudWatch for monitoring.

###  Azure API Management (APIM)  
Azure API Management, a service for publishing, securing, and managing APIs. It acts as a facade, handling incoming API requests and routing them to the correct backend services, while also enforcing security policies, managing rate limits, and transforming requests and responses. There are also self-hosted gateways for on-premises or multi-cloud deployments (Azure API management - overview and key concepts). It includes developer portal, policies, caching, analytics.

Azure API Management has strong reliability and governance, and, because it's an extension of Apiphany, the API management technology Microsoft acquired in 2013, it does offer support for outside services. Azure is also the only provider to offer a service-level agreement for its cloud API management service. Azure APIM is designed for enterprise scenarios. It provides advanced policies (rate-limit, IP filtering, caching), a developer portal, versioning, and strong integration with Azure AD (Lawton, 2018).

Developers should also consider Azure Function Proxies, a lightweight alternative to Azure API Management, that lets developers separate API functionality across multiple serverless functions(Lawton, 2018).

### GCP API Gateway  
API Gateway enables you to provide secure access to your services through a well-defined REST API that is consistent across all of your services, regardless of service implementation. it Enables you to take advantage of the scaling, monitoring, and security features built into the Google Cloud Platform (GCP) (About API gateway | google cloud documentation).

Google Cloud Endpoints supports application coding for the Google Cloud ecosystem. However, Google continues to work on how the service will support complex governance scenarios or dynamically call Google Cloud Functions. Cloud developers might want to consider Google's Apigee API management service -- based on the technology it acquired from Apigee in 2016 -- for API management in hybrid and multi-cloud scenarios. GCP’s API Gateway is lighter than Azure APIM or AWS API Gateway. It is optimized for Cloud Run and Cloud Functions. It uses API keys or IAM for authentication and applies quotas to limit calls. (Lawton, 2018)


### Cloud API Management Comparison

| Feature | AWS API Gateway | Azure API Management | GCP API Gateway |
|---------|----------------|-------------------|----------------|
| **Administration / Developer Tools** | Uses multiple AWS tools (Elastic Beanstalk, CodeDeploy, CodeCommit, CodePipeline) to manage APIs. Developers rely on reference implementations on GitHub instead of a dedicated developer portal. | Provides an integrated Azure portal and a developer portal for API testing and onboarding. Developers can define policies in XML or C# and manage access control lists. | Customizable via OpenAPI specification. Offers a developer portal with API management tools. Allows flexibility in managing APIs but relies on standards rather than cloud-native integrations. |
| **Testing / Mocking** | Supports mock integrations, allowing developers to simulate API responses before backend implementation is complete. | Includes tools to dynamically set policies that return mock responses, simplifying testing and QA. | No built-in mocking for Cloud Endpoints, but developers can use Google Cloud Emulators (via Docker) to simulate API behavior and backend responses. |
| **Authentication & Access Control** | API access managed with AWS roles, Amazon Cognito, IAM, and custom OAuth tokens implemented in Lambda. Flexible and integrates deeply with AWS ecosystem. | Uses Azure Active Directory (AD) to manage access. Supports OAuth, JSON Web Tokens, and IP filtering to validate developers and service calls. | Uses JSON Web Tokens and Google API keys to manage access. Can integrate with OAuth and Firebase authentication for added security. |
| **Monitoring / Observability** | Uses CloudWatch for metrics and performance tracking, CloudTrail for logging and auditing. Provides insights on 4XX and 5XX errors, and recommendations for optimization. | Uses Azure Monitor and Event Hub for API call tracking, bandwidth, and response times. Provides logging, metrics, and alerts similar to AWS. | Uses Cloud Platform Console and Stackdriver (Cloud Logging, Cloud Trace) to monitor APIs and analyze performance. |
| **Multi-Cloud Considerations** | Best for applications hosted primarily on AWS, even if they access other clouds occasionally. Deep AWS integration makes it ideal for AWS-first workflows. | Well-suited for enterprises using Azure as a primary platform; developer portal and policy management are very strong for hybrid scenarios. | Useful for APIs requiring open standards and cross-cloud portability, but may need additional third-party tools for complex multi-cloud setups. |


### Pricing Models  

- **AWS API Gateway**: With Amazon API Gateway, you only pay when your APIs are in use. There are no minimum fees or upfront commitments. For HTTP APIs and REST APIs, you pay only for the API calls you receive and the amount of data transferred out. There are no data transfer out charges for Private APIs (Amazon API gateway pricing). 

- **Azure API Management**: there are several tiered subscription model. When you create or use Azure resources with API Management, you're charged based on tiers that you work in. Azure resource usage unit costs vary by:

   - Time intervals (seconds, minutes, hours, and days)
   - Unit usage (bytes, megabytes, and so on)
   - Number of transactions

#### Azure API Management Pricing Tiers

| Tier | Description |
|------|-------------|
| **Consumption** | Incurs no fixed costs. You're billed based on the number of API requests to the service above a certain threshold. |
| **Developer, Basic, Standard, Premium** | Incur monthly costs, based on the number of units, workspaces, and self-hosted gateways. Self-hosted gateways are free in the Developer tier. |
| **Basic v2, Standard v2, Premium v2** | Incur monthly costs, based on the number of units. Above a certain threshold of API requests, additional requests are billed. |
(Plan and manage costs for Azure API Management)

- **GCP API Gateway**: 
API Gateway charges by its calls to Service Control. Each API call processed by API Gateway is reported as a tracked operation by the Service Control API and is listed as a line item for Service Control on your bill (Pricing | API gateway | google cloud).

#### GCP API Gateway Pricing

| API Calls per Month per Billing Account | Cost per Million API Calls |
|---------------------------------------|----------------------------|
| 0 - 2M                                | $0.00                      |
| 2M - 1B                               | $3.00                      |
| 1B+                                    | $1.50                      |


<br>

## b) GraphQL Services 

Organizations choose to build APIs with GraphQL because it helps them develop applications faster, by giving front-end developers the ability to query multiple databases, microservices, and APIs with a single GraphQL endpoint. 

### Native GraphQL support
•	**AWS AppSync**:  AWS AppSync is a fully managed service that helps develop GraphQL APIs by handling the heavy lifting of securely connecting to data sources like AWS DynamoDB, Lambda, and more. AWS AppSync also helps add caches to improve performance, subscriptions to support real-time updates, and client-side data stores that keep off-line clients in sync. Once deployed, AWS AppSync scales your GraphQL API execution engine up and down to meet API request volumes(AWS AppSync documentation - Amazon.com). 

•	**Azure**: there is no single dedicated managed GraphQL product historically.  You can use API Management to manage GraphQL APIs, which are APIs based on the GraphQL query language. GraphQL provides a complete and understandable description of the data in an API, giving clients the power to efficiently retrieve exactly the data they need (Support for graphql apis - azure API management, 2025). For custom deployments, developers can also use Apollo Server on Azure Functions/App Service.

•	**GCP**: Google Cloud does not appear to provide a first-party, fully managed GraphQL service equivalent to AWS AppSync. GraphQL support on GCP is available through Apigee, which acts as the API management layer. For fully managed GraphQL logic (schema, resolvers), you would typically deploy a GraphQL engine (Apollo, Hasura, etc.) on GKE or Cloud Run.

 The GraphQL policy can parse GraphQL request payloads into message flow variables, verify the request against a GraphQL schema, or both. The GraphQL policy can parse GraphQL payloads into message flow variables, verify GraphQL requests against a schema, or both (Using graphql | Apigee | google cloud documentation, 2025).

The open source Hasura GraphQL Engine (HGE) enables developers to build, ship and iterate on applications exceptionally fast by eliminating bottlenecks to data access. Developers with zero GraphQL expertise can now compose GraphQL APIs from existing databases and APIs instantly. (Iyer & Craig, 2022)
This is a third-party GraphQL engine running on GCP, not a GCP-native GraphQL-providing service.
<br>
Apollo is providing innovative GraphQL solutions backed by Google Cloud.Apollo provides an implementation of GraphQL, including an open source client and server, along with tools and services to enable businesses to adopt and use GraphQL at scale (Apollo scales GraphQL platform using GKE | Google Cloud Blog, 2022).

| CSP       | Third‑Party / External GraphQL Options | Description & References |
| --------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **AWS**   | **Lambda + Other Data Sources**        | - Use **AWS Lambda** as a resolver for AppSync to fetch data from third-party APIs or databases.   <br>- AppSync supports “Merged APIs”: combine multiple GraphQL APIs into a single endpoint. |
| **Azure** | **API Management / Apollo Server**     | - **Azure API Management (APIM)** supports GraphQL APIs for queries, mutations, subscriptions.   <br>- For more control, deploy **Apollo Server** on Azure Functions or App Service.  |
| **GCP**   | **Apigee GraphQL policy / Apollo, Yoga, Hive** | - **Apigee GraphQL policy**: validate GraphQL payloads, enforce schema, quotas/auth.   <br>- Deploy GraphQL servers using Apollo, GraphQL Yoga, Hive on Cloud Run or GKE. |



**Takeaway:**  
**AWS AppSync** provides the most integrated solution for real-time GraphQL applications. It ideal for applications that require live updates with minimal setup.
**Azure and GCP** offer GraphQL support, but they require more assembly. On Azure, developers typically use API Management or deploy Apollo Server on Azure Functions or App Service. On GCP, GraphQL is usually implemented via Apigee for API management or by deploying third-party GraphQL servers like Apollo, Yoga, or Hive on Cloud Run or GKE. These options are flexible but need additional configuration and integration work to achieve the same real-time capabilities that AppSync provides out-of-the-box.

<br>

## c) WebSocket Services 

### Real-Time Messaging  
- **AWS** : you can build bidirectional communication applications using WebSocket APIs in Amazon API Gateway without having to provision and manage any servers (Munns, 2018).  In API Gateway you can create a WebSocket API as a stateful frontend for an AWS service (such as Lambda or DynamoDB) or for an HTTP endpoint (Overview of websocket apis in API gateway - amazon API gateway). 


- **Azure** : Azure SignalR Service simplifies the process of adding real-time web functionality to applications over HTTP. This real-time functionality allows the service to push content updates to connected clients, such as a single page web or mobile application. As a result, clients are updated without the need to poll the server, or submit new HTTP requests for updates (What is Azure Signalr Service, 2023). 

- **GCP** — WebSockets applications are supported on Cloud Run with no additional configuration required. However, WebSockets streams are HTTP requests (Using websockets | cloud run |google cloud, 2025). 

#### WebSocket / Real-Time Communication Services Comparison

| Feature / Aspect           | AWS API Gateway WebSocket                     | Azure SignalR Service                                    | GCP Cloud Run / Firebase Realtime |
|----------------------------|---------------------------------------------|----------------------------------------------------------|----------------------------------|
| **Service Type**           | Fully-managed WebSocket API                  | Managed real-time messaging service                      | WebSocket-capable server deployment on Cloud Run / Firebase Realtime Database |
| **Real-time Support**      | Two-way communication between client & backend; supports $connect, $disconnect, $default routes | Push content updates to connected clients without polling; supports WebSockets and fallback transports | WebSockets supported via HTTP upgrade; Firebase Realtime Database provides real-time data sync |
| **Integration**            | Lambda, HTTP endpoints, other AWS services  | ASP.NET apps, serverless backends; integrates with Azure Functions | Cloud Run: any backend; Firebase: mobile/web apps |
| **Scalability**            | Scales with backend integration & API Gateway limits; shard/account-based limits | Premium tiers provide high connection counts & throughput; auto-scale built-in | Cloud Run scales instances automatically; Firebase globally distributed push |
| **Use Cases / Examples**   | Chat apps, notifications, multiplayer games, real-time feeds | Chat, dashboards, collaborative apps                    | Real-time chat, live dashboards, push notifications |
| **References**             | (Overview of websocket apis in API gateway - amazon API gateway) | (What is Azure Signalr Service, 2023) | (Using websockets | cloud run |google cloud, 2025), (Firebase realtime database, 2025) |


### Scalability  


| Cloud Provider | Scalability Features  Official References |
|----------------|-------------------------------------------|
| **AWS – API Gateway WebSocket** | AWS API Gateway WebSocket automatically scales, but AWS provides fixed quotas such as<br>- Default quota: **500 new connections per second per Region**.<br>- Default throughput limit: **10,000 messages per second (RPS)** across WebSocket APIs.<br>- Can request quota increases. <br> - AWS WebSocket limits: <br> (Quotas for configuring and running a websocket in API gateway - amazon API gateway)<br>- API Gateway quotas: <br> (Amazon API gateway quotas - amazon API gateway) |
| **Azure – SignalR Service** | - **Automatic scaling** (AutoScale rules using Azure Monitor).<br>- Standard tier: scale up to **100 units** (each unit = certain number of connections).<br>- Premium tier supports **more units and autoscale** based on metrics. <br> - How to autoscale SignalR:(Auto scale azure SIGNALR service, 2022)<br>- SignalR scaling guidelines: (Scale an instance of Azure SIGNALR service, 2023) |
| **GCP – Cloud Run WebSockets** | - Cloud Run **automatically scales to zero or to thousands of instances** based on traffic.<br>- Each instance can support **multiple WebSocket connections** (limit depends on CPU/memory).<br>- Google Cloud does **not have fixed WebSocket quotas** <br> — scalability depends on Cloud Run instance scaling. <br> - Cloud Run concurrency model: <br> **(Maximum concurrent requests for services, cloud run, google cloud, 2025)** |

<br>

## d) Data Streaming Services

### Core Streaming Products  
- **AWS** : Amazon Kinesis is AWS’s real-time data ingestion and streaming platform. You can use Amazon Kinesis Data Streams to collect and process large streams of data records in real time. You can create data-processing applications, known as Kinesis Data Streams applications (What is Amazon kinesis data streams? - amazon kinesis data streams). 

- **Azure** : Azure Event Hubs is a native data-streaming service in the cloud that can stream millions of events per second, with low latency, from any source to any destination (Azure event hubs: Data Streaming platform with Kafka support - azure event hubs 2024). The Azure Event Hubs Capture feature automatically captures streaming data that flows through Event Hubs to an Azure Blob Storage or Azure Data Lake Storage account. To control when Event Hubs stores the data, you can specify a time or a size interval. You can quickly enable or set up the Event Hubs Capture feature. It doesn't require administrative costs to run, and it scales automatically with Event Hubs capacity (Capture streaming events - azure event hubs, 2025). 
- **GCP** : Cloud Pub/Sub provides global, real-time messaging and event ingestion. Pub/Sub is an asynchronous and scalable messaging service that decouples services producing messages from services processing those messages. Pub/Sub is used for streaming analytics and data integration pipelines to load and distribute data. It's equally effective as a messaging-oriented middleware for service integration or as a queue to parallelize tasks (What is pub/sub? | google cloud documentation, 2025). 


**Data Streaming Services Comparison (AWS vs Azure vs GCP)**

| Feature / Criteria | **AWS – Kinesis** | **Azure – Event Hubs** | **GCP – Pub/Sub** |
|-------------------|------------------|-------------------------|--------------------|
| **Service Type** | Real-time data streaming platform | Big data event streaming service | Global messaging & streaming service |
| **Key Components** | Kinesis Data Streams, Kinesis Firehose, Kinesis Data Analytics | Event Hubs, Event Hubs Capture | Pub/Sub, Pub/Sub Lite |
| **Throughput** | Scales via shards; each shard ~1 MB/s in / 2 MB/s out | Scales using Throughput Units (Standard) or Processing Units (Premium) | Automatically scales to millions of messages/sec |
| **Latency** | Low latency (<1 sec) depending on shard capacity | Low latency (~1 sec) | Very low global latency (<100 ms typical) |
| **Durability / Retention** | 1–365 days retention | 1–7 days (up to 90 days with features) | 7 days retention (configurable) |
| **Real-Time Processing** | Kinesis Data Analytics (Apache Flink) | Azure Stream Analytics | Dataflow (Apache Beam) |
| **Scaling Model** | Shard-based manual or auto-scaling | TU/PU scaling model | Fully automatic horizontal scaling |
| **Pricing Model** | Pay per shard, per GB processed | Pay per Throughput Unit and per event | Pay per message volume and throughput |
| **Best Use Cases** | IoT, log processing, clickstream, real-time dashboards | Telemetry, enterprise event pipelines, Kafka workloads | Global microservices, distributed apps, event-driven systems |



### Data Ingestion Capabilities Comparison


| CSP / Service | Data Ingestion Capabilities  |
|---------------|--------------------------------------------------------------------|
| **AWS – Kinesis Data Streams** | Kinesis can ingest **gigabytes per second** from **hundreds of thousands of producers** in real time, making it ideal for telemetry, clickstreams, and IoT pipelines. *(Source: “What is Amazon Kinesis Data Streams?” – Amazon Kinesis Data Streams Documentation)* |
| **AWS – Kinesis Firehose** | Firehose continuously ingests streaming data and automatically delivers it to storage/analytics services like **S3, Redshift, and OpenSearch**, with fully automated scaling. *(Source: “What is Amazon Data Firehose?” – Amazon Data Firehose Documentation)* |
| **Azure – Event Hubs** | Event Hubs ingests **millions of events per second** for applications that generate massive volumes of telemetry or logs. *(Source: “Azure Event Hubs: Data Streaming Platform with Kafka Support” – Azure Event Hubs 2024)* |
| **Azure – Event Hubs (Throughput Units)** | Ingestion performance scales by adding **Throughput Units (TUs)** or **Processing Units (PUs)**, allowing higher events-per-second capacity. *(Source: “Scalability – Azure Event Hubs” – Azure Event Hubs Documentation 2024)* |
| **GCP – Pub/Sub** | Pub/Sub provides global-scale ingestion, handling **millions of messages per second**, with automatic scaling and low latency. *(Source: “What is Pub/Sub?” – Google Cloud Documentation 2025)* |
| **GCP – Pub/Sub Publisher Performance** | Pub/Sub publishers can send extremely large message volumes using **HTTP or gRPC**, enabling high-throughput, low-latency ingestion into Google Cloud services. *(Source: “Publish Messages to Topics” – Pub/Sub Documentation 2025)* |
| **GCP – Pub/Sub Lite** | Pub/Sub Lite enables **low-cost, high-volume ingestion** for streaming applications that need large throughput but at reduced cost compared to standard Pub/Sub. *(Source: Pub/Sub Lite Documentation)* |

<br>

## e) Stream Analytics 

- **AWS** : Amazon Kinesis Data Analytics for SQL is a data stream processing engine that helps you run your own SQL code against streaming sources to perform time series analytics, feed real-time dashboards, and create real-time metrics. AWS has made the decision to discontinue Kinesis Data Analytics for SQL, effective January 27, 2026. Kinesis Data Analytics for SQL, which was launched in 2016, predates several popular AWS data stream processing offerings, such as Amazon Managed Service for Apache Flink and Amazon Managed Service for Apache Flink Studio. We have found that customers often want to use these newer offerings over. Amazon Managed Service for Apache Flink is a serverless, low-latency, highly scalable, and highly available real-time stream processing service. Apache Flink is a distributed open source engine for processing data streams. Kinesis Data Analytics for SQL (Payne, 2024).

- **Azure**: Azure Stream Analytics is a fully managed stream processing engine that is designed to analyze and process large volumes of streaming data with sub-millisecond latencies. You can build a streaming data pipeline using Stream Analytics to identify patterns and relationships in data that originates from various input sources including applications, devices, sensors, clickstreams, and social media feeds (Introduction to azure stream analytics - azure stream analytics, 2024). 

- **GCP**:  Dataflow is a Google Cloud service that provides unified stream and batch data processing at scale. Dataflow is designed to support batch and streaming pipelines at large scale. Data is processed in parallel, so the work is distributed across multiple VMs. Use Dataflow to create data pipelines that read from one or more sources, transform the data, and write the data to a destination. When you run a Dataflow job, the Dataflow service allocates a pool of worker VMs to execute the pipeline. You don't need to provision or manage these VMs. When the job completes or is cancelled, Dataflow automatically deletes the VMs (Dataflow overview | google cloud documentation, 2025). 


#### Stream Analytics Comparison

| Cloud Provider | Native Stream Analytics Service | Core Engine / Technology | key features |
|----------------|--------------------------------|---------------------------|---------------------|
| **AWS** | **Amazon Managed Service for Apache Flink** | Apache Flink | • Fully managed real-time analytics engine <br>• Supports SQL, Java, Scala, Python via Flink <br>• High-throughput, stateful stream processing <br>• Successor to *Kinesis Data Analytics for SQL* (retiring Jan 2026) <br>**Reference:** *Amazon Kinesis Data Analytics for SQL Applications Discontinuation – AWS Documentation*; Payne (2024) |
| **Azure** | **Azure Stream Analytics (ASA)** | SQL Stream Processing + UDFs | • Real-time analytics with intuitive SQL query model <br>• Built-in windowing & temporal functions <br>• Native integration with Event Hubs and IoT Hub <br>• Outputs to Power BI, SQL DB, Cosmos DB, Azure Storage <br>**Reference:** *Introduction to Azure Stream Analytics – Microsoft Documentation* (2024) |
| **GCP** | **Google Cloud Dataflow** | Apache Beam | • Unified batch + streaming data pipelines <br>• Autoscaling and autoshrinking compute model <br>• Supports Java, Python, and SQL via Beam <br>• High reliability through Beam’s mature open-source SDK <br>**Reference:** *Streaming Pipelines – Cloud Dataflow Documentation, Google Cloud* (2025) |

<br>

# 4. Use Case Analysis
## Scenario 1: WhatsApp – Instant Messaging and Real-Time Communication

WhatsApp is one of the world’s largest messaging platforms, serving billions of users who expect messages, calls, and status updates to be delivered instantly. Every time a user sends a text, voice note, or image, the application must process and route the message in real time to ensure it is received within milliseconds. WhatsApp also provides real-time features such as typing indicators, read receipts, online/offline presence, and live location sharing, which all require continuous bidirectional communication between the client and backend servers.
To support this level of responsiveness, WhatsApp relies on scalable real-time messaging protocols such as WebSockets, distributed databases, and a global network infrastructure capable of handling millions of events per second. The application must also manage high-volume message delivery, maintain end-to-end encryption, and provide real-time synchronization across multiple user devices. This makes WhatsApp a strong example of a cloud-ready, real-time application with strict latency and reliability requirements (Kumar, 2025).
•	One-to-one messaging
•	Group messaging
•	Message history & syncing across devices
•	Message delivery status (sent, delivered, read)
•	Online/offline presence
•	Media sharing

The architecture has chat system across four distinct layers:
1.	Client Layer: Contains the user-facing applications (Mobile, Web, and Desktop)
2.	API Gateway Layer: Serves as the single entry point for all client interactions
3.	Service Layer: Houses the core business logic microservices
4.	Data & Infrastructure Layer: Manages persistent storage and messaging infrastructure
Service Layer Components
•	Chat Service: The central component handling message processing and routing
•	Presence Service: Tracks user online/offline status and availability
•	Notification Service: Manages push notifications to all client platforms
•	Group Manager: Handles group creation, membership, and permissions
•	Delivery Tracker: Monitors message delivery status (the “read receipts” feature)
Data & Infrastructure Layer Components
•	Message DB: Stores all message content and metadata
•	User DB: Manages user profiles and authentication data
•	Offline Queue: Buffers messages for offline users
•	Real-time Pub/Sub: Provides real-time event broadcasting
•	Analytics Store: Captures system metrics and usage patterns
 
 <br>

**Recommended CSP:**
**AWS** is the best fit for this scenario because it offers tightly integrated, globally distributed real-time services—such as API Gateway WebSockets, DynamoDB, ElastiCache, and Lambda—that deliver the low latency, high concurrency, and seamless scalability required for WhatsApp-style instant messaging.
<br>

| Domain                           | AWS Unique Advantage (vs. Azure & GCP)                                             | Azure                                           | GCP                                             |
|----------------------------------|--------------------------------------------------------------------------------------|--------------------------------------------------|--------------------------------------------------|
| **API Management (REST)**        | API Gateway supports **REST + WebSockets** in the same fully managed service        | API Management (no built-in WebSockets)          | Apigee (no built-in WebSockets)                 |
| **GraphQL**                      | **AppSync**: native GraphQL with real-time, subscriptions, and managed resolvers     | No native GraphQL service                        | No native GraphQL service                        |
| **WebSockets**                   | Fully managed WebSockets via API Gateway (auto-scaling, pay-per-message)            | SignalR works well but requires more setup        | No managed WebSocket service                     |
| **Data Streaming**               | Kinesis Data Streams is a **native high-throughput streaming service**               | Event Hubs (similar but more enterprise-focused) | Pub/Sub (different model, message-based)         |
| **Stream Analytics**             | Managed Service for Apache Flink integrates directly with Kinesis and S3             | Stream Analytics (SQL-based processing)           | Dataflow (Apache Beam-based processing)          |
| **Data Ingestion**               | Direct ingestion pipeline **S3 ↔ Kinesis ↔ Lambda**, fully serverless               | Data Factory + Event Hub                         | Pub/Sub + Dataflow + Cloud Storage               |
<br>

- **Performance:** AWS provides API Gateway with WebSocket support, Amazon ElastiCache for low-latency data caching, and DynamoDB for highly available, scalable storage. This stack allows sub-second message delivery and real-time updates across millions of users.
- **Ease of Integration:** AWS services integrate seamlessly with serverless functions (Lambda), messaging services (SNS, SQS), and authentication (Cognito), enabling a fully managed, end-to-end real-time messaging solution.
- **Ecosystem**: AWS offers a mature, global infrastructure with extensive regions and availability zones, making it easier to deploy globally distributed services like WhatsApp.
- **Cost:** Pay-as-you-go pricing (per-request billing for API Gateway, per-read/write for DynamoDB) allows efficient scaling according to message volume, which is ideal for large messaging workloads.

**AWS’s** fully-managed real-time services, combined with its strong global infrastructure, make it the best fit for WhatsApp-like applications where instant delivery and high concurrency are critical.

## Scenario 2: Uber – Real-Time Ride Matching and Live Location Tracking
Uber is a real-time, location-based service that depends heavily on instant data processing. When a rider requests a trip, Uber must immediately identify nearby drivers, calculate estimated arrival times, and match the rider with the most appropriate driver within seconds. Throughout the trip, both the rider and driver continuously send live GPS updates, and the system must update maps and positions in real time (Bhat  et al., 2024).
Uber uses event streaming, WebSockets, and highly scalable API services to manage these rapid location updates. The backend must handle millions of simultaneous users, each generating continuous data streams that feed into real-time analytics systems for pricing, route optimization, surge calculations, and trip monitoring. Any delay in processing location or matching data would result in a poor user experience or failed trip assignments. Therefore, Uber demonstrates the core requirements of a real-time application: low latency, high throughput, and dynamic, continuous data processing.
<br>

| Feature / Requirement         | AWS                               | Azure                          | GCP                                      |
|-------------------------------|----------------------------------|--------------------------------|-----------------------------------------|
| **Real-Time Messaging**       | API Gateway with WebSocket support | SignalR Service               | Pub/Sub                                  |
| **Stream Processing / Analytics** | Kinesis / Apache Flink          | Stream Analytics               | Dataflow (Apache Beam)                   |
| **Scalable Backend Microservices** | Lambda / EC2 / ECS             | Azure Functions / App Service  | Cloud Run / GKE                          |
| **Low-Latency Global Updates** | High, via AWS global infrastructure | Moderate, enterprise/hybrid focus | High, global scalability with Pub/Sub & Dataflow |
| **Ease of Integration**       | Seamless with AWS services (SNS, SQS, DynamoDB) | Integrates with Azure services | Natural integration with Dataflow, BigQuery, Cloud Functions |
| **Cost Efficiency**           | Pay-per-use, scaling per service  | Tiered subscriptions, more enterprise-oriented | Pay-per-use for Pub/Sub & Dataflow, efficient for variable workloads |
| **Best Use Case**             | High-concurrency real-time messaging apps | Hybrid enterprise applications | Real-time ride-matching & large-scale location-based services |
<br>

**Recommended CSP:** GCP

- **Performance:** GCP provides Pub/Sub for real-time messaging, Dataflow for stream processing, and Cloud Run/GKE for scalable backend microservices. This architecture handles continuous GPS streams and rapid ride-matching calculations with low latency.
- **Ease of Integration:** Pub/Sub integrates naturally with Dataflow pipelines, BigQuery for analytics, and Cloud Functions for serverless event processing, simplifying the design of a globally distributed ride-sharing platform.
- **Ecosystem:** GCP excels in analytics and machine learning services, enabling real-time surge pricing, dynamic routing, and predictive driver-rider matching. Its managed streaming and analytics services reduce operational overhead.
- **Cost**: GCP’s pay-per-use model for Pub/Sub and Dataflow is cost-efficient for dynamic workloads with unpredictable traffic spikes.

**GCP’s** is recommended because its native combination of Pub/Sub for real-time messaging, Dataflow for continuous stream processing, and globally scalable microservices (Cloud Run/GKE) aligns perfectly with Uber’s need for low-latency location updates, dynamic event streaming, and continuous analytics at massive scale.

<br>

# 5. Conclusion

This report analyzed AWS, Azure, and GCP services for real-time and remote data applications, focusing on API management, GraphQL, WebSockets, data streaming, and stream analytics. AWS provides a highly integrated, serverless ecosystem with API Gateway, AppSync, and Kinesis/Flink, enabling low-latency, high-concurrency solutions ideal for instant messaging applications like WhatsApp. Azure offers enterprise-grade services, including API Management, SignalR, and Stream Analytics, excelling in hybrid cloud scenarios and secure, SQL-based streaming pipelines, making it well-suited for large organizations with complex governance needs. GCP emphasizes global scalability and event-driven architectures, leveraging Pub/Sub, Dataflow, and third-party GraphQL engines to support large-scale, real-time applications like Uber, where continuous data ingestion and low-latency analytics are critical. Overall, the choice of cloud provider should align with application requirements: AWS for fully managed real-time messaging, Azure for hybrid and enterprise workloads, and GCP for globally distributed, high-throughput, and event-driven applications requiring flexibility and scalability.

<br>

# AI Usage Disclosure

This report was drafted and structured using generative AI tools to assist in organizing content, summarizing technical comparisons, and refining grammar and phrasing. All interpretations, analysis, and recommendations reflect the author’s understanding of the material. AI was used for brainstorming, drafting tables, and editing for clarity. All final content, insights, and conclusions were verified and contextualized by the author.

<br>

# 6. References


- Alexandria Garcia-Verdin. (2022, March 12). Apollo scales GraphQL platform using GKE | Google Cloud Blog. Google. https://cloud.google.com/blog/topics/developers-practitioners/apollo-scales-graphql-platform-using-gke 
- Amazon API gateway pricing. (n.d.-a). https://aws.amazon.com/api-gateway/pricing/ 
- Amazon API gateway quotas - amazon API gateway. (n.d.-b). https://docs.aws.amazon.com/apigateway/latest/developerguide/limits.html 
- Amazon kinesis data analytics for SQL applications discontinuation - amazon kinesis data analytics for SQL Applications Developer Guide. (n.d.-c). https://docs.aws.amazon.com/kinesisanalytics/latest/dev/discontinuation.html 
- Amazon kinesis data analytics for SQL applications discontinuation - amazon kinesis data analytics for SQL Applications - - - - - Developer Guide. (n.d.-d). https://docs.aws.amazon.com/kinesisanalytics/latest/dev/discontinuation.html 
- API management - amazon API gateway - AWS. (n.d.-e). https://aws.amazon.com/api-gateway/ 
- Auto scale azure SIGNALR service. Auto scale Azure SignalR Service | Microsoft Learn. (2022, September 19). https://learn.microsoft.com/en-us/azure/azure-signalr/signalr-howto-scale-autoscale 
- AWS AppSync documentation - Amazon.com. (n.d.-f). https://aws.amazon.com/documentation-overview/appsync/ 
- Azure API management - overview and key concepts. Azure API Management - Overview and Key Concepts | Microsoft Learn. (n.d.). https://learn.microsoft.com/en-us/azure/api-management/api-management-key-concepts 
- Azure event hubs: Data Streaming platform with Kafka support - azure event hubs. Azure Event Hubs: Data streaming platform with Kafka support - Azure Event Hubs | Microsoft Learn. (2024, December 17). https://learn.microsoft.com/en-ca/azure/event-hubs/event-hubs-about 
- Bhat , S., Mathew, M., Khune, A., & Mahadeva Iyer, A. (2024, May 30). Modernizing uber’s batch data infrastructure with Google Cloud Platform | Uber Blog. https://www.uber.com/en-CA/blog/modernizing-ubers-data-infrastructure-with-gcp/ 
- Capture streaming events - azure event hubs. Capture Streaming Events - Azure Event Hubs | Microsoft Learn. (2025, November 18). https://learn.microsoft.com/en-ca/azure/event-hubs/event-hubs-capture-overview 
- Google. (2025a, November 11). Publish messages to topics  |  pub/sub  |  google cloud documentation. Google. https://cloud.google.com/pubsub/docs/publisher 
- Google. (2025b, November 11). Streaming pipelines  |  cloud dataflow  |  google cloud documentation. Google. https://cloud.google.com/dataflow/docs/concepts/streaming-pipelines 
- Google. (2025c, November 11). What is pub/sub?  |  google cloud documentation. Google. https://docs.cloud.google.com/pubsub/docs/overview 
- Google. (2025d, November 12). Dataflow overview  |  google cloud documentation. Google. https://docs.cloud.google.com/dataflow/docs/overview 
- Google. (2025e, November 18). Using graphql  |  Apigee  |  google cloud documentation. Google. https://docs.cloud.google.com/apigee/docs/api-platform/develop/graphql 
- Google. (2025f, November 20). Firebase realtime database. Google. https://firebase.google.com/docs/database 
- Google. (2025g, November 20). Maximum concurrent requests for services  |  cloud run  |  google cloud. Google. https://cloud.google.com/run/docs/about-concurrency 
- Google. (2025h, November 20). Using websockets  |  cloud run  |  google cloud. Google. https://cloud.google.com/run/docs/triggering/websockets 
- Google. (n.d.-a). About API gateway  |  google cloud documentation. Google. https://docs.cloud.google.com/api-gateway/docs/about-api-gateway 
- Google. (n.d.-b). Pricing  |  API gateway  |  google cloud. Google. https://cloud.google.com/api-gateway/pricing 
- Introduction to azure stream analytics - azure stream analytics. Introduction to Azure Stream Analytics - Azure Stream Analytics | Microsoft Learn. (2024a, December 17). https://learn.microsoft.com/azure/stream-analytics/stream-analytics-introduction 
- Introduction to azure stream analytics - azure stream analytics. Introduction to Azure Stream Analytics - Azure Stream Analytics | Microsoft Learn. (2024b, December 17). https://learn.microsoft.com/en-us/azure/stream-analytics/stream-analytics-introduction 
- Iyer, S., & Craig, W. (2022, June 28). Global developers and customers can now leverage Hasura’s graphql on google cloud. Global Press Release & Newswire Distribution Services. https://www.businesswire.com/news/home/20220628005477/en/Global-Developers-and-Customers-Can-Now-Leverage-Hasuras-GraphQL-on-Google-Cloud 
- Kumar, A. (2025a, May 15). Designing a real-time chat app (WhatsApp, slack) | by Arvind Kumar | Medium. https://codefarm0.medium.com/designing-a-real-time-chat-app-whatsapp-slack-bf17912356d7 
- Kumar, A. (2025b, May 15). Designing a real-time chat app (WhatsApp, slack) | by Arvind Kumar | Medium. https://codefarm0.medium.com/designing-a-real-time-chat-app-whatsapp-slack-bf17912356d7 
- Lawton, G. (2018, August 20). Compare cloud API management tools from AWS, Azure and google: TechTarget. Search Cloud Computing. https://www.techtarget.com/searchcloudcomputing/tip/Compare-cloud-API-management-tools-from-AWS-Azure-and-Google 
- Munns, C. (2018, December 18). Announcing websocket apis in Amazon Api Gateway | AWS compute blog. https://aws.amazon.com/blogs/compute/announcing-websocket-apis-in-amazon-api-gateway/ 
- Overview of websocket apis in API gateway - amazon API gateway. (n.d.-g). https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api-overview.html 
- Payne, J. (2024, October 17). Migrate from Amazon kinesis data analytics for SQL to Amazon Managed Service for Apache Flink and Amazon Managed Service for Apache flink studio | AWS big data blog. https://aws.amazon.com/blogs/big-data/migrate-from-amazon-kinesis-data-analytics-for-sql-to-amazon-managed-service-for-apache-flink-and-amazon-managed-service-for-apache-flink-studio/ 
- Plan and manage costs for Azure API Management. Plan and Manage Costs for Azure API Management | Microsoft Learn. (n.d.). https://learn.microsoft.com/en-us/azure/api-management/plan-manage-costs 
- Quotas for configuring and running a websocket in API gateway - amazon API gateway. (n.d.-h). https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-execution-service-websocket-limits-table.html 
- Scalability - azure event hubs - azure event hubs. Scalability - Azure Event Hubs - Azure Event Hubs | Microsoft Learn. (2024, December 12). https://learn.microsoft.com/azure/event-hubs/event-hubs-scalability 
- Scale an instance of Azure SIGNALR service. Scale an instance of Azure SignalR Service | Microsoft Learn. (2023, December 15). https://learn.microsoft.com/azure/azure-signalr/signalr-howto-scale-signalr 
- Support for graphql apis - azure API management. Support for GraphQL APIs - Azure API Management | Microsoft Learn. (2025, September 30). https://learn.microsoft.com/en-us/azure/api-management/graphql-apis-overview 
- What is Amazon Data Firehose? - amazon data firehose. (n.d.-i). https://docs.aws.amazon.com/firehose/latest/dev/what-is-this-service.html 
- What is Amazon kinesis data streams? - amazon kinesis data streams. (n.d.-j). https://docs.aws.amazon.com/streams/latest/dev/introduction.html 
- What is Azure Signalr Service?. Microsoft Learn. (2023, November 11). https://learn.microsoft.com/en-us/azure/azure-signalr/signalr-overview 