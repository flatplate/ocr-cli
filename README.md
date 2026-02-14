# Mistral OCR CLI

A simple CLI tool to convert PDFs to Markdown using Mistral AI's OCR API.

## Why

I like mistral's OCR API, but I don't want to write a script every time I want to use it. And they don't have a nice UI for it.

## How

I just used gemini with opencode. I didn't write any of the code myself. Use with caution.

## Features

- Converts PDFs (local or URL) to Markdown.
- Handles file upload and processing automatically.
- Supports API key via flag or environment variable.

## Installation

```bash
go install github.com/flatplate/ocr-cli/cmd/ocr-cli@latest
```

Or build from source:

```bash
go build -o ocr-cli cmd/ocr-cli/main.go
```

## Usage

Set your Mistral API Key:

```bash
export MISTRAL_API_KEY=your_api_key
```

Run the tool:

```bash
# Process a local file
./ocr-cli document.pdf

# Process a remote URL
./ocr-cli https://example.com/document.pdf

# Output to a file
./ocr-cli document.pdf -o output.md
```

## Flags

- `-k, --api-key`: Mistral API Key (optional if `MISTRAL_API_KEY` is set).
- `-o, --output`: Output markdown file path (defaults to stdout).
