# Multi-Core Load Balancing Scheduler

## 📌 Overview
This project implements a scheduler that dynamically distributes processes across multiple CPU cores to ensure efficient workload management.

## 🎯 Objectives
- Monitor CPU core utilization
- Distribute processes evenly
- Prevent processor starvation
- Reduce load imbalance
- Improve system throughput and responsiveness

## ⚙️ How It Works
1. Multiple CPU cores are initialized
2. Each core maintains its current load
3. Incoming processes are assigned to the least loaded core
4. Core load is updated dynamically
5. The process repeats for efficient scheduling

## 🧠 Key Concepts
- Load Balancing
- CPU Scheduling
- Multi-Core Processing
- Resource Optimization

## 💻 Technologies Used
- Java (or Python — update if needed)
- Basic Data Structures (Arrays / Lists)

## 🚀 Future Improvements
- Priority-based scheduling
- Real-time load monitoring visualization
- Integration with OS-level scheduling
