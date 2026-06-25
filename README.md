# Lead Research Pipeline

## What This Does
Automates company research for enterprise sales teams. 
Input a list of companies. The workflow scrapes each website, 
analyzes the content with AI, and delivers a structured 
intelligence report to your inbox — automatically.

## The Problem It Solves
Enterprise sales reps spend 2-3 hours manually researching 
each prospect before outreach. This workflow does it in minutes.

## Pipeline
Manual Trigger → Company List (Code) → Firecrawl (scrape) → Trim Content → OpenAI (analyze) → Gmail (deliver)

## Setup Requirements
- n8n (self-hosted or cloud)
- Firecrawl API key
- OpenAI API key
- Gmail OAuth credential

## How To Use
1. Import the workflow JSON into n8n
2. Add your credentials for Firecrawl, OpenAI, and Gmail
3. Edit the company list in the Code node
4. Click Execute Workflow

## Built By
Ahmed — AI Systems Engineer
