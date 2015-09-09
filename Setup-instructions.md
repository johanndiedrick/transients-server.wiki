After creating your new EC2 Sever, run the following commands:

//create directories

    mkdir transients
    cd transients
    mkdir dev
    cd dev

//setup git

    sudo yum install git
    git clone https://github.com/jdiedrick/transients-server

//pull code

    cd transients-server
    git fetch --all

//install python

    sudo yum install python-setuptools

//install gcc

    sudo yum install gcc

//setup python virtualenv

    virtualenv env
    source env/bin/activate

//install tranisents requirements

    pip install -r requirements.txt

//install supervisor

    sudo easy_install supervisor

//configurate your supervisord config file

    echo_supervisord_conf > supervisord.conf
    supervisord -c supervisord.conf

add the following to the config file

    [program:transients]
    command=/home/ec2-user/transients/dev/transients-server/env/bin/python /home/ec2-user/transients/dev/transients-server/transients.py

//install nginx

    sudo yum install nginx

update file with config
    events {
    worker_connections 1024;
    use epoll;
    }

    http {
    charset utf-8;

    # Enumerate all the Tornado servers here
    upstream frontends {
        server 127.0.0.1:9000;
    }

    default_type application/octet-stream;

    access_log /var/log/nginx/access.log;

    keepalive_timeout 65;
    proxy_read_timeout 200;
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    gzip on;
    gzip_min_length 1000;
    gzip_proxied any;
    gzip_types text/plain text/css text/xml
               application/x-javascript application/xml
               application/atom+xml text/javascript;

    # Only retry if there was a communication error, not a timeout
    # on the Tornado server (to avoid propagating "queries of death"
    # to all frontends)
    proxy_next_upstream error;

    server {
        listen 80;

        location ^~ /static/ {
            root /home/ec2-user/transients/dev/transients-server;
            if ($query_string) {
                expires max;
            }
        }

        location / {
            proxy_pass_header Server;
            proxy_set_header Host $http_host;
            proxy_redirect off;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Scheme $scheme;
            proxy_pass http://frontends;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
        }
    }
    }



change dns to point to your server/ip address

** references **

https://gist.github.com/didip/802561

http://thegoodbits.sulpy.com/blog/2013/07/13/how-to-build-a-resilient-aws-ec2-linux-instance-utilizing-nginx-and-node-dot-js/

https://serversforhackers.com/monitoring-processes-with-supervisord

https://gist.github.com/jhjguxin/6208474
