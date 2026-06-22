# Team Knowledge Base Wiki

Modern full-stack personal/team knowledge management application
**Backend**: FastAPI + PostgreSQL
**Frontend**: React + TypeScript + Vite + Tailwind

<p align="center">
  <img src="https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind" />
  <img src="https://img.shields.io/badge/docker-%230db7ed.svg?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
</p>

## ✨ Features (current & planned)

- JWT Authentication & user management
- Create, read, update, delete knowledge entries
- Rich text editing (planned: markdown / tiptap / lexical)
- Dashboard with recent activity & statistics
- Responsive design
- Docker & docker-compose ready

## 🚀 Quick Start (Docker — recommended)

```bash
# 1. Clone repository
git clone https://github.com/bundlab/team-knowledge-base-wiki.git
cd team-knowledge-base-wiki

# 2. Copy environment files
cp .env.example .env
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env

# 3. (optional) change passwords / secrets

# 4. Start everything
docker compose up -d --build
```

## Project Structure
```text
team-knowledge/
├── backend/                  → FastAPI application
├── frontend/                 → React + Vite + TS application
├── docker-compose.yml
├── .github/workflows/ci.yml  → basic CI pipeline
└── README.md
```

## 🤝 Contributing
Contributions are welcome!
Feel free to submit pull requests.


## 📜 License
MIT License


## 👨‍💻 Author
Abdullahi Bundi


## ⭐ Support
If you like this project:

* ⭐ Star the repository
* 🍴 Fork the project
* 🛠 Contribute improvements

## 📢 Project Status
🚧 **Active Development**

More features and improvements coming soon.
