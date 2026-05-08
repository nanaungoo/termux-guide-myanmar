# 08 — Python Development

> **Level:** Intermediate | **Termux**

## Python Installation

```bash
# Python install
pkg install python

# Version ကြည့်ရန်
python --version
python3 --version

# pip install (usually included)
pkg install python-pip
```

## pip Package Manager

### Basic Commands
```bash
pip install package_name        # Install
pip install package==1.0.0      # Specific version
pip install --upgrade package   # Upgrade
pip uninstall package_name      # Uninstall
pip list                        # Installed packages
pip freeze                      # Requirements format
pip show package_name           # Package info
pip search keyword              # Search (may not work)
```

### Requirements File
```bash
# Generate
pip freeze > requirements.txt

# Install from file
pip install -r requirements.txt
```

### pip Configuration
```bash
# Mirror (faster in some regions)
pip install -i https://pypi.tuna.tsinghua.edu.cn/simple package_name

# Permanent mirror
pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple
```

## Virtual Environments

### venv
```bash
# Create
python -m venv myenv

# Activate
source myenv/bin/activate

# Deactivate
deactivate

# Delete
rm -rf myenv
```

### virtualenv
```bash
pip install virtualenv
virtualenv myenv
source myenv/bin/activate
```

### Why Virtual Environments?
- Project-specific dependencies
- Version conflicts ကာကွယ်ရန်
- Clean uninstall

## Python Basics

### Running Python
```bash
python                    # Interactive REPL
python script.py          # Run script
python -c "print('hi')"  # One-liner
python -m module          # Run module
```

### pip vs pip3
```bash
# Usually same in Termux
pip install numpy
pip3 install numpy
```

## Common Packages

### Data Science
```bash
pip install numpy pandas matplotlib scipy
```

### Web Development
```bash
pip install flask django fastapi
```

### Networking
```bash
pip install requests aiohttp httpx
```

### Database
```bash
pip install sqlite3        # Built-in
pip install pymongo redis
```

### CLI Tools
```bash
pip install click rich typer
```

### Machine Learning
```bash
pip install scikit-learn
# TensorFlow/PyTorch may need special builds
```

## Python Web Frameworks

### Flask
```bash
pip install flask
```

```python
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello():
    return 'Hello from Termux!'

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

### FastAPI
```bash
pip install fastapi uvicorn
```

```python
from fastapi import FastAPI
app = FastAPI()

@app.get('/')
def read_root():
    return {'Hello': 'Termux'}

# Run: uvicorn main:app --host 0.0.0.0 --port 8000
```

## Database

### SQLite
```python
import sqlite3

conn = sqlite3.connect('database.db')
cursor = conn.cursor()
cursor.execute('CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, name TEXT)')
cursor.execute('INSERT INTO users (name) VALUES (?)', ('Alice',))
conn.commit()
conn.close()
```

### PostgreSQL / MySQL
```bash
# Client libraries
pip install psycopg2-binary pymysql

# Termux မှာ server ထည့်ခြင်း
pkg install postgresql
pkg install mariadb
```

## Jupyter Notebook

```bash
pip install jupyter
jupyter notebook --ip 0.0.0.0 --port 8888
```

Browser မှာ `http://localhost:8888` ဖွင့်ပါ (သို့) `http://<phone-ip>:8888`

## Scripting Best Practices

### Shebang Line
```python
#!/data/data/com.termux/files/usr/bin/python3
print("Hello from Termux!")
```

```bash
chmod +x script.py
./script.py
```

### Virtual Environment per Project
```bash
mkdir myproject && cd myproject
python -m venv venv
source venv/bin/activate
pip install requests flask
```

## Termux-Specific Issues

### Compilation Errors
```bash
# Build dependencies install
pkg install build-essential
pkg install libffi openssl

# Some packages need special flags
CFLAGS="-I$PREFIX/include" pip install package
```

### lxml / Pillow
```bash
# May need pre-built
pkg install libxml2 libxslt
pip install lxml

pkg install libjpeg-turbo libpng
pip install Pillow
```

### NumPy / SciPy
```bash
# Usually installable directly
pip install numpy scipy

# If fails, try
pkg install openblas
pip install numpy --no-cache-dir
```

## Tips

1. **Always use venv** — Project isolation အတွက်
2. **requirements.txt** — Dependencies track ပါ
3. **pip freeze** — Installed packages list သိမ်းပါ
4. **Build tools** — `build-essential` install ပါ compiled packages အတွက်
5. **Termux API** — `termux-api` package ဖြင့် device features access

## Next
→ [09 — Node.js Development](09-development-nodejs.md)
