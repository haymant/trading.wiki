# Physical Infrastructure

## Cloud View

The platform is designed to be host on cloud, e.g., AWS. 

## Infra View

1. Local network
2. Compute
3. Storage
4. Database
5. Message queue
6. Security
7. Monitoring
8. Operational model

## Local network

### Dev

During dev, we'd support to run all services in a single dev machine, while database and message queues are open to access from the machine, e.g.,
- Database service:
  - Postgres 14
  - IP: 192.168.1.150
  - Port: 5432
  - Main database: postgres
  - Admin user: postgres
  - Admin credential: ***
  - Databases: trading (usr/pwd: trading/trading)
- Message queue service:
  - ActiveMQ 5.17
  - IP: 192.168.1.150
  - WebUI port: 8161 (open to localhost only)
  - Generic protocol acceptor port: 61616
  - Topics:
  - Queues: 

