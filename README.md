# OSS-audit--24BCY10063-
🛠️ Linux System Utility Scripts Collection

A collection of useful Bash scripts for system auditing, log analysis, package inspection, and generating open-source reflections. These scripts are designed for beginners and intermediate users learning Linux and open-source tools.

📂 Project Structure
.
├── Foss-Package-Inspector.sh
├── Disk-and-permission-auditor.sh
├── Log-file-analyzer.sh
├── open-source-manifesto-generator.sh
🚀 Features
1. 📦 FOSS Package Inspector
Checks if a package (default: python3) is installed
Displays version details
Provides a brief description
2. 💽 Disk and Permission Auditor
Audits important system directories:
/etc
/var/log
/home
/usr/bin
/tmp
Displays:
Permissions
Owner & group
Directory size
3. 📊 Log File Analyzer
Counts occurrences of a keyword in a log file
Default keyword: error
Displays:
Total matches
Last 5 matching lines
4. ✍️ Open Source Manifesto Generator
Interactive script
Generates a personal open-source manifesto
Saves output to a .txt file
🧑‍💻 How to Use
1. Clone the Repository
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
2. Make Scripts Executable
chmod +x *.sh
3. Run Scripts
▶️ Package Inspector
./Foss-Package-Inspector.sh
▶️ Disk Auditor
./Disk-and-permission-auditor.sh
▶️ Log Analyzer
./Log-file-analyzer.sh logfile.txt error
▶️ Manifesto Generator
./open-source-manifesto-generator.sh
📌 Requirements
Linux-based system (Kali, Ubuntu, etc.)
Bash shell
Basic command-line knowledge
🎯 Learning Objectives
Understand shell scripting basics
Work with file systems and permissions
Process log files
Build interactive CLI tools
🤝 Contributing

Feel free to fork this repo and improve the scripts. Suggestions and pull requests are welcome!

📜 License

This project is open-source and free to use for educational purposes.
