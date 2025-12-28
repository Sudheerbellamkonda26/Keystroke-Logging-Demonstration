# Keylogger – Capturing and Analyzing Keystrokes for Cyber Security Awareness

## 📌 Project Overview
This project is developed as part of a **Cyber Security Internship**.  
It demonstrates how a basic keylogger works by capturing keyboard events such as key press, hold, and release using Python.  
The project is intended strictly for **educational and ethical cyber security learning purposes**.

---

## Problem Statement
Users and organizations are often unaware of keystroke-based attacks that can capture sensitive information such as passwords.  
This project aims to understand how keyloggers function in order to analyze such threats and improve cyber security awareness.

---

## Project Description
The project implements a Python-based keylogger using the `pynput` library to monitor keyboard activity.  
Captured keystrokes are stored in both **text** and **JSON** formats for analysis.  
A simple **Tkinter GUI** is provided to start the keylogger easily.  
This helps interns understand keylogging behavior and potential cyber threats in a controlled environment.

---

##  End Users
- Cyber Security students and interns  
- Ethical hackers and security analysts  
- Educational institutions and training centers  
- Cyber security researchers (for learning purposes)

---

## Technologies Used
- Python  
- Tkinter (GUI)  
- pynput (Keyboard Listener)  
- JSON  
- Text File Handling  

---

## Output
- Keystrokes are logged in `logs.txt` for readable output  
- Structured key event data is stored in `logs.json`  
- Special keys such as space and backspace are captured accurately  

---

## How to Run the Project
1. Install Python on your system  
2. Install required library:
   ```bash
   pip install pynput
