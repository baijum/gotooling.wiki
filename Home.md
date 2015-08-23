Welcome to the gotooling wiki!

## Hosting

* Hosting provider: DigitalOcean
* IP: 45.55.61.73
* Check DNS: https://dnschecker.org/#A/gotool.in

## Server Configuration

Server Ubuntu 14.04

Initial setup:
```
apt-get update -y
apt-get upgrade -y
add-apt-repository ppa:nginx/stable -y
apt-get update -y
apt-get install nginx -y
```

## Architecture

Main Site (push state): https://gotool.in/
API backend: https://api.gotool.in/v1/
Static content: https://static.gotool.in/
Redirects: http://www.gotool.in/ -> https://gotool.in/ , https://www.gotool.in/ -> https://gotool.in/