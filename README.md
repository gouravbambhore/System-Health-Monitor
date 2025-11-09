🖥️ System Health Monitor

A simple Python automation script that monitors your computer’s CPU, memory, and disk usage in real time.
It logs system performance data into a file and displays alerts when usage crosses safe thresholds — making it a lightweight tool for IT monitoring and automation practice.

🚀 Features

Tracks CPU, memory, and disk utilization using the psutil library

Logs usage data with timestamps into a text or CSV file

Displays console alerts when resource usage is high

Cross-platform (works on Windows, Linux, or macOS)

Beginner-friendly and easy to extend with email or dashboard features

🧰 Tech Stack

Language: Python

Libraries: psutil, time, datetime

Environment: Linux / Windows Terminal

⚙️ Setup Instructions

Clone this repository

git clone https://github.com/<your-username>/system-health-monitor.git
cd system-health-monitor


Install dependencies

pip install psutil


Run the script

python monitor.py

📊 Sample Output
2025-11-09 18:20:02 | CPU: 12% | Memory: 47% | Disk: 62%
2025-11-09 18:20:07 | CPU: 85% | Memory: 81% | Disk: 91%
⚠️ High usage detected!


Export logs to CSV for analysis

Schedule automatic startup using cron or Task Scheduler

🧠 Learning Outcome

This mini-project demonstrates Python scripting, basic automation, and system monitoring — core skills used in IT infrastructure and QA automation roles at companies like Motorola Solutions.
