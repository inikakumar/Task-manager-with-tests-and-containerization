![CI](https://github.com/inikakumar/Task-manager-with-tests-and-containerization/actions/workflows/ci.yml/badge.svg)

# 📝 Task Manager — Full Stack Application (with Test Suite)

A full-stack Task Management application built with **Spring Boot 4** (backend) and **React + Vite** (frontend). Users can create, track, filter, and manage tasks with priorities and due dates.

This version adds a **complete test suite** covering all three layers of the backend — repository, service, and controller — so every change is verified before it ships. It also includes an automated **CI/CD pipeline** and Docker containerization.

---

## ✅ CI Pipeline Proof

The project uses GitHub Actions for Continuous Integration. Every push and pull request runs the full test suite on a clean Ubuntu machine. 

Here is proof that the CI pipeline actively catches broken code and prevents it from being merged:

| ❌ Intentionally Broken Code | ✅ Restored & Passing Code |
| :---: | :---: |

<img width="752" height="738" alt="Screenshot 2026-12-13 at 1 43 36 PM" src="https://github.com/user-attachments/assets/2ae97c1b-af9c-472e-a9e1-cea9c6d8b9ae" />

-----

<img width="752" height="738" alt="Screenshot 2026-12-13 at 1 45 33 PM" src="https://github.com/user-attachments/assets/c5593f69-6015-40cb-8878-84a89e430337" />

## 🚀 Features

- 📋 **CRUD Operations:** Create, Read, Update (Mark as Complete), and Delete tasks
- 🚦 **Priority Levels:** `LOW`, `MEDIUM`, `HIGH` with color-coded badges
- 🔀 **Smart Sorting:** Tasks sorted by priority (High → Low), then earliest due date
- 🔍 **Dynamic Filtering:** Filter by completion status and priority level
- ⚠️ **Validation & Error Handling:** Backend validation with structured error responses (400 / 404 / 500)
- 📱 **Responsive UI:** Clean, modern interface built with custom CSS

---

## 🧪 Test Suite

| Test class | Type | Tests | What it verifies |
|---|---|---|---|
| `TaskRepositoryTest` | `@DataJpaTest` + H2 | 3 | Auto-generated SQL queries + entity mapping |
| `TaskServiceTest` | Mockito (`@Mock`) | 6 | Business logic — creation, lookup, sorting, completion, deletion |
| `TaskControllerTest` | `@WebMvcTest` + `MockMvc` | 8 | HTTP status codes + JSON responses for every endpoint |
| **Total** | | **17** | |

Run the full suite:

```bash
./mvnw test
```

**All 17 tests pass in under 5 seconds** — no MySQL required (repository tests use an in-memory H2 database) ⚡.

---

## 🛠️ Tech Stack

**Backend:**
- ☕ Java 17+
- 🚀 Spring Boot 4 (Web MVC, Data JPA)
- 🗄️ Hibernate
- 🧪 H2 (test scope)
- 📦 Maven

**Testing & CI/CD:**
- 🧪 JUnit 5
- 🎭 Mockito
- ✅ AssertJ
- 🌐 MockMvc
- 🏷️ `@DataJpaTest`, `@WebMvcTest`
- 🤖 GitHub Actions (CI Pipeline)

**Frontend:**
- ⚛️ React + Vite
- 📡 Axios
- 🎨 Custom CSS

---

## 📂 Project Structure

```
Project-3---task-manager-with-tests/
├── .github/workflows/ci.yml                 # CI Pipeline configuration
├── src/
│   ├── main/java/com/inika/task_manager/    # Backend source
│   │   ├── TaskController.java
│   │   ├── TaskService.java
│   │   ├── TaskRepository.java
│   │   ├── Task.java
│   │   ├── TaskRequestDTO.java
│   │   ├── Priority.java
│   │   ├── TaskNotFoundException.java
│   │   └── GlobalExceptionHandler.java
│   └── test/java/com/inika/task_manager/    # Test suite
│       ├── TaskRepositoryTest.java
│       ├── TaskServiceTest.java
│       └── TaskControllerTest.java
├── pom.xml
└── task_manager_frontend/                   # React + Vite frontend
```

---

## ⚙️ Getting Started

### 📌 Prerequisites
- ☕ Java 17+ and Maven
- 🟢 Node.js and npm
- 🐬 MySQL (for running the app locally)

### 1️⃣ Run the Backend

```bash
./mvnw spring-boot:run
```

Backend runs on `http://localhost:8080` 🌍.

### 2️⃣ Run the Frontend (second terminal)

```bash
cd task_manager_frontend
npm install
npm run dev
```

Frontend runs on `http://localhost:5173` 🌍.

### 3️⃣ Run the Tests

```bash
./mvnw test
```

No MySQL needed — tests use an in-memory H2 database 🧪.

---

## 📦 Docker / Containerization

The app can also run as **three containers** — one for each piece — so it works on **any machine with only Docker installed**. No Java, Node, Maven, or MySQL needed on the host machine.

### 🧩 Why three containers?

Each piece of the app is packaged into its **own isolated box** (container). Every box carries its own runtime, so nothing has to be installed on the machine that runs it.

| Piece | What it contains | Why its own container |
|---|---|---|
| **Frontend** | React + Vite app, served by Nginx | Needs Node to build, then a web server (Nginx) to serve the files |
| **Backend** | Spring Boot app, running on Java | Needs Maven to compile, Java to run |
| **Database** | MySQL 8 | Pre-built official image — just downloaded, never built by us |

The three containers share a **private Docker network**, so they can talk to each other by name (the backend reaches the database at `db`, the frontend reaches the backend at `backend`). Nothing leaks to the outside except the ports we choose.

### 🔨 How each piece is packaged

**Frontend** — built in two stages. First a Node stage runs `npm install` and `npm run build` to produce the static site. Then those built files are copied into a small **Nginx** image, which serves them. The heavy Node build tools are thrown away after building, so the final image is small. A custom Nginx config also forwards any `/api/*` request to the backend container, so the browser and backend can communicate through the frontend.

**Backend** — also built in two stages. A Maven stage compiles the Spring Boot code into a runnable `.jar` file. Then only that `.jar` is copied into a small **Java 17** runtime image, which runs it. Maven, the JDK, and the source code are all left behind — they are only needed to *build*, not to *run*. The database connection details are supplied as environment variables when the container starts, so the same image works anywhere.

**Database** — no build step. The official `mysql:8` image is downloaded as-is. It's configured through environment variables (database name, username, password), and its data is stored in a **Docker volume** so it survives restarts.

### 🤔 Why multi-stage builds?

A single-stage build would leave Maven, the full JDK, all source files, and the entire dependency cache inside the final image — hundreds of megabytes of things that are never used at runtime. Multi-stage builds solve this by doing all the heavy work in an early stage, then copying only the finished artifact into a clean, slim final stage. The result is a much smaller, cleaner, and more secure image that contains exactly what's needed to run — nothing more.

### 🐳 Running with Docker

Everything starts with **one command**:

```bash
docker compose up --build
```

This builds the frontend and backend images, downloads the MySQL image, and starts all three containers in the right order (the database first, then the backend once the database is healthy, then the frontend). Once it's up:

| Service | Address |
|---|---|
| 🖥️ Frontend | `http://localhost:3000` |
| ⚙️ Backend | `http://localhost:8080` |
| 🗄️ Database | internal only (reachable by containers as `db`) |

To stop everything:

```bash
docker compose down
```

Add `-v` to also delete the stored database data.

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/tasks` | Create a task |
| `GET` | `/api/tasks` | List tasks (optional `?completed=` and `?priority=` filters) |
| `GET` | `/api/tasks/{id}` | Get one task |
| `PUT` | `/api/tasks/{id}` | Update a task |
| `PATCH` | `/api/tasks/{id}/complete` | Mark a task complete |
| `DELETE` | `/api/tasks/{id}` | Delete a task |

---

## 🤝 How to Contribute

This repository uses branch protection and CI pipelines to ensure code quality.

1. Create a new branch: `git checkout -b feat/my-change`
2. Make your changes, commit, and push to GitHub.
3. Open a Pull Request (PR) targeting the `main` branch.
4. Wait for the GitHub Actions CI check to pass (green ✅).
5. Once the CI check is green, the PR can be merged.

---

## 👩‍💻 Author

**Inika Kumar**
- 🐙 GitHub: [@inikakumar](https://github.com/inikakumar)
