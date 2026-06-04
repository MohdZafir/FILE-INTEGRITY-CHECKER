# FILE-INTEGRITY-CHECKER

*COMPANY*: CODTECHIT SOLUTIONS

*NAME*: MOHD ZAFIR

*INTERN ID*:CTI619

*DOMAIN*: CYBER SECURITY & ETHICAL HACKING

*DURATION*: 4 WEEKS

*MENTOR*: NEELA SANTOSH

*OUTPUT*:

<img width="1365" height="726" alt="Image" src="https://github.com/user-attachments/assets/205c3184-f119-4dac-880c-b51c6525082b" />

This project is a **File Integrity Checker** developed using Python. The main objective of the project is to detect whether files have been modified, deleted, or newly added within a selected directory. It helps maintain the security and integrity of important files by comparing their current state with previously recorded information. The project is beginner-friendly and introduces essential concepts such as file handling, hashing, data storage, and basic cybersecurity practices.

Python is the primary programming language used because of its simplicity, readability, and extensive library support. It is widely used in automation, security, and system administration tasks, making it an ideal choice for this project. The implementation relies on several built-in Python modules that simplify development and improve efficiency.

One of the most important modules used is **hashlib**, which generates hash values for files using the **SHA-256 hashing algorithm**. A hash value acts like a digital fingerprint for a file. Each file produces a unique hash, and even a small modification to its contents results in a completely different hash value. By comparing hash values over time, the program can accurately determine whether a file has been altered.

The project also uses the **os** module to interact with the operating system. This module enables the program to access directories, scan files, and retrieve file information. Another module, **json**, is used to store generated hash values in a JSON file. JSON is lightweight, human-readable, and convenient for saving and retrieving structured data, making it suitable for maintaining baseline file records.

The development environment used for this project is **Visual Studio Code (VS Code)**. VS Code is a widely used code editor that offers features such as syntax highlighting, debugging tools, integrated terminal support, and extensions for various programming languages. In this project, it is used to write, organize, and execute Python code efficiently. The Python extension further enhances productivity by providing code suggestions, error detection, and improved readability.

The working process of the File Integrity Checker is straightforward. Initially, the program scans all files within a selected folder and generates SHA-256 hash values for each file. These hashes are then saved in a JSON file known as the baseline. During subsequent executions, the program recalculates the current hashes and compares them with the stored baseline values. If a hash value differs, the file is reported as modified. If a previously recorded file is missing, it is identified as deleted. Likewise, any new file that was not part of the baseline is reported as newly added.

This project has several practical applications. In cybersecurity, it helps detect unauthorized changes caused by malware or intruders. System administrators can use it to monitor configuration files and server data. It is also useful for ensuring data integrity during storage and transfer. Overall, this project provides hands-on experience with Python programming while teaching important concepts related to file management, hashing, and cybersecurity.
