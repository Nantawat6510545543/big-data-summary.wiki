# JupyterLab Setup on Hadoop VM

Assume you are logged in as user: `hadoop`

## 1. Install pip3
```bash
sudo apt install python3-pip
```

## 2. Install JupyterLab
```bash
pip3 install jupyterlab
```

## 3. Optional: Generate and Edit Config
```bash
~/.local/bin/jupyter server --generate-config
nano /home/hadoop/.jupyter/jupyter_server_config.py
```

Add the following to make it passwordless and remotely accessible:
```python
c.NotebookApp.token = ''
c.NotebookApp.password = u''
c.NotebookApp.open_browser = False
c.NotebookApp.port = 8887
c.NotebookApp.ip = '0.0.0.0'
c.NotebookApp.allow_origin = '*'
c.NotebookApp.allow_remote_access = True
```

📘 Reference: [Jupyter directories](https://docs.jupyter.org/en/latest/use/jupyter-directories.html)

---

## 4. Create a JupyterLab Systemd Service

Edit service file:
```bash
sudo nano /etc/systemd/system/Jupyter.service
```

Paste:
```ini
[Unit]
Description=Jupyter Lab
[Service]
Type=simple
User=hadoop
Group=hadoop
WorkingDirectory=/home/hadoop
ExecStart=/home/hadoop/.local/bin/jupyter-lab --config=/home/hadoop/.jupyter/jupyter_server_config.py
Restart=on-failure
RestartSec=5s
[Install]
WantedBy=multi-user.target
```

---

## 5. Enable & Start the Service, Allow Port

```bash
sudo systemctl enable Jupyter.service
sudo systemctl daemon-reload
sudo systemctl start Jupyter.service
sudo systemctl status Jupyter.service
sudo ufw allow 8887/tcp
```

---

## 6. Access JupyterLab

- Direct: `http://10.3.133.xx:8887` (replace with your VM IP)

### Or use SSH tunnel:
```bash
ssh -L 8887:10.3.133.xx:8887 hadoop@10.3.133.xx
```

Then visit:
```
http://localhost:8887
```

🧠 Tip: Replace `10.3.133.xx` with your actual VM IP.