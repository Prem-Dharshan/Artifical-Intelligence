### Artificial Intelligence

---

## **Project Setup**

### **1. Clone the Repository**
Clone the repository to your local machine using the following command:
```bash
git clone <repository-url>
cd <repository-name>
```

---

### **2. Set Up a Virtual Environment**

A virtual environment isolates the project dependencies from the global Python installation.

#### **For Linux/MacOS**
```bash
python3 -m venv venv
source venv/bin/activate
```

#### **For Windows**
```bash
python -m venv venv
venv\Scripts\activate
```

You should see the virtual environment activated (e.g., `(venv)` prefix in your terminal).

---

### **3. Install Project Dependencies**

Install the required Python packages using `pip`:
```bash
pip install -r requirements.txt
```

---

### **4. Verify Installation**

Ensure all dependencies are installed and the environment is set up correctly:
```bash
python -m pip list
```

You should see a list of installed packages matching those in `requirements.txt`.

---

## **Common Commands**

- **Deactivate the Virtual Environment**
  ```bash
  deactivate
  ```

- **Update Dependencies**
  After adding new dependencies, update the `requirements.txt` file:
  ```bash
  pip freeze > requirements.txt
  ```

- **Remove the Virtual Environment**
  If you need to start fresh, delete the `venv` directory:
  ```bash
  rm -rf venv  # Linux/MacOS
  rmdir /s /q venv  # Windows
  ```

---

<!-- academic-info:start -->
## About this repository

Coursework from the M.Sc. Software Systems programme (2020 regulations), by Prem Dharshan D.

| Code | Course | Semester | Credits |
|---|---|---|---|
| [20XW67](https://github.com/Prem-Dharshan/academics-index/blob/main/courses/20XW67.md) | Artificial Intelligence Lab | Semester VI | 1 |
| [20XW62](https://github.com/Prem-Dharshan/academics-index/blob/main/courses/20XW62.md) | Artificial Intelligence | Semester VI | 3 |

- **Authorship:** Written and developed by the author for coursework.
- **Licence:** [GPL-3.0-only](LICENSE). Copyright © 2024-2025 Prem Dharshan D. “Prem Dharshan D™”, “DPD™” and “EWhizard™” are unregistered trademarks of Prem Dharshan D.
- **Independent work:** not affiliated with, endorsed by, or contributed to by PSG College of Technology or its faculty.
- **Index:** [all courses and repositories](https://github.com/Prem-Dharshan/academics-index) · full details in [`NOTICE.md`](NOTICE.md)
<!-- academic-info:end -->
