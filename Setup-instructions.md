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

//install nginx
sudo yum install nginx
update file with config

change dns
