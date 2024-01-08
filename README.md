# stream-thought

A pipeline designed for processing real-time data streams, managing input capture, semantic modeling, and statistical result scoring.

stream-thought is a high-performance application built to ingest, analyze, and score continuously flowing data streams. It encompasses components for real-time input handling, advanced semantic processing, data persistence, and statistical output generation, effectively creating an end-to-end processing pipeline for complex stream analytics.

## Features

*   **Real-Time Input Capture:** Manages the ingestion and capture of continuous data streams.
*   **Semantic Modeling:** Implements tools to build semantic models over streamed data, enabling richer understanding of the information.
*   **Statistical Scoring:** Processes analyzed data to apply statistical scoring and generate relevant metrics for outcomes.
*   **Data Persistence:** Provides a structure for managing and storing state information (e.g., chat history/repository data).
*   **API Handling:** Offers functionality for handling external queries and managing interactions via an HTTP handler.
*   **Modular Design:** Implements distinct, separated modules for networking, core processing, database interaction, and configuration management.

## Setup

This repository utilizes a Docker setup for consistent deployment and execution.

### Prerequisites

*   Docker

### Installation

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/sharmapatel121/stream-thought.git
    cd stream-thought
    ```

2.  **Build and Run Docker Container:**
    (Based on the provided `Dockerfile`)
    ```bash
    docker build .
    docker run [image_name]
    ```

## Architecture Overview

The system is structured around several core processing stages:

1.  **Input Layer (`network/input_capture`):** Responsible for real-time stream capture and delivery.
2.  **Core Processing Layer:**
    *   **Stream Parsing (`streaming_mv_parser`):** Ingests raw streams and prepares data structures.
    *   **Semantic Layer (`semantic_model_builder`, `tool_registry`):** Constructs the understanding layer by applying semantic models to the input.
3.  **Data & Metrics Layer:**
    *   **Persistence (`chat_repository`):** Handles the storage management of state and historical data.
    *   **Metrics (`metrics_module`):** Calculates statistical results from processed streams.
    *   **Scoring (`result_scorer`):** Determines the final statistical scores.
4.  **API & Utility Layer:** Manages external interactions (API handling) and utility functions (text chunking, error handling, signal control).