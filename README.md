# File Integrity Checker

## 📌 About
A beginner-friendly cybersecurity project built using Python.
It uses SHA-256 hashing to check whether a file has been modified.

## 🎯 Features
- Calculate SHA-256 file hashes
- Create an original hash baseline
- Compare current and original hashes
- Detect file modifications
- Read files in binary mode

## 🛠️ Technologies Used
- Python
- hashlib
- pathlib
- SHA-256

##  How to Run

1. Install Python.
2. Download or clone this repository.
3. Open the project folder in the terminal.
4. Run:

```
python file_integrity.py
```

6. Enter the file name.
7. Choose an option:
   - 1: Create baseline
   - 2: Check integrity

8. First create baseline then Check integrity.
9. after that modified the sample.txt then again check intergrity.

## 🧪 Testing
- Test 1: Unchanged file - PASS
- Test 2: Modified file - PASS

## 📚 Learning Outcomes
Understand the important code
| Code | Meaning |
|---|---|
| import hashlib | Imports hashing library |
| hashlib.sha256() | Creates SHA-256 hash object |
| open(file_path, "rb") | Opens file in binary read mode |
| sha256.update(data) | Processes file data |
| hexdigest() | Returns hash as hexadecimal text |
| baseline.sha256 | Stores original hash |
| original_hash == current_hash | Compares both hash |

- Understanding cryptographic hashing 
- Understanding SHA-256
- Python file handling
- Basic file integrity monitoring

## ! Limitations
This is a beginner version, so there are some limitations:
- It monitors one file at a time.
- It does not automatically monitor files in the background.
- The baseline is stored locally and can itself be changed.
- A hash comparison does not identify who modified a file.
The baseline is stored locally and is not protected
against unauthorised modification.

## 🚀 Future Improvements
- Multiple file monitoring
- Automatic monitoring
- Timestamp logging
- CSV security reports

