# Online Judge

A small online judge: users sign up, open a problem, write C or C++ in the browser, and the server compiles and runs it on their input.

## How it works
| Part | Stack | What it does |
|---|---|---|
| `Auth/client` | React + Vite | sign-up / login pages, problem page with an editor and an output box |
| `Auth/server` | Express + MongoDB | `/register` and `/login` (passwords hashed with bcrypt); `POST /api/judge/run` writes the code to `temp/`, compiles it with `g++`/`gcc` and runs it on the given input (5 s timeout) |
| `docker-compose.yml` | Docker | one container each for the client and the server |

## Run it
```bash
cd Auth/server && npm install && MONGODB_URL="<your MongoDB URL>" node index.js   # API on :3001
cd Auth/client && npm install && npm run dev                                        # UI
```

## What I'd do differently
- **Sandbox the code.** Right now submitted code runs directly on the server, with the server's permissions. A real judge runs each submission in an isolated container with CPU, memory and network limits.
- **Give each request its own folder.** Every request writes to the same `temp/main.cpp`, so two people running code at once overwrite each other's files.
- **Fix the paths in `docker-compose.yml`.** It points to `./client` and `./server`, but the code lives in `Auth/`.
