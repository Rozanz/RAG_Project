# Mini Project 5 — Build and Audit an MCP Server

## Project Overview

This project implements and evaluates a simulated cybersecurity server using the Model Context Protocol (MCP). It compares an original keyword-based vulnerability lookup tool with an improved product and version-aware lookup tool. The project extends the server with a custom simulated host, additional vulnerability knowledge, and a service risk assessment tool. Experiments measure grounded responses, blind spots, wrong-version responses, and true knowledge gaps.

## Environment

- Python 3.15.0
- MCP Python SDK 1.30.0
- Jupyter Notebook
- FastMCP
- stdio transport

## Custom Tool

The `assess_service_risk` tool retrieves matching vulnerability advisories, identifies the highest recorded severity, and provides recommendations for manual analyst review. A missing advisory is reported as unknown risk rather than proof that a service is safe.

## Custom Simulated Host

Host: `10.0.0.30`

| Port | Service |
|---|---|
| 23 | Linux telnetd |
| 443 | Apache httpd 2.2.8 with OpenSSL 1.0.1 |
| 8009 | Apache Tomcat 9.0.30 |

## Running the Project

Install the dependencies:

```bash
python -m pip install "mcp==1.30.0" jupyter ipykernel
```

Open the project notebook, select the appropriate Python environment, and execute the cells from top to bottom.

The notebook automatically launches the MCP server as a subprocess using stdio.

## Experimental Results

The project compares the original and improved lookup tools and evaluates the custom tool under missing, complete, and deliberately vague knowledge base conditions.

Detailed custom experiment results are available in `results_mine.csv`.

## Safety and Limitations

All hosts and port scans are simulated. The server does not perform real network scanning, exploit vulnerabilities, or modify external systems. The matching logic uses simplified substring comparisons and a limited local knowledge base. Results should not be interpreted as verified real-world vulnerability assessments.

## References

See `SOURCES.md` for security advisories and references.