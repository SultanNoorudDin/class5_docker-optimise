# Flask + Gunicorn + Nginx Deployment on AWS EC2

related Linkedin Post: (https://lnkd.in/p/g_AhtnGp)



A step-by-step deployment setup running a Python **Flask** application served by **Gunicorn** (managed via `systemd`) behind an **Nginx** reverse proxy on an **AWS EC2** Ubuntu instance.

---

## Architecture Overview

text
Client Browser (http://<EC2-PUBLIC-IP>)
        │
        ▼ (Port 80 / HTTP)
     Nginx (Reverse Proxy)
        │
        ▼ (Unix Domain Socket: /home/ubuntu/flask_app/flaskapp.sock)
Gunicorn Workers (systemd: flaskapp.service)
        │
        ▼
   Flask App (app.py)
Setup & Deployment Commands
1. Connect to EC2 and Update System Packages
Bash
ssh -i "linux-fundamental.pem" ubuntu@ec2-3-26-49-171.ap-southeast-2.compute.amazonaws.com
sudo apt update && sudo apt upgrade -y
2. Install System Dependencies
Bash
sudo apt install -y python3-pip python3-venv nginx
3. Configure Virtual Environment & Python Dependencies
Bash
cd ~/flask_app
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
deactivate
4. Configure and Start the Gunicorn systemd Service
Bash
sudo cp ~/flask_app/deploy/flaskapp.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl start flaskapp
sudo systemctl enable flaskapp
sudo systemctl status flaskapp --no-pager
5. Configure Nginx as a Reverse Proxy
Bash
sudo cp ~/flask_app/deploy/flaskapp.nginx /etc/nginx/sites-available/flaskapp
sudo ln -s /etc/nginx/sites-available/flaskapp /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t
sudo systemctl restart nginx
sudo systemctl enable nginx
6. Verify the Deployment
Bash
curl -i [http://127.0.0.1/](http://127.0.0.1/)
Then open http://3.26.49.171 in your browser (ensure HTTP / Port 80 is allowed in the EC2 Security Group).

## Challenges Faced & How They Were Resolved
502 Bad Gateway & (13: Permission denied) on Unix Socket

Symptom: Both flaskapp.service and nginx.service were active, yet browser requests returned 502 Bad Gateway, and /var/log/nginx/error.log showed connect() to unix:/home/ubuntu/flask_app/flaskapp.sock failed (13: Permission denied).

Cause: Nginx workers require execute (+x) traversal permission on parent directories (/home/ubuntu and /home/ubuntu/flask_app) to reach a socket located inside a user's home directory.

Fix: Granted traversal permissions on the parent path (chmod +x /home/ubuntu /home/ubuntu/flask_app) and restarted flaskapp and nginx (or alternatively place the socket in a dedicated runtime directory such as /run/flaskapp/).

## Testing Against TCP Port 8000 Instead of the Unix Socket

Symptom: Running curl http://127.0.0.1:8000 returned Failed to connect to 127.0.0.1 port 8000.

Cause: While an initial manual test used --bind 0.0.0.0:8080, flaskapp.service bound Gunicorn to unix:/home/ubuntu/flask_app/flaskapp.sock rather than a TCP port.

Fix: Verified traffic through Nginx (curl -i http://127.0.0.1/) and checked socket/service status directly.

## Private vs. Public IP & Security Group Access

Symptom: Opening the private VPC IP (172.31.47.70) from an external browser does not reach the instance over the public internet.

Fix: Use the EC2 instance's public IPv4 address (3.26.49.171) and confirm inbound port 80 is permitted in the EC2 Security Group.

## Minor Shell Typos During Setup

Examples: Typing active instead of activate (source venv/bin/activate), sudp instead of sudo, or accidentally pasting brackets around a URL in Bash.

Fix: Re-ran the corrected commands and verified systemctl / nginx -t outputs after each change.
