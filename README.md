# Local AI-Powered CRUD API

**Name:** Ananya Agrawal 

A FastAPI backend that stores notes in SQLite and answers questions with a Llama model running locally through Ollama. It runs as a systemd service on Linux and needs no paid API key.

## Install and run

Requires Linux (or WSL with systemd enabled).

```bash
sudo apt update
sudo apt install -y python3-venv python3-pip git curl zstd
curl -fsSL https://ollama.com/install.sh | sh
ollama pull llama3.2:1b

git clone https://github.com/Agranaya/local-ai-api.git
cd local-ai-api
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --port 8000
```

Open http://localhost:8000/docs.

## Run as a service

Stop the app first. In `local-ai-api.service`, change the username and paths to match your system.

```bash
sudo cp local-ai-api.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now local-ai-api
journalctl -u local-ai-api -n 30 --no-pager
```

## Endpoints

| Method | Address | What it does |
|---|---|---|
| GET | `/health` | Check that the app is running |
| POST | `/notes` | Create a note |
| GET | `/notes` | List all notes |
| GET | `/notes/{note_id}` | Get one note |
| PUT | `/notes/{note_id}` | Update a note |
| DELETE | `/notes/{note_id}` | Delete a note |
| POST | `/ai/ask` | Ask the model and save the answer |
| GET | `/ai/history` | List saved questions and answers |

## Model used

`llama3.2:1b`. It is a small download (about 1.3 GB) that runs on an ordinary laptop.

## A problem I faced

Right after installing Ollama, `ollama run` failed with "could not connect to ollama server". The installation had succeeded, so I ran the command again on its own, after the server had started.

## Screenshots

### 1. Model list and reply
![Model list and reply](screenshots/1.png)

### 2. API docs and a successful request
![API docs](screenshots/2.png)
![Successful request](screenshots/2b.png)

### 3. AI answer and history
![AI answer and history](screenshots/3.png)
![History](screenshots/3b.png)

### 4. Service status after restart
![Service status](screenshots/4.png)

### 5. Logs
![Logs](screenshots/5.png)
