# 环境准备


## 安装MySQL
	yum install -y mysql-server

## 初始化MySQL表结构
```bash
export HOME=/home/work
export WORKSPACE=$HOME/open-falcon
mkdir -p $WORKSPACE
cd $WORKSPACE

git clone https://github.com/open-falcon/scripts.git     
cd ./scripts/
mysql -h localhost -u root -p < db_schema/graph-db-schema.sql
mysql -h localhost -u root -p < db_schema/dashboard-db-schema.sql
```

## 下载编译好的组件
```bash
DOWNLOAD="https://xxxx"
cd $WORKSPACE

mkdir ./tmp
#下载
wget $DOWNLOAD -O open-falcon-latest.tar.gz

#解压
tar -zxf open-falcon-latest.tar.gz -C ./tmp/
for x in `find ./tmp/ -name "*.tar.gz"`;do \
	app=`echo $x|cut -d '-' -f2`; \
	mkdir -p $app; \
	tar -zxf $x -C $app; \
done
```
 
## Transfer

transfer默认监听在:8433端口上，agent会通过jsonrpc的方式来push数据上来。

```bash
cd $WORKSPACE/transfer/
mv cfg.example.json cfg.json

# 默认情况下（所有组件都在同一台服务器上），保持cfg.json不变即可
# cfg.json中的各配置项，可以参考 https://github.com/open-falcon/transfer/blob/master/README.md

# 启动transfer
./control start

#查看日志
./control tail
```


## Agent

每台机器上，都需要部署agent，agent会自动采集预先定义的各种采集项，每隔60秒，push到transfer。

```bash
cd $WORKSPACE/agent/
mv cfg.example.json cfg.json

# 默认情况下（所有组件都在同一台服务器上），保持cfg.json不变即可
# cfg.json中的各配置项，可以参考 https://github.com/open-falcon/agent/blob/master/README.md

# 启动
./control start

# 查看日志
./control tail
```


## Graph
graph组件是存储绘图数据、历史数据的组件。transfer会把接收到的数据，转发给graph。

```bash
cd $WORKSPACE/graph/
mv cfg.example.json cfg.json

# 默认情况下（所有组件都在同一台服务器上），保持cfg.json不变即可
# cfg.json中的各配置项，可以参考 https://github.com/open-falcon/graph/blob/master/README.md

# 启动
./control start

# 查看日志
./control tail
```

## Query
query组件，绘图数据的查询接口，query组件收到用户的查询请求后，会从后端的多个graph，查询相应的数据，聚合后，再返回给用户。

```bash
cd $WORKSPACE/query/
mv cfg.example.json cfg.json

touch graph_backends.txt
echo "graph-00 127.0.0.1:6070" > graph_backends.txt

# 默认情况下（所有组件都在同一台服务器上），保持cfg.json不变即可
# cfg.json中的各配置项，可以参考 https://github.com/open-falcon/query/blob/master/README.md
# graph_backends.txt 的格式，也请一并参考README

# 启动
./control start

# 查看日志
./control tail
```

## Dashboard
dashboard是面向用户的查询界面，在这里，用户可以看到push到graph中的所有数据，并查看其趋势图。

**Install dependency**
```bash
yum install -y python-virtualenv  # run as root

cd $WORKSPACE/dashboard/
virtualenv ./env

./env/bin/pip install -r pip_requirements.txt
./env/bin/easy_install mysql-python


```

**Configuration**
```bash
# config的路径为 $WORKSPACE/dashboard/rrd/config.py，里面有数据库相关的配置信息，如有必要，请修改。默认情况下(所有组件都在同一台服务器上)，保持默认配置即可
# 数据库表结构初始化，请参考前面的 环境准备 阶段
```

**启动**
	
	./control start
	--> goto http://127.0.0.1:8081
	

**查看日志**

	./control tail

**停止**

	./control stop