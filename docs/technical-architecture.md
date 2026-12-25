# EdiSmart – Technical Architecture

## System Overview

EdiSmart integrates computer vision, backend services, real-time communication, and an application interface to support intelligent traffic monitoring.

## Main Components

### 1. AI Vehicle Detection
- YOLO-based vehicle detection.
- Vehicle classification adapted to Bangladeshi road environments.
- Model training and fine-tuning using 16,000+ images across two stages.

### 2. Backend Services
- Python-based core development.
- FastAPI for backend API services.

### 3. Real-Time Communication
- WebSocket for real-time data streaming.
- Redis for real-time data handling.

### 4. Application Interface
- Flutter-based application development.

### 5. Reporting
- Graph-based traffic reports.
- Tabular reports.
- Image-based reports.
- Excel report downloads.

## Conceptual Workflow

Vehicle Input → YOLO Detection → Vehicle Classification → IN/OUT Counting → Real-Time Data Processing → Traffic Reports

*This document describes the system components based on the available project information. Detailed implementation diagrams and module-level specifications can be added after technical verification.*
