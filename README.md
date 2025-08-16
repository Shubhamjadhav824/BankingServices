# BankingServices

This repository demonstrates banking services using different RPC frameworks: GRPC, Pyro, and XMLRPC. Each service has its own backend and frontend.

---

## Screenshot

![Banking System Screenshot](assets/bankingsystempic.png)

---

## Prerequisites

- Python 3.8+
- Node.js (for frontend)
- pip (Python package manager)
- npm (Node.js package manager)

---

## 1. GRPC Service

**Backend:**

```sh
cd GRPC/backend
# Install dependencies
pip install -r requirements.txt
# Compile protobuf files
python -m grpc_tools.protoc --proto_path=. --python_out=. --grpc_python_out=. banking.proto
# Start the GRPC server
python server.py
# In a new terminal, start the REST API (FastAPI)
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

**Frontend:**

```sh
cd GRPC/frontend
npm install
npm run dev
# Visit http://localhost:3000
```

---

## 2. Pyro Service

**Backend:**

```sh
cd Pyro/backend
# Install dependencies
pip install -r requirements.txt
# Start the Pyro server
python pyro_server.py
# In a new terminal, start the FastAPI app
python app.py
```

**Frontend:**

```sh
cd Pyro/frontend
npm install
npm run dev
# Visit http://localhost:3000
```

---

## 3. XMLRPC Service

**Backend:**

```sh
cd XMLRPC/backend
# Install dependencies
pip install -r requirements.txt
# Start the XMLRPC server
python app.py
```

**Frontend:**

```sh
cd XMLRPC/frontend
npm install
npm run dev
# Visit http://localhost:3000
```

---

## 4. Main Frontend (Optional)

If you want to run the main frontend in the root `frontend/` directory:

```sh
cd frontend
npm install
npm run dev
# Visit http://localhost:3000
```

---

## Notes

- Each service (GRPC, Pyro, XMLRPC) is independent. You can run any or all of them as needed.
- Make sure to install dependencies for each backend and frontend before running.
- For more details, see the individual `README.md` files in each service directory:
  - [GRPC/README.md](GRPC/README.md)
  - [Pyro/README.md](Pyro/README.md)
  - [XMLRPC/README.md](XMLRPC/README.md)