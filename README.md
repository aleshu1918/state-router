# state-router

State-router manages the application's complex operational state, including session routing, data models, workflow transitions, and workspace geometry within the entire application environment. It serves as the centralized management layer for complex interactions, ensuring coherent state across various modules and features.

## Table of Contents

*   [Overview](#overview)
*   [Features](#features)
*   [Core System Components](#core-system-components)
*   [Workspace Management](#workspace-management)
*   [Data and API Routing](#data-and-api-routing)
*   [Utilities](#utilities)

## Overview

`state-router` is designed to handle sophisticated state transitions, session management, and geometric control for application workspaces. By integrating state handlers, schema registries, and workspace flow definitions, this module centralizes complexity, allowing for reliable, observable, and coordinated application operation.

## Features

*   **Complex State Management:** Manages intricate state transitions and session routing across the application.
*   **Workspace Geometry:** Controls and manages the geometric properties and layout of workspaces, supporting features like canvas repositioning and tool layout configuration.
*   **Data Modeling:** Implements robust data models and trust boundary definitions for session and project data.
*   **Workflow Operations:** Manages state-dependent flows and project migration services.
*   **API Routing:** Handles core API endpoint routing and client-side data interactions.
*   **Utility Functions:** Provides essential modules for configuration parsing, string manipulation, and data export operations.

## Core System Components

### Session and Data Management

*   **Session Message Handling:** Manages communication and states relevant to active sessions.
*   **Schema Registry:** Central repository for managing data schemas and enforcing data model trust boundaries.
*   **Project Migration Service:** Facilitates reliable transitions and migrations between different states or data structures.
*   **Worktree Manager:** Controls the high-level management and association of application worktrees within the environment.
*   **Queue Controller:** Oversees the processing order and state of tasks within the application environment.

### Core Application Flow

*   **API Client:** Handles external communication necessary for route fetching and request posting.
*   **Client Routing:** Core module for defining and executing route-based navigation within the application.
*   **State Adapters:** Provides interfaces for adapting external state (e.g., network chat SDK) into internal, managed state.
*   **Configuration Management:** Parses and utilizes centralized configuration data (e.g., via `.toml` files).

## Workspace Management

This subsystem provides tools and structures necessary for defining, manipulating, and visualizing application workspaces.

*   **Workspace Editing:** Specific functionalities for modifying workspace content and configurations.
*   **Tool Layer Management:** Tools for configuring and adjusting the workspace layout and associated control elements (e.g., tool layout).
*   **Action Dialogs:** Provides modals for managing workspace actions, such as Deleting flows and setting default regions.
*   **UI Configuration:** Components for interacting with workspace elements, such as code editors (Monaco integration) and canvas manipulation tools (canvas repositioning).
*   **Profile Segmentation:** Tools for managing personalized aspects of the workspace, such as section or profile definitions.

## Utilities

The project includes utilities focused on operational efficiency, data processing, and configuration.

*   **Configuration Parsing:** Utilities for reading and interpreting configuration files.
*   **String Manipulation:** Functions for comprehensive string operation and manipulation (`string_utils`).
*   **Design Token Handling:** Management of application design tokens for theme and appearance management.
*   **Data Export:** Tools for data serialization and output generation (e.g., Excel write operations).
*   **Regenerator Runtime:** Includes runtime support necessary for state and code generation processes.

## Setup

To set up the development environment and run related tests, ensure you have the necessary dependencies and appropriate configuration files (`pyproject.toml`, `config.toml`) in the root directory.

The system relies on tight integration between core state logic (`src/core`), workspace tools (`src/workspace`), and API interaction paths (`src/api`) to deliver seamless, routed, and governed application state.