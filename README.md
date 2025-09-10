# SafeLockSim 🔒

**SafeLockSim** is a **minimal cross-platform ransomware simulation tool** built purely with Python’s standard library.  
It is **100% safe**, educational, and designed only for **training, awareness, and demonstrations**.  

⚠️ **Warning:**  
This project is for **educational and security awareness purposes only**.  
Do **NOT** use it on real or personal data. Run only in disposable test folders.

---

## ✨ Features
- 🔑 **Encrypt/Decrypt Simulation** (using a reversible XOR keystream – not real encryption).
- 📄 **Ransom Note Simulation** – `README_DECRYPT.txt` is dropped in the target folder.
- 🔐 **File Locking** – appends `.locked` to file extensions.
- 🖥️ **Full-screen Ransom Popup** with:
  - Flashing warning banner
  - Countdown timer
  - Unlock code entry
- 🌐 **Optional Network Activity Simulation** (benign requests to `example.com`).
- 🪟 **Cross-platform UI** (built with `tkinter`).
- 📦 **Zero external dependencies** (uses only Python standard library).

---

## 🚀 Getting Started

### Prerequisites
- Python **3.7+**
- Works on **Windows**, **Linux**, and **macOS**

### Installation
Clone the repository:
```bash
git clone https://github.com/devkumar-swipe/Ransomware-Simulation.git
cd Ransomware-Simulation
```

### Run the script:
```bash
python3 safelocksim.py
```

## 🖥️ Usage

- Launch the app.

- Select a test folder (never use real files).

- Click Encrypt (SIM) to simulate ransomware encryption.

- A ransom note will be generated and files renamed with .locked.

### To unlock:

- Enter the provided unlock code in the ransom popup, or

- Click Decrypt (SIM) in the main app window.

## 🛑 Disclaimer

**This project is a safe simulation.It does not contain any malicious code, and encryption is reversible.Use only for**
- **Cybersecurity awareness**
- **Demonstrations**
- **Training environments**

## I am not responsible for misuse of this code.

## 📸 Screenshots
### Main App
<img width="825" height="551" alt="image" src="https://github.com/user-attachments/assets/71c8edd3-bc42-4b45-ae21-62fae7f23128" />




### Ransom Popup
<img width="1439" height="738" alt="image" src="https://github.com/user-attachments/assets/32311579-7f1c-43f6-abac-019d07a4b8c0" />




### Locked Files
<img width="1440" height="741" alt="image" src="https://github.com/user-attachments/assets/6d129d9c-135a-4c38-8b4c-06a3b262e9ed" />




### Logs
<img width="821" height="547" alt="image" src="https://github.com/user-attachments/assets/662566dc-0931-46c6-b588-e354170dca86" />




