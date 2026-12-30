### Technical Lead · Node.js/TypeScript · MongoDB · IAM · AI agents

Technical Lead with 14 years in software engineering: distributed systems, MongoDB data architecture, identity & access management and event-driven integrations at scale.

🤖 **[mug-agents](https://github.com/Ajjya/mug-agents)** — a multi-agent system I'm building to run the routine work of MongoDB User Group Lisbon (in progress). LangGraph.js + NestJS + MongoDB, models on Ollama Cloud, local embeddings.
* Agents: inbox triage, task extraction from mail, event planner (timeline + checklist), speakers agent (drafts, follow-ups, thank-yous), retrieval agent suggesting speakers from past material
* Human in the loop: agents only prepare messages — I approve and send every one
* Spec-driven, with unit and integration tests (in-memory MongoDB) and eval harnesses

🏗️ **[Burrowmart](https://github.com/orgs/burrowmart/repositories)** — an event-driven microservices reference platform (NestJS, TypeScript, MongoDB, RabbitMQ, Redis, Kubernetes). Key patterns: orchestrated sagas, transactional outbox via MongoDB change streams, ABAC authorization with OPA/OPAL and Envoy sidecars.
* [order-service](https://github.com/burrowmart/order-service): order placement and the saga orchestrator
* [contracts](https://github.com/burrowmart/contracts): shared OpenAPI specs, TypeScript DTOs, RabbitMQ message contracts
* [ws-gateway](https://github.com/burrowmart/ws-gateway): realtime edge, one multiplexed WebSocket per client
* [notification-service](https://github.com/burrowmart/notification-service): persist-then-push notifications on MongoDB

⚡ [cf-worker-mdb](https://github.com/Ajjya/cf-worker-mdb): RAG chatbot on Cloudflare Workers AI + MongoDB Atlas Vector Search

✍️ Architecture blog: [archtenet.dev](https://archtenet.dev/) · Co-organizer of MongoDB User Group Lisbon · Talk: "Building a Microservices Infrastructure with MongoDB"
