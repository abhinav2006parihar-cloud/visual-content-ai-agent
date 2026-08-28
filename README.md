# Visual Content AI Agent

An intelligent Visual Content Agent built using n8n and Google Gemini. The workflow understands visual requests, selects the appropriate visual capability, generates images, analyzes visual content, and prepares creative outputs.

## Project Objective

The objective of this project is to build an AI-powered visual workflow that can work with visual content from beginning to end.

The agent demonstrates:

- Visual intent detection
- Image generation
- Image analysis
- Multimodal AI interaction
- Visual automation
- Caption and description generation
- Creative content workflows
- Workflow-based AI agent development

## Workflow Architecture

User Request
↓
AI Agent – Visual Intent Detection
↓
Switch – Select Visual Skill
↙                         ↘
Generate                  Analyze
↓                         ↓
HTTP Request              HTTP Request
↓                         ↓
AI Agent 1                AI Agent 2
↓                         ↓
Edit Fields               Edit Fields
↘                         ↙
Merge
↓
Chat Output

## Main Components

### 1. Visual Input Layer
Receives the user's visual request through the n8n chat interface.

### 2. Visual Intent Detection
The first AI Agent determines whether the request requires image generation or image analysis.

### 3. Image Generation Workflow
The generation branch converts the user's description into an image-generation request and returns the generated visual.

### 4. Image Analysis Workflow
The analysis branch is designed to process visual content and generate useful information such as descriptions, visual characteristics, and improvement suggestions.

### 5. Visual Automation
The workflow automatically routes requests, processes outputs, formats results, and combines the final response.

### 6. Creative Workflow
The generated or analyzed visual content can be used for captions, descriptions, promotional concepts, and other creative tasks.

## Technologies Used

- n8n
- Google Gemini
- Google AI Studio
- HTTP APIs
- AI Agents
- Multimodal AI
- No-Code Workflow Automation

## Example Use Case

### Image Generation

User request:

> Create a modern promotional poster for a college AI workshop with a futuristic technology theme.

The agent identifies the request as a `GENERATE` task and routes it to the image-generation workflow.

### Image Analysis

A visual input can be processed by the analysis branch to identify visual information and provide descriptions or improvement suggestions.

## AI Agent Prompts

The workflow uses specialized prompts for:

- Visual intent detection
- Creative image generation assistance
- Image analysis
- Caption/description generation

## Sample Output

The project includes sample generated visual content and workflow execution screenshots demonstrating the working agent.

## Project Structure

```text
Visual-Content-AI-Agent/
│
├── Visual_Content_AI_Agent.json
├── README.md
├── screenshots/
│   ├── workflow.png
│   ├── image-generation.png
│   └── analysis.png
│
├── sample-images/
│   └── generated-poster.png
│
├── Project_Report.pdf
└── Presentation.pptx
