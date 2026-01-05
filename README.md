Perfect! Here's your **final polished README** for ZapFlow, ready to use:

---

# ZapFlow

**ZapFlow** is a scalable and modular workflow platform designed to automate tasks across webhooks, email notifications, and the Solana blockchain. Built with modern technologies, ZapFlow ensures reliable performance, smooth integrations, and efficient handling of complex workflows.

---

## Features

* **Webhooks:** Trigger events and automate actions programmatically.
* **Email Notifications:** Automate sending and receiving emails with customizable templates.
* **Solana Blockchain Integration:** Leverage Solana for decentralized operations and blockchain-based workflows.
* **Scalable Architecture:** Built on Kafka for high-performance message streaming.
* **Full-Stack Solution:** Combines Next.js frontend with Node.js and Express backend.
* **Database Management:** Efficiently handle data using Prisma ORM with PostgreSQL.

---

## Tech Stack

* **Frontend:** Next.js
* **Backend:** Node.js, Express
* **Database:** PostgreSQL with Prisma ORM
* **Messaging:** Kafka
* **Blockchain:** Solana

---

## System Architecture

ZapFlow follows a modular structure with separate components for frontend, backend, workers, processors, and hooks. Kafka acts as the central messaging hub, ensuring scalable and reliable event-driven workflows.

<img width="1024" height="683" alt="image" src="https://github.com/user-attachments/assets/bdaca27a-bcae-48e1-8a52-4df8bfff2a8c" />


---

## Getting Started

### Prerequisites

Make sure the following are installed on your system:

* [Docker](https://www.docker.com/) (for containerized environments)
* [Node.js](https://nodejs.org/) (v18 or later)
* [Kafka](https://kafka.apache.org/) (for message brokering)

---

### Installation

1. **Clone the repository**

```bash
git clone https://github.com//sanjeevkumarray/zap-flow
cd zap-flow
```

2. **Set up environment variables**

In each folder containing a `.env.example` file, create a `.env` file and update it with your configuration.

3. **Install dependencies**

```bash
cd frontend && npm install
cd ../primary_backend && npm install
cd ../hooks && npm install
cd ../worker && npm install
cd ../processor && npm install
```

4. **Start Kafka (Docker-based)**

```bash
docker run -p 9092:9092 -d apache/kafka:3.9.0
docker exec -it <container_id> /bin/bash
bin/kafka-topics.sh --create --topic zap-events --bootstrap-server localhost:9092
```

5. **Run database migrations**

```bash
cd primary_backend && npx prisma migrate dev
cd ../hooks && npx prisma migrate dev
cd ../worker && npx prisma migrate dev
cd ../processor && npx prisma migrate dev
```

---

### Running the Application

* **Frontend**

```bash
cd frontend
npm run dev
```

* **Primary Backend**

```bash
cd primary_backend
tsc -b
node dist/index.js
```

* **Processor**

```bash
cd processor
tsc -b
node dist/index.js
```

* **Worker**

```bash
cd worker
tsc -b
node dist/index.js
```

* **Hooks**

```bash
cd hooks
tsc -b
node dist/index.js
```

Open your browser at [http://localhost:3000](http://localhost:3000) to access the application.

---

## Usage

* **Webhooks:** Configure URLs and trigger actions directly from the dashboard.
* **Emails:** Set up templates and automate notifications to users.
* **Blockchain:** Create workflows triggered by Solana blockchain events.

---

## Contributing

Contributions, issues, and feature requests are welcome! Please ensure code follows best practices and is thoroughly tested.

---

## License

This project is licensed under the MIT License.

---

