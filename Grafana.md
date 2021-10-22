# Steps to install:
### On Ubuntu:
- sudo apt-get install -y adduser libfontconfig1
- wget https://dl.grafana.com/enterprise/release/grafana-enterprise_8.2.2_amd64.deb
- sudo dpkg -i grafana-enterprise_8.2.2_amd64.deb

Check grafana status, by default its inactive:
- systemctl status grafana.service
- systemctl start grafana.service

If installing on AWS instance: allow port TCP port 3000 in security groups

Open the browser http://$ubuntuip:3000, default credentials: admin / admin

### Configure Grafana:

- /etc/grafana/grafana.ini : make a copy of this file and then make changes to the file
- After making changes, restart Grafana. If that does not work stop and start the grafana service
-- systemctl restart grafana.service
OR
-- systemctl stop  grafana.service / systemctl start grafana.service