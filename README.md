# Spec-Driven Todo - Multi-Phase Evolution

> **🏆 Enterprise-Grade Todo Application | Project Evolution: "The Journey to Cloud-Native"**

<div align="center">

[![Production](https://img.shields.io/badge/🚀_Production-LIVE-00C851?style=flat-square&labelColor=1a1a1a&color=00C851)](https://github.com/DaniyalSardarofficial/spec-drive-todo-app)
[![Status](https://img.shields.io/badge/Status-✓_Completed-6C63FF?style=flat-square&labelColor=1a1a1a&color=6C63FF)](#project-highlights)
[![Google Cloud](https://img.shields.io/badge/Google_Cloud-GKE-4285F4?style=flat-square&logo=google-cloud&logoColor=white&labelColor=1a1a1a)](https://cloud.google.com/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.31-326CE5?style=flat-square&logo=kubernetes&logoColor=white&labelColor=1a1a1a)](https://kubernetes.io/)
[![Next.js](https://img.shields.io/badge/Next.js-16.1-000000?style=flat-square&logo=next.js&logoColor=white&labelColor=1a1a1a)](https://nextjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Python_3.13-009688?style=flat-square&logo=fastapi&logoColor=white&labelColor=1a1a1a)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&logo=postgresql&logoColor=white&labelColor=1a1a1a)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-Optimized-2496ED?style=flat-square&logo=docker&logoColor=white&labelColor=1a1a1a)](https://www.docker.com/)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o-412991?style=flat-square&logo=openai&logoColor=white&labelColor=1a1a1a)](https://openai.com/)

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
| **Vercel Deployment** | [spec-drive-todo-app.vercel.app](https://spec-drive-todo-app.vercel.app) | 🟢 Online |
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
- **Package Management**: Helm Charts
- **Event Streaming**: Apache Kafka
- **Service Mesh**: Dapr (Pub/Sub, State Store, Jobs, Secrets)

---

## 🎯 Project Highlights



**Advanced Cloud Features:**
- 🤖 **AI Chatbot Integration** - Integrated OpenAI GPT-4o with MCP tools for natural language task management.
- 🔄 **Task Automation** - Implemented recurring tasks with daily, weekly, and monthly scheduling.
- 📅 **Intelligent Scheduling** - Due dates, reminders, and priority-based task organization.
- 🔍 **Global Search** - Comprehensive filtering by priority, tags, status, and dates.
- 📊 **Event-Driven Architecture** - Kafka integration for scalable, decoupled task processing.
- 🚀 **Cloud-Native Resilience** - Utilizing Dapr Pub/Sub and State Stores for highly available services.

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
│   │   ├── app/
│   │   │   ├── dashboard/    # Task management dashboard
│   │   │   ├── chat/         # AI Assistant interface
├── phase-4-kubernetes/       # K8s manifests, Helm charts, and Dockerfiles
├── README.md                 # Project Documentation
└── docker-compose.yml        # Local development setup