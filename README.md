# 📦 Marvellous Automated Data Shield

A Python-based periodic backup system that intelligently performs incremental backups by copying only new or modified files. It uses MD5 checksum-based change detection and creates timestamped compressed archives for efficient, reliable data protection.

---

## 🚀 Features

- 🔄 Incremental Backup (copies only new/updated files)
- 🔐 MD5 Checksum-based Change Detection
- 🗂️ Timestamped ZIP Archive Creation
- ⏱️ Automated Scheduling for periodic execution
- 💻 Command-Line Interface (CLI) support
- 📁 Preserves file structure and metadata

---

## 🛠️ Tech Stack

- Python  
- OS Module  
- Hashlib  
- Shutil  
- Schedule  
- Zipfile  

---

## Project Structure
├── Demo.py
├── Backup/
├── Logs/
└── README.md


## ⚙️ Installation

1. Clone the repository:
```bash
git clone https://github.com/your-username/marvellous-data-shield.git
cd marvellous-data-shield
```
2.Install required dependencies:
```bash
pip install schedule
```

3.Run the script using:
```bash
python Demo.py <interval_in_minutes> <source_folder>
```
