# MCP Demo Project

## Overview
This project demonstrates the implementation of the Model Context Protocol (MCP) pattern to build a weather information retrieval tool.

## Features
- Weather data fetching from external API
- Project management using UV (Python packaging tool)
- Clean architecture following MCP principles

## Setup
```bash
# Install dependencies using UV
uv add mcp[cli] httpx
```

## Usage
Run the mcp development server:
```bash
uv run mcp dev main.py
```


## Dependencies
- UV (Python package manager)
- HTTPX (for making HTTP requests)
- mcp[cli]


## License
MIT License