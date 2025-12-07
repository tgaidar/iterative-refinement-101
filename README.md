# LLM As Judge Tutorial

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/tamaragaidar_microsoft/iterative-refinement-101)

This project demonstrates how to use LLMs for iterative refinement of data extraction tasks. It extracts CVE (Common Vulnerabilities and Exposures) information from Adobe security bulletins and uses an LLM as a judge to evaluate and improve the extraction quality through multiple iterations.

## Overview

The notebook implements a three-stage process:
1. **Extraction**: Extract CVE information from security bulletins using an LLM
2. **Judgment**: Evaluate the quality of extraction using an LLM judge
3. **Refinement**: Iteratively improve extraction based on feedback until quality threshold is met

## Getting Started

### Running in GitHub Codespaces

1. **Open in Codespaces**
   - Click the green "Code" button on GitHub
   - Select "Codespaces" tab
   - Click "Create codespace on main"

2. **Authentication Setup**
   After the Codespace starts, authenticate with Azure CLI:
   ```bash
   az login --use-device-code
   ```
   Follow the prompts to complete authentication.

3. **Configure Azure OpenAI Endpoint**
   - Open `cve_extractor_iterative_tutorial_.ipynb`
   - Update the endpoint in cell 6 with your Azure OpenAI instance:
     ```python
     endpoint="https://your-instance.openai.azure.com/"
     ```

4. **Run the Notebook**
   - Open `cve_extractor_iterative_tutorial_.ipynb`
   - Run cells sequentially (Shift+Enter)
   - The first cell will install required packages automatically

### Running Locally

1. **Prerequisites**
   - Python 3.11 or higher
   - Azure CLI installed
   - Access to Azure OpenAI Service

2. **Installation**
   ```bash
   # Clone the repository
   git clone https://github.com/tamaragaidar_microsoft/iterative-refinement-101.git
   cd iterative-refinement-101

   # Create virtual environment
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate

   # Install dependencies
   pip install -r requirements.txt

   # Login to Azure
   az login
   ```

3. **Configuration**
   - Update the Azure OpenAI endpoint in the notebook (cell 6)
   - Ensure your Azure account has access to the OpenAI resource

## Project Structure

- `cve_extractor_iterative_tutorial_.ipynb` - Main tutorial notebook
- `requirements.txt` - Python dependencies
- `.devcontainer/` - Codespaces configuration
- `.env.example` - Example environment variables
- `adobe-security.txt` - Scraped security bulletin (generated)
- `cves_output.json` - Extracted CVEs (generated)
- `cves_quality_report.json` - Quality evaluation report (generated)
- `cves_final_extraction.json` - Final refined extraction (generated)

## Key Features

- **Web Scraping**: Extracts security bulletin content from Adobe's website
- **LLM-based Extraction**: Uses Azure OpenAI to extract structured CVE data
- **Quality Assessment**: LLM judge evaluates extraction with star ratings
- **Iterative Refinement**: Automatically improves extraction based on feedback
- **Visual Feedback**: Star-based rating system (⭐⭐⭐⭐⭐)

## Models Used

The notebook supports multiple Azure OpenAI models:
- `o3-mini` (default for reasoning tasks)
- `gpt-4o` (alternative option)

## Troubleshooting

- **Authentication Issues**: Run `az login --use-device-code` again
- **Module Not Found**: Ensure all dependencies are installed: `pip install -r requirements.txt`
- **API Errors**: Verify your Azure OpenAI endpoint and model deployment names
- **Permission Errors**: Ensure your Azure account has proper role assignments for the OpenAI resource

## License

This project is for educational purposes.