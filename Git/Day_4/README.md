Task1: Inspect a live TLS certificate
 Inspected a live TLS Certificate for example.com an google.com
 And added screenshots for observation

Command used : 
curl -vI https://example.com 2>&1 | grep -E 'subject|issuer|expire|SSL|TLS'

curl -vI https://google.com 2>&1 | grep -E 'subject|issuer|expire|SSL|TLS'

Using OpenSSL: 


echo | openssl s_client -connect example.com:443 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates

  These commands connect to the HTTPS server, retrieve the X.509 certificate, and extract the important fields like subject, issuer, and validity dates

  subject=CN = example.com
issuer=CN = Cloudflare TLS Issuing ECC CA 3, O = SSL Corporation, C = US
notBefore=Feb 13 18:53:48 2026 GMT
notAfter=May 14 18:57:50 2026 GMT

installed openssl on EC2 Ubuntu instance   
   sudo apt install curl openssl -y


Task2:   Simulate Certbot on a local domain with a    self-signed cert


Step 1: Generate a Self-Signed Certificate

A self-signed certificate was generated for the local domain myapp.local with a validity of 365 days.

Command used:
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
-keyout /etc/ssl/private/myapp.key \
-out /etc/ssl/certs/myapp.crt \
-subj '/CN=myapp.local'

Output files created
/etc/ssl/private/myapp.key  =>Private key

/etc/ssl/certs/myapp.crt    => SSL certificate

Step 2: Configure Local Domain

The domain myapp.local was mapped to localhost by editing the hosts file.

 added : 127.0.0.1 myapp.local
This allows the browser to resolve myapp.local to the local machine.


Step 3: Configure Nginx SSL Server Block

The Nginx configuration file  updated.

This configuration enables HTTPS on port 443 for the local domain.

Step 4: Test and Reload Nginx Configuration

Test the configuration:
sudo nginx -t
sudo systemctl reload nginx

Step 5: Access the Secure Website

Open the browser and navigate to: https://myapp.local

The browser displayed a security warning:

"Your connection is not private"

Reason: 
The certificate is self-signed

It is not issued by a trusted Certificate Authority (CA).

Browsers trust certificates issued by authorities like Let's Encrypt, but not locally generated certificates

Added Entry in Windows Hosts File

Flushed DNS Cache  by using command:
ipconfig /flushdns

*When testing local domains on cloud servers like Amazon EC2, the client machine must manually map the domain in the hosts file, otherwise DNS resolution will fail.


Task3: Set up Nginx load balancing across two Docker containers

This lab demonstrates how to configure Nginx as a load balancer to distribute traffic between two backend services running in Docker containers on an Ubuntu EC2 instance.
The backend services use the traefik/whoami image, which returns container details such as hostname, making it easy to observe load balancing behavior.

Backend 1 → Port 8081

Backend 2 → Port 8082

Nginx listens on Port 80 and distributes traffic using Round-Robin.
Nginx and docker installed and checked running status of both
sudo apt install -y nginx

sudo docker pull traefik/whoami 
sudo docker run -d --name backend1 -p 8081:80 traefik/whoami 
sudo docker run -d --name backend2 -p 8082:80 traefik/whoami

Created a new Nginx configuration file:

sudo vim /etc/nginx/sites-available/myapp

Enabled the configuration:

sudo ln -s /etc/nginx/sites-available/myapp /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx

Updated Hosts File

Edited the hosts file:

sudo nano /etc/hosts

Added the following entry:

127.0.0.1 myapp.local

Finally Tested Load Balancing

Run multiple requests using a loop:

for i in {1..10}; do curl -s http://myapp.local | grep Hostname; done

or i in {1..6}; do curl -s http://myapp.local | grep Hostname; done

Screenshot attached for reference.