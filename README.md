# 🐳 15 Docker Commands for When a Container Won't Start

A practical, step-by-step troubleshooting cheat sheet for developers, DevOps engineers, and SREs when a Docker container fails to start, exits silently, or gets stuck in a crash loop.

---

## 🔍 1. What Happened to My Container?
Before changing configurations, gather context on why the container stopped and inspect its exit state.

| # | Command | Description |
| :--- | :--- | :--- |
| **01** | `docker compose ps -a` | List all containers in the current Compose project, including stopped or exited ones. |
| **02** | `docker ps -a` | List all local containers across the host, including those that have exited. |
| **03** | `docker logs --tail 50 app` | Show the last 50 log lines from the container named `app` to spot immediate errors. |
| **04** | `docker logs --timestamps app` | Add timestamps to log entries so you can correlate crashes with external events. |
| **05** | `docker inspect -f '{{.State.ExitCode}}' app` | Reveal the exact exit code after the container stops (e.g., `137` for OOMKilled, `127` for command not found). |

---

## ⚙️ 2. What Is Docker Trying to Run?
Startup failures often stem from misconfigured environment variables, incorrect paths, or unexpected image entrypoints.

| # | Command | Description |
| :--- | :--- | :--- |
| **06** | `docker compose config` | Display the fully resolved Compose configuration after merging files and substituting `.env` variables. |
| **07** | `docker inspect -f '{{.Path}} {{.Args}}' app` | Show the exact executable and arguments Docker is attempting to run inside the container. |
| **08** | `docker inspect -f '{{.Config.WorkingDir}}' app` | Verify the working directory (`WORKDIR`) configured for the container. |
| **09** | `docker inspect -f '{{json .Mounts}}' app` | Inspect all bind mounts and volumes to verify host-to-container path mappings. |
| **10** | `docker image inspect myapp:latest` | Inspect the underlying image metadata for its default `ENTRYPOINT`, `CMD`, and environment settings. |

---

## 🛠️ 3. Did My Fix Work?
Once you apply a configuration or code fix, verify that the service starts cleanly, passes health checks, and stays healthy under load.

| # | Command | Description |
| :--- | :--- | :--- |
| **11** | `docker compose up -d app` | Start the `app` service in the background, automatically recreating the container if configuration changed. |
| **12** | `docker compose ps app` | Check whether the `app` service is actively running and view its health check status (`healthy` / `unhealthy`). |
| **13** | `docker compose logs -f app` | Follow live container logs in real time (`Ctrl+C` to stop watching). |
| **14** | `docker compose top app` | View the active OS processes running inside the `app` service's container. |
| **15** | `docker stats --no-stream` | Take a quick, one-time snapshot of CPU, memory, and network I/O usage for running containers. |

---

## 💡 Quick Exit Code Reference
When running command **#05** (`docker inspect -f '{{.State.ExitCode}}' app`), keep these common Linux/Docker exit codes in mind:
* **`0`**: Clean exit (the main process finished its task and exited normally).
* **`1`**: General application error (check `docker logs` for stack traces or missing config files).
* **`126`**: Permission problem or command is not executable (`chmod +x` missing on entrypoint script).
* **`127`**: Command not found (typo in `CMD`/`ENTRYPOINT` or missing binary in `$PATH`).
* **`137`**: Immediate termination (`SIGKILL`) — most commonly caused by **Out-Of-Memory (OOMKilled)** limits.
* **`143`**: Graceful termination (`SIGTERM`) — container was stopped by Docker or an orchestrator.
