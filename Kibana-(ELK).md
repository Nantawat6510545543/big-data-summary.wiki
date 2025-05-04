# Kibana Installation (v7.12.0)

## 1. Download and Extract Kibana

```bash
wget https://artifacts.elastic.co/downloads/kibana/kibana-7.12.0-linux-x86_64.tar.gz
tar xvf kibana-7.12.0-linux-x86_64.tar.gz
mv kibana-7.12.0-linux-x86_64 kibana
cd kibana
```

## 2. Configure Kibana

Edit the config:
```bash
nano config/kibana.yml
```

Uncomment and set the Elasticsearch host:
```yaml
elasticsearch.hosts: ["http://localhost:9200"]
```

## 3. Run Kibana (Foreground)

```bash
bin/kibana
```

---

## 4. Run Kibana as a Service

Create the systemd service:
```bash
sudo nano /usr/lib/systemd/system/kibana.service
```

Paste:
```ini
[Unit]
Description=Kibana

[Service]
Type=simple
User=hadoop
Group=hadoop
ExecStart=/home/hadoop/kibana/bin/kibana -c /home/hadoop/kibana/config/kibana.yml
Restart=always

[Install]
WantedBy=multi-user.target
```

Reload and start the service:
```bash
sudo systemctl daemon-reload
sudo systemctl enable kibana.service
sudo systemctl start kibana.service
sudo systemctl status kibana.service
```
