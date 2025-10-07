# LLM Trials

A collection of experiments exploring large language models (LLMs), APIs, chatbots, and multimodal generation techniques.

## Overview

This repository contains a suite of notebooks experimenting with LLM applications and integrations, including local model inference, API wrapping, chatbot interfaces, and text-to-image generation. The goal is to explore capabilities, evaluate performance, and prototype deployment-ready systems.

## Notebooks & Experiments

| Notebook | Description |
|---|---|
| `LLM_server_ngrok.ipynb` | Runs a local LLM server accessible via `ngrok`, enabling remote API access |
| `Llama_cpp_trials.ipynb` | Experiments with LLaMA models using the `llama.cpp` implementation for local inference |
| `api_trials.ipynb` | Tests wrapping language models behind API endpoints, handling requests and responses |
| `chatbot_trials.ipynb` | Builds a chatbot interface over LLMs to support dialogue and context handling |
| `text_to_image_.ipynb` | Exploration of text-to-image generative models and prompt engineering |

## Requirements & Setup

Install the required packages:

```bash
pip install -r requirements.txt
