# Elasticsearch Installation (v7.12.0)

## 1. Download and Extract

```bash
wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.12.0-linux-x86_64.tar.gz
tar xvf elasticsearch-7.12.0-linux-x86_64.tar.gz
mv elasticsearch-7.12.0 elasticsearch
```

## 2. Start Elasticsearch
➡️ Go to the Elasticsearch directory:
```bash
cd elasticsearch
```

✅ Recommended: run as a daemon:
```bash
bin/elasticsearch -d -p pid
```

⚠️ If it fails, try running in foreground to view logs:
```bash
bin/elasticsearch
```

## 3. Run as a Systemd Service

Create service file:
```bash
sudo nano /usr/lib/systemd/system/elastic.service
```

Paste:
```ini
[Unit]
Description=Elastic

[Service]
RuntimeDirectory=/home/hadoop/elasticsearch
Environment=ES_HOME=/home/hadoop/elasticsearch
Environment=ES_PATH_CONF=/home/hadoop/elasticsearch/config
Environment=ES_HEAP_SIZE=512M
Environment=ES_JAVA_OPTS=-Xmx2g -Xms2g
Type=simple
User=hadoop
Group=hadoop
ExecStart=/home/hadoop/elasticsearch/bin/elasticsearch
Restart=always

[Install]
WantedBy=multi-user.target
```

Enable and start:
```bash
sudo systemctl daemon-reload
sudo systemctl enable elastic.service
sudo systemctl start elastic.service
sudo systemctl status elastic.service
```

## 4. Test Connection

```bash
curl -X GET "http://localhost:9200/?pretty"
```

## 5. Troubleshooting

If the service fails to start, check logs:
```bash
sudo journalctl -u elastic.service -b
```

---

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

Uncomment and update the following lines:

- Line 32:
```yaml
elasticsearch.hosts: ["http://localhost:9200"]
```

- Line 50:
```yaml
server.ssl.enabled: false
```

---

## 3. Run Kibana as a Service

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

## 4. Accessing Kibana (after Elasticsearch is running)

Allow port through firewall:
```bash
sudo ufw allow 5601/tcp
```

Tunnel port 5601 from your machine to the VM:
```bash
ssh -N -L 5601:localhost:5601 hadoop@10.3.133.xx -vv
```

Then open in your browser:
```
http://localhost:5601
```

You'll see the Kibana dashboard if everything is configured correctly.

# Logstash Installation (v7.12.0)

## 1. Download and Extract

```bash
wget https://artifacts.elastic.co/downloads/logstash/logstash-7.12.0-linux-x86_64.tar.gz
tar xvf logstash-7.12.0-linux-x86_64.tar.gz
mv logstash-7.12.0 logstash
cd logstash
```

## 2. Basic Test Pipeline

Test Logstash with a basic stdin → stdout pipeline:
```bash
bin/logstash -e 'input { stdin { } } output { stdout {} }'
```

Type a message (e.g. `hello world`) and you should get a structured JSON response.

Exit with `Ctrl + D`.

## 3. Optional: Run a Config File

Create a file `first-pipeline.conf`:
```bash
nano first-pipeline.conf
```

Example:
```conf
input {
  stdin { }
}
output {
  stdout { codec => rubydebug }
}
```

Run it:
```bash
bin/logstash -f first-pipeline.conf --config.test_and_exit
bin/logstash -f first-pipeline.conf --config.reload.automatic
```

