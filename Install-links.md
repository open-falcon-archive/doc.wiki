# Links

falcon告警合并后的详细信息查看

## install dependency

    # yum install -y python-virtualenv
    $ cd /home/work/open-falcon/links/
    $ virtualenv ./env
    $ ./env/bin/pip install -r pip_requirements.txt -i http://pypi.douban.com/simple


## init database and config

- database schema: scripts/schema.sql
- database config: frame/config.py


## start

    $ ./control start
    	--> goto http://127.0.0.1:5090
    $ ./control tail
    	--> tail log


