# Spec-Driven Todo - Multi-Phase Evolution

> **🏆 Enterprise-Grade Todo Application | Project Evolution: "The Journey to Cloud-Native"**

<div align="center">

[![Production](https://img.shields.io/badge/🚀_Production-LIVE-00C851?style=flat-square&labelColor=1a1a1a&color=00C851)](https://spec-driven-todo-app-eight.vercel.app/)
[![Author](https://img.shields.io/badge/Author-Daniyal_Sardar-blue?style=flat-square&labelColor=1a1a1a)](https://github.com/DaniyalSardarofficial)
[![Status](https://img.shields.io/badge/Status-✓_Completed-6C63FF?style=flat-square&labelColor=1a1a1a&color=6C63FF)](#project-highlights)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.31-326CE5?style=flat-square&logo=kubernetes&logoColor=white&labelColor=1a1a1a)](https://kubernetes.io/)
[![Next.js](https://img.shields.io/badge/Next.js-16.1-000000?style=flat-square&logo=next.js&logoColor=white&labelColor=1a1a1a)](https://nextjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Python_3.13-009688?style=flat-square&logo=fastapi&logoColor=white&labelColor=1a1a1a)](https://fastapi.tiangolo.com/)

</div>

A comprehensive demonstration of **Spec-Driven Development** methodology, evolving from a console app to a cloud-native, event-driven application with AI capabilities—showcasing modern software engineering practices, cloud deployment, and production-ready architecture.

## 📚 Project Overview

This repository showcases the evolution of a todo application from a simple console program to a full-stack web application, built entirely following spec-driven principles with advanced AI integration.

### **Development Roadmap**

- **Phase I**: Console-based todo application (Python/TypeScript) ✅
- **Phase II**: Full-stack web application (Next.js + FastAPI + PostgreSQL) ✅
- **Phase III**: AI Chatbot with MCP tools (Natural language task management) ✅
- **Phase IV**: Kubernetes deployment (Minikube + Helm Charts) ✅
- **Phase V**: Cloud deployment with event-driven architecture ✅

## 🎯 Project Links

| Resource | Link | Status |
|----------|------|--------|
| **GitHub Repository** | [DaniyalSardarofficial/spec-drive-todo-app](https://github.com/DaniyalSardarofficial/spec-drive-todo-app) | 📦 Public |
| **Live Production App** | [spec-driven-todo-app-eight.vercel.app](https://spec-driven-todo-app-eight.vercel.app/) | 🟢 Online |
| **API Documentation** | [/docs endpoint](https://github.com/DaniyalSardarofficial/spec-drive-todo-app) | 📖 Swagger |

## 🛠️ Technology Stack

### **Frontend**
- **Next.js 16.1.1** (App Router, React 19.2.3, TypeScript 5.7.2)
- **Tailwind CSS 3.4.17**, Better Auth 1.4.10
- **OpenAI ChatKit React**, Self-hosted fonts

### **Backend**
- **FastAPI** (Python 3.13), SQLModel ORM
- **JWT Authentication**, Bcrypt password hashing
- **OpenAI GPT-4o integration**, MCP tools

### **Infrastructure & DevOps**
- **Container Orchestration**: Kubernetes 1.31 (Minikube + GKE)
- **Containerization**: Docker multi-stage builds
- **Event Streaming**: Apache Kafka
- **Service Mesh**: Dapr (Pub/Sub, State Store, Jobs, Secrets)

---

## 🛡️ Security & SOC Implementation
*As a Computer Science student focused on Cybersecurity, this project incorporates enterprise-grade security practices:*

* **JWT User Isolation**: Strict isolation at the database layer ensuring users can only access their own data via verified JSON Web Tokens.
* **Bcrypt Hashing**: Industry-standard password encryption to prevent credential exposure.
* **Secure Secrets Management**: Utilization of Environment Variables and Kubernetes Secrets to prevent API key leakage in version control.
* **Audit-Ready Logging**: Backend implementation allows for comprehensive logging of API requests, essential for SOC monitoring and incident response.

---

## 🎯 Project Highlights



**Advanced Cloud Features:**
- 🤖 **AI Chatbot Integration** - Integrated OpenAI GPT-4o with MCP tools for natural language task management.
- 🔄 **Task Automation** - Implemented recurring tasks with daily, weekly, and monthly scheduling.
- 📅 **Intelligent Scheduling** - Due dates, reminders, and priority-based task organization.
- 📊 **Event-Driven Architecture** - Kafka integration for scalable, decoupled task processing.

---

## 📁 Repository Structure

```text
spec-drive-todo-app/
├── phase-1-console/          # Phase I: Console Application
├── phase-2-fullstack/        # Phase II + III: Web App + AI Chatbot
│   ├── backend/              # FastAPI + SQLModel
│   │   ├── src/
│   │   │   ├── agent/        # 🤖 OpenAI Agent logic
│   │   │   ├── mcp/          # 🔐 Model Context Protocol tools
│   ├── frontend/             # Next.js 16 + Tailwind
├── phase-4-kubernetes/       # K8s manifests, Helm charts, and Dockerfiles
└── docker-compose.yml        # Local development setup

🚀 Quick Start (Local Docker)
Bash
git clone [https://github.com/DaniyalSardarofficial/spec-drive-todo-app.git](https://github.com/DaniyalSardarofficial/spec-drive-todo-app.git)
cd spec-drive-todo-app/phase-2-fullstack
docker-compose up --build

## 👨‍💻 Author

**Daniyal Ahmed** *Computer Science Student & Cybersecurity Enthusiast* [GitHub Profile](https://github.com/DaniyalSardarofficial)

---

<div align="center">

**Made with ❤️ by Daniyal Ahmed** *Built with precision using AI-First Development and Cloud-Native Architectures.*

</div>