# Setting up Blog-App with NginX

## Initial Setup

First clone the [Blog-App](https://github.com/DevOpsByNavin/Blog-App) project into your own machine.  
We will be serving this site using NginX.

`git clone https://github.com/DevOpsByNavin/Blog-App`


## Installation

The project uses a couple of technologies that we must have installed on our system to run.  
Let's go through them one by one:

1. **Postgres** 

It is the DBMS that stores the user-related information.   

```bash
sudo apt install postgresql
```

2. **NVM**

It allows us to install and manage `Node.js` used by the backend code.

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.5/install.sh | bash
```

3. **Node.js**

`Node.js` is a runtime environment that allows you to run JS outside of the browser. 
We use the `nvm` that we have previously installed to install `Node.js`

```bash
nvm install --lts && nvm use --lts
```

4. **NginX**

Nginx will act as a reverse proxy, forwarding request to corresponding backends.

```bash
sudo apt install nginx
```

At last check if packages are properly installed or not, 

![installation-verification](assets/installation-verification.png)

> Note: `npm` is package manager that installs automatically when installing `node.js`

## Configuration

The project is just raw, we have to configure it to run it. 
We will configure `postgresql`, `backends`, `frontend` as well as `nginx`.

### Postgres

1. Log into the postgres and note the path for `hba` and `config` file.

![postgres_path](assets/postgres-path.png)

In my case, these are the paths: 

- `/etc/postgresql/17/main/pg_hba.conf`
- `/etc/postgresql/17/main/postgresql.conf`

2. Navigate to  `pg_hba.conf`, add the line `host all all 127.0.0.1/32 md5` at the end of the file.

3. Navigate to  `postgresql.conf`, uncomment the line at `60`, it should be like `listen_addresses = 'localhost'`.

4. Then restart the `postgresql` server.

```bash
sudo systemctl restart postgresql
```

#### Postgres Database

Now it's time to add database and user required by the project.

```sql

┌──navin@debian(~/Blog-NginX) main
└─➜ sudo -u postgres psql
psql (17.7 (Debian 17.7-0+deb13u1))
Type "help" for help.

postgres=# CREATE USER fellowship WITH ENCRYPTED PASSWORD 'fellowship';
CREATE ROLE
postgres=# CREATE DATABASE fellowship OWNER fellowship;
CREATE DATABASE
postgres=# GRANT ALL PRIVILEGES ON DATABASE fellowship TO fellowship;
GRANT
postgres=# \connect fellowship
You are now connected to database "fellowship" as user "postgres".
fellowship=# GRANT ALL PRIVILEGES ON SCHEMA public TO fellowship;
GRANT
fellowship=# ALTER SCHEMA public OWNER TO fellowship;
ALTER SCHEMA
fellowship=# \q
```

Let's just verify the user creation,

![postgres-login-test](assets/postgres-login-test.png)

### Frontend

1. Navigate to the corresponding directory and copy `.env.example` as `.env`
2. Add api key: `VITE_API_URL`.

> You can create an api key by creating an account on [clerk.com](https://clerk.com).  
> Don't copy/paste from the attached image, that won't work.

![frontend-env](assets/frontend-env.png)

> Note: I will be running this project inside a `VM`, therefore the `VITE_API_URL` is the `ip` of the VM itself. But if you are running this directly on your machine replace the `ip` with `localhost`.

3. Install all dependencies.

```bash
npm install --legacy-peer-deps
```

![frontend-npm-install](assets/frontend-npm-install.png)

4. Build the frontend

The reason we are building the frontend instead of directly starting the server is because we will be serving the static file using `NginX`.

```bash
npm run build
```
![frontend-build](assets/frontend-build.png)

5. Move the newly created `dist` folder to `/var/www/blog-app`

```bash
sudo mkdir -p /var/www/blog-app && sudo mv dist/* /var/www/blog-app/
```

### Backend

Given the project uses two backends `backend1` and `backend2`, we have to configure both.

`backend1` handles the api for user related operation,  
whereas, `backend2` manages blogs and comments.

For each of the backends:

1. Copy `.env.example` as `.env`
2. Add api key: `CLERK_PUBLISHABLE_KEY` and `CLERK_SECRET_KEY`

> Note: Get your own API key from [clerk.com](https://clerk.com).

![backend1-env](assets/backend1-env.png)

3. Install dependency

```bash
npm install
```
![npm-install](assets/npm-install.png)

4. Migrate the database

```bash
npm run migrate
```
![npm-run-migrate](assets/npm-run-migrate.png)


> **Repeat all the steps (1-4) for `backend2` as well**


### NginX

#### SSL certificate

This could be optional, but we will be serving our site on `https` instead of `http`.  
For this we can create a self signed certificate using `openssl`.

1. Navigate to `/etc/nginx/ssl`

```bash
sudo mkdir -p /etc/nginx/ssl/ && cd /etc/nginx/ssl
```

2. Generate a private key

```bash
sudo openssl genpkey -algorithm RSA -out key.pem
```

3. Generate a self signed certificate

```bash
sudo openssl req -new -x509 -key key.pem -out cert.pem -days 365
```

![ssl-certificate](assets/ssl-certificate.png)

4. Make sure `/etc/nginx/ssl` is Read only.

```bash
┌──navin@debian(/etc/nginx)
└─➜ sudo chmod -R 600 /etc/nginx/ssl
```

#### NginX config

Copy this config to `/etc/nginx/nginx.conf`

```nginx
events{}

http {
    include mime.types;

    server {
        listen 80; 
        return 301 https://$host$request_uri;
    }

    server {
        listen 443 ssl;
        listen [::]:443 ssl;

        root /var/www/blog-app;
        index index.html;

        ssl_certificate /etc/nginx/ssl/cert.pem;
        ssl_certificate_key /etc/nginx/ssl/key.pem;

        ssl_protocols TLSv1.2 TLSv1.3;
        ssl_prefer_server_ciphers off;

        location / {
            try_files $uri $uri/ /index.html;
        }

        location /api/users {
            proxy_pass http://127.0.0.1:3000;
            include proxy_params;
        }

        location /api/blogs {
            proxy_pass http://127.0.0.1:3001;
            include proxy_params;
        }

        location /api/comments {
            proxy_pass http://127.0.0.1:3001;
            include proxy_params;
        }
    }
}
```

## Starting the servers

1. Start both of the backend (`backend1` and `backend2`) in two different terminal

```bash
npm start
```
![backend-server](assets/backend-server.png)

2. Start nginx

```bash
sudo systemctl start nginx
```

## Live Site

The site should be live and functioning at `192.168.38.130`.

![blog-app-main-interface](assets/blog-app-main-interface.png)

![blogs-section](assets/blogs-section.png)