# **Deploying a Next.js/React.js/ Express.js Server/Vite Project Application with Nginx and PM2**
- This script is written for an Ubuntu EC2

## **1. System Update and Nginx Installation**
```sh
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install nginx
```

## **2. Install Node.js via NVM**
```sh
# Download and install nvm:
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash

# in lieu of restarting the shell
\. "$HOME/.nvm/nvm.sh"

# Download and install Node.js:
nvm install 22

# Verify the Node.js version:
node -v # Should print "v22.21.0".

# Verify npm version:
npm -v # Should print "10.9.4".

```

## **3. Generate SSH Key**
```sh
ssh-keygen -t rsa -b 4096 -C "email id" -f ~/.ssh/id_rsa -N ""
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_rsa
cat ~/.ssh/id_rsa.pub
```

Add this ssh-key in your github.

## **4. Clone and Setup Project**
```sh
git clone <repo-url> ~
cd project
npm i
npm run build
cd ~
```

## **5. Configure Nginx for Reverse Proxy**
```sh
sudo nano /etc/nginx/sites-available/{folder_name}
```
**Add the following content:**
```nginx
server {
    listen 80;
    server_name domain_name publicIpv4_address(of EC2);

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```
**Enable the configuration and restart Nginx:**
```sh
sudo ln -s /etc/nginx/sites-available/{folder_name} /etc/nginx/sites-enabled
sudo nginx -t
sudo service nginx restart
```

NOte: keep any folder name ,it will be needede when you reload the server.

## **6. Process Management with PM2**
```sh
npm i -g pm2
pm2 start npm --name "Backend hosting" -- start
```
Note: before doing this add the Ipv4 address in AWS Route53 or the DNS Servers else it will fail

## **7. Setup HTTPS with Certbot**
```sh
sudo apt update
sudo apt install certbot python3-certbot-nginx -y
sudo certbot --nginx -d domain_name
```

---

# **PM2 Commands for Different Frameworks**

| Framework | PM2 Command |
|-----------|------------|
| Vite Project | `pm2 start npm --name "vite-preview" -- run preview` |
| Next.js Server | `pm2 start npm --name "Backend hosting" -- start` |
| React App | `pm2 start "serve -s build -l 3000" --name react-app` |
| Express.js Server | `pm2 start server.js` |

---

# **Nginx Configuration for PHP Hosting**
If hosting a PHP-based project instead of Next.js/React/Vite:
```nginx
server {
    listen 80;
    server_name your-domain-name-or-public-ip;

    root /var/www/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```


# **Useful References**
- [Nginx Installation & SSL Setup with Certbot on AWS EC2](https://dev.to/ashirbadgudu/nginx-installation-https-ssl-setup-with-certbot-in-aws-ec2-1ee6)
- [Deploying a Next.js App on EC2 with PM2 and Nginx](https://suvankar.medium.com/deploying-a-next-js-application-on-an-ec2-instance-with-pm2-and-nginx-922975ecd611)
- [Step-by-Step Guide to Deploy Next.js with Nginx on AWS](https://appluex.com/insights/deploy-nextjs-app-nginx-aws-ec2-ubuntu)
- [Deploying a Node.js Server on EC2](https://medium.com/@siddhantshaha28/step-by-step-guide-to-deploy-a-node-js-server-on-amazon-ec2-72fd48f89cbd)
