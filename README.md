# RealTime Monitoring System

#Live Deom
https://realtime-monitoring12.lovable.app

# Real-Time System Monitoring Dashboard

A real-time monitoring dashboard that tracks system resources and provides alerts when resource usage exceeds predefined thresholds.

## Features

- CPU usage monitoring
- CPU temperature monitoring
- RAM usage monitoring
- GPU utilization and temperature monitoring
- VRAM usage tracking
- Disk usage monitoring
- Real-time system health visualization
- Alert system based on configurable thresholds
- JSON-based metrics collection

## Technologies Used

### Backend Agent
- Python
- psutil
- subprocess
- JSON

### Frontend
- Lovable

## How It Works

The monitoring agent collects system metrics from the host machine and converts them into structured JSON data.

Collected metrics include:

- CPU utilization
- CPU temperature
- RAM usage
- GPU utilization
- GPU temperature
- VRAM usage
- Disk usage

The dashboard consumes these metrics and displays the current health status of the system.

## Alert Levels

The system classifies resource usage into three levels:

| Level | Description |
|---------|------------|
| Light | Normal operation |
| Medium | Warning threshold reached |
| Heavy | Critical threshold reached |

Default thresholds:

### CPU
- Warning: 60%
- Critical: 85%

### RAM
- Warning: 70%
- Critical: 85%

### GPU
- Warning: 70%
- Critical: 90%

## Project Structure

```text
.
├── agent.py
├── dashboard (Lovable Frontend)
└── README.md
```

## Use Cases

- Personal workstation monitoring
- Gaming PC monitoring
- Lab environments
- Server health monitoring
- Learning system administration concepts

## Future Improvements

- Historical data storage
- Email notifications
- Telegram alerts
- Multi-device monitoring
- Database integration
- Authentication and user management

## Author
Mahdi Abulkhair
