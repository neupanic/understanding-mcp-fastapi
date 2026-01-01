# MCP Math & Text Server

A FastAPI server that provides math and text manipulation tools.

## About This Project

This project demonstrates how MCP (Model Context Protocol) works by implementing MCP concepts using FastAPI instead of the original MCP SDK. The implementation follows general MCP principles to show how tools can be exposed and called through a standardized interface. This approach was chosen to make the concepts more accessible for beginners, as FastAPI provides a straightforward way to understand the underlying HTTP-based communication patterns that MCP uses.

## Prerequisites

- Python 3.12 or higher
- pip

## Setup

1. Create a virtual environment:
```bash
python3 -m venv mcp_env
```

2. Activate the virtual environment:
```bash
source mcp_env/bin/activate
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

## Running the Application

Run the application using Python:

```bash
python main.py
```

The server will start on `http://0.0.0.0:8080`

## API Endpoints

- `GET /tools` - List all available tools
- `POST /tools/add` - Add two numbers
- `POST /tools/subtract` - Subtract two numbers
- `POST /tools/reverse_text` - Reverse a text string

## Example Usage

You can test the API using curl:

```bash
# List tools
curl http://localhost:8080/tools

# Add numbers
curl -X POST http://localhost:8080/tools/add \
  -H "Content-Type: application/json" \
  -d '{"a": 5, "b": 3}'

# Subtract numbers
curl -X POST http://localhost:8080/tools/subtract \
  -H "Content-Type: application/json" \
  -d '{"a": 10, "b": 4}'

# Reverse text
curl -X POST http://localhost:8080/tools/reverse_text \
  -H "Content-Type: application/json" \
  -d '{"text": "Hello World"}'
```

