## Open Ports or Use SSH Tunnel

If you want to access a service via browser but it's blocked by a firewall, follow one of the methods below.

### 1. Allow the Port Through Firewall

```bash
sudo ufw allow <port>/tcp
sudo ufw reload
```

### 2. Use SSH Tunnel (if firewall still blocks browser access)

```bash
ssh -L <port>:<your-vm-ip>:<port> hadoop@<your-vm-ip>
```

Then access from your browser:
```
http://localhost:<port>
```

---

### 🔍 Example: Open HDFS Web UI (port 9870)

Allow through firewall:
```bash
sudo ufw allow 9870/tcp
sudo ufw reload
```

SSH tunnel from your local machine:
```bash
ssh -L 9870:10.3.132.222:9870 hadoop@10.3.132.222
```

Then open:
```
http://localhost:9870
```
