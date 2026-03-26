# SwiftPay – Digital Wallet & P2P Payments Platform

SwiftPay is a full-stack digital payments platform that enables users to securely manage wallet balances, perform peer-to-peer (P2P) transfers, and simulate real-world payment workflows using webhook-based transaction processing.

The system is designed using a scalable monorepo architecture and models real fintech systems with asynchronous payment confirmation and transactional consistency.

---

## Features

- **Wallet Top-Up System**
  - Add money to wallet via simulated bank integration
  - Handles asynchronous confirmation using webhook events

- **Peer-to-Peer Transfers**
  - Instant transfers between users
  - Transaction history tracking and balance updates

- **User & Merchant Separation**
  - Independent flows for users and merchants
  - Secure data handling and access control

- **Real-Time Balance Updates**
  - Consistent wallet state management
  - Optimized database operations for reliability

- **Webhook-Based Payment Processing**
  - Simulates real banking systems
  - Handles pending → success/failure transaction lifecycle

- **Monorepo Architecture**
  - Built using Turborepo for better scalability and code sharing

- **Docker Support**
  - Containerized services for easy deployment

---

## Architecture Overview

SwiftPay is structured as a monorepo with multiple applications:

- **User App** – Handles wallet, transfers, and user interactions
- **Merchant App** – Manages merchant-side flows
- **Bank Webhook Service** – Simulates external payment gateway confirmations
- **Backend API (Express)** – Core business logic and transaction processing
- **Database (PostgreSQL + Prisma)** – Persistent storage and transaction management

---

## Tech Stack

**Frontend:**
- Next.js
- React
- Tailwind CSS

**Backend:**
- Node.js
- Express.js

**Database:**
- PostgreSQL
- Prisma ORM

**Infrastructure & Tools:**
- Turborepo
- Docker
- AWS (optional deployment)

---

## Payment Flow (How it Works)

1. User initiates a wallet top-up request  
2. Transaction is created with **pending status**  
3. Simulated bank webhook triggers payment confirmation  
4. System updates transaction status to **success**  
5. Wallet balance is updated accordingly  

This design mirrors real-world fintech systems where payment confirmation is asynchronous.

---

## Local Setup

Clone the repository:

```bash
git clone https://github.com/Mahee1911/SwiftPay-Digital-Wallet-P2P-Payments-Platform.git
cd swiftpay
```

Install dependencies:

```bash
npm install
```

Run the development environment:

```bash
npm run dev
```

(If using Docker)

```bash
docker-compose up --build
```

---

## Key Learnings

- Designing **transaction-safe financial systems**
- Handling **asynchronous workflows using webhooks**
- Building **scalable monorepo architectures**
- Managing **database consistency and concurrency**
- Implementing **real-world payment system patterns**

---

## Future Improvements

- Add authentication (JWT / OAuth)
- Integrate real payment gateway APIs (Stripe/Razorpay)
- Add rate limiting and fraud detection
- Improve observability (logging + monitoring)

---

## Author

Mahee Gadhiya  
MS Computer Science – California State University, Long Beach  

---

## Notes

This project is built for learning and demonstration purposes, inspired by modern digital payment systems.
