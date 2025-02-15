Step-by-Step Guide to Deploy LLM-Integrated IVR on FreePBX with Debian
1. Prerequisites

    FreePBX Instance (Fresh or Existing)
        OS: Debian 11/12
        Asterisk Version: 18+ (Install using official instructions)
        Enabled AGI Module: res_agi

    Dependencies:
        Python: 3.8+ (Use deadsnakes PPA if needed)
        MariaDB Server
        Redis Server
        LLM API Key: (e.g., OpenAI)

2. Installation Steps
2.1. Prepare the Debian Environment

# Update system
sudo apt update && sudo apt upgrade -y

# Install system dependencies
sudo apt install -y python3-dev python3-venv build-essential libmariadb-dev redis-server git

# Start and enable Redis
sudo systemctl enable --now redis

2.2. Deploy Your IVR Code

# Create deployment directory and clone repository
sudo mkdir -p /opt/ivr && cd /opt/ivr
sudo git clone https://your-repo.com/ivr-system.git .
sudo chown -R asterisk:asterisk .

# Create Python virtual environment as the Asterisk user and install requirements
sudo -u asterisk python3 -m venv venv
sudo -u asterisk ./venv/bin/pip install -r requirements.txt

2.3. Configure FreePBX
AGI Script Setup

# Create the AGI directory if it doesn't exist
sudo mkdir -p /var/lib/asterisk/agi-bin/ivr

# Copy the AGI handler script
sudo cp /opt/ivr/src/ivr/agi_handler.py /var/lib/asterisk/agi-bin/ivr/
sudo chown asterisk:asterisk /var/lib/asterisk/agi-bin/ivr/agi_handler.py
sudo chmod 755 /var/lib/asterisk/agi-bin/ivr/agi_handler.py

Dialplan Configuration (Using FreePBX GUI)

    Create a new Inbound Route.
    Set the Destination to Custom App.
    In Custom App Settings, set:

    AGI(agi://127.0.0.1/ivr/agi_handler.py)

3. Database Setup
3.1. Secure MariaDB Installation (if new)

sudo mysql_secure_installation

3.2. Create Database and User

sudo mysql -u root -p

Then execute the following SQL commands:

CREATE DATABASE freepbx_llm;
CREATE USER 'ivr_user'@'localhost' IDENTIFIED BY 'secure_password';
GRANT ALL PRIVILEGES ON freepbx_llm.* TO 'ivr_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;

3.3. Run Migrations

cd /opt/ivr
sudo -u asterisk ./venv/bin/alembic upgrade head

4. Configuration Files
4.1. Environment Variables

Create a file (e.g., /etc/default/ivr):

sudo nano /etc/default/ivr

Add the following lines:

export LLM_API_KEY="sk-your-key"
export SESSION_KEY="$(python3 -c 'from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())')"
export DB_PASSWORD="secure_password"
export REDIS_PASSWORD="redis-pass"
export LOG_LEVEL="INFO"

4.2. Database Configuration (config/db_config.yml)

database:
  dialect: mysql
  driver: pymysql
  username: ivr_user
  password: <%= ENV['DB_PASSWORD'] %>
  host: localhost
  port: 3306
  database_name: freepbx_llm
  ssl: true  # Enable if using SSL

5. Component Testing
5.1. Manual AGI Test

sudo -u asterisk ./venv/bin/python -m asterisk.agi /opt/ivr/src/ivr/agi_handler.py

5.2. Database Connection Test

from db.db import Database
db = Database()
print(db.get_caller("+1234567890"))  # Should return None initially

5.3. LLM API Test

from llm.llm_client import LLMClient
client = LLMClient()
response = client.get_response({
    "current_input": "Test", 
    "caller_id": "+1234567890",
    "chat_history": []
})
print(response)

6. FreePBX Integration Testing
6.1. Basic Call Flow Test

    Make a Test Call: Dial your FreePBX number.

    Monitor Asterisk CLI:

sudo journalctl -u asterisk -f

Verify Database Entries:

    SELECT * FROM freepbx_llm.chat_history;

6.2. Scenario Testing

    Rate Limiting Check:

    redis-cli KEYS "ratelimit:*"

7. Monitoring & Logging
7.1. Log Management

View structured logs:

sudo journalctl -u asterisk -o json-pretty

7.2. Prometheus Metrics

Access metrics at:

http://<server-ip>:9100/metrics

Key metrics to monitor:

    llm_requests_total{status="success"}
    call_duration_seconds_bucket
    state_transitions_total

8. Troubleshooting
8.1. Common Issues

    AGI Permissions:

sudo ls -l /var/lib/asterisk/agi-bin/ivr/agi_handler.py

Ensure the file is owned by asterisk:asterisk and set to 755.

Database Connection Issues:

    sudo -u asterisk mysql -u ivr_user -p freepbx_llm

8.2. Real-Time Debugging

sudo asterisk -rvvvvv
agi set verbose 5

9. Advanced Setup
9.1. Load Testing with SIPp

sudo apt install -y sipp
# Replace 192.168.1.100 with your PBX IP
sipp -sn uac 192.168.1.100 -d 5000 -r 10 -l 20

9.2. SSL Configuration for MariaDB/Redis

Generate SSL certificates and update your YAML config accordingly:

# config/db_config.yml
database:
  ssl_ca: /etc/ssl/certs/ca-cert.pem
  ssl_cert: /etc/ssl/certs/client-cert.pem
  ssl_key: /etc/ssl/certs/client-key.pem

10. Deployment Checklist

    Validate SSL Certificates: For DB/Redis.

    Test Failover: Verify fallback to canned responses.

    Configure Log Rotation:

    Create /etc/logrotate.d/ivr:

sudo nano /etc/logrotate.d/ivr

Add appropriate logrotate configuration.

Firewall: Set rules to allow Prometheus on port 9100.

Final Checks:

    Backup/restore procedures.
    Monitor systemd services:

        sudo systemctl status asterisk redis

Final Notes

    Test in a Staging Environment: Always verify before deploying to production.
    Session Encryption: Use the generated SESSION_KEY for security.
    Monitor: Keep an eye on system logs and Prometheus metrics.
    Documentation: Ensure you document API rate limits and compliance requirements.

Happy deploying and enjoy your intelligent IVR system! If you run into issues or have improvements, feel free to contribute or reach out.