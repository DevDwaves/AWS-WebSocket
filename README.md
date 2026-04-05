# 🚀 AWS WebSocket Chat Application

This project implements a serverless, real-time chat backend using AWS WebSocket APIs. It consists of three AWS Lambda functions that manage connection lifecycle and enable message broadcasting between clients.

## ✨ Features
- ⚡ Real-time communication using WebSockets  
- ☁️ Fully serverless architecture (no server management)  
- 📈 Scalable and event-driven design  
- 🗄️ Persistent connection tracking using DynamoDB  

## 🧩 Components

### 🔌 Connect Handler
- Triggered when a client establishes a WebSocket connection  
- Stores the `connectionId` in DynamoDB to track active users  

### 💬 Send Message Handler
- Triggered when a client sends a message  
- Retrieves all active connections from DynamoDB  
- Broadcasts messages to all clients using API Gateway Management API  

### ❌ Disconnect Handler
- Triggered when a client disconnects  
- Removes the `connectionId` from DynamoDB  

## 🛠️ Tech Stack
- Python (Boto3)  
- AWS Lambda  
- Amazon API Gateway (WebSocket API)  
- Amazon DynamoDB  

## 🎯 Use Case
This project demonstrates how to build scalable real-time systems like chat apps, live notifications, and collaborative tools using AWS serverless services.
![alt text](mermaid-diagram.png)