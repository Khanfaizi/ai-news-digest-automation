# Daily AI News Digest Automation

An automated daily news digest workflow built using n8n, two news APIs, OpenAI, and Gmail.

## Project Overview

This project collects news articles from two different news sources, combines the results, uses AI to generate a summarized news digest, and sends the final summary through Gmail.

## Workflow Architecture

1. **Schedule Trigger** – Starts the workflow automatically on a schedule.
2. **HTTP Request 1** – Fetches news from GNews API.
3. **HTTP Request 2** – Fetches news from NewsAPI.
4. **Article 1 & Article 2** – Prepare the article data from both sources.
5. **Merge** – Combines the two data sources.
6. **AI News Summary** – Uses OpenAI to summarize the collected news.
7. **Gmail** – Sends the final AI-generated news digest by email.

## Technologies Used

- n8n
- GNews API
- NewsAPI
- OpenAI API
- Gmail Integration
- HTTP Requests
- AI Agent
- Schedule Trigger
- Data Merge

## Key Features

- Scheduled news collection
- Integration with two news APIs
- Combining news from multiple sources
- AI-powered news summarization
- Automated email delivery through Gmail

## Workflow Screenshot

![Daily AI News Workflow](news-workflow.png)

## Workflow Export

_A sanitized n8n workflow JSON export can be added here._

## Project Status

Built and tested as a practical n8n AI automation project.

## Security

API keys, credentials, tokens, and private account information are not included in this repository.
