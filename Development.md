# Set up development environment on MacOS
## Flask
```
git clone git@github.com:salathegroup/crowdbreaks-flask-api.git && cd crowdbreaks-flask-api
conda env create -f environment.yml
source activate crowdbreaks-flask

# start server
python app.py
```
Set up configuration:

* default keys: `config.py`

* secret keys: `instance/config.conf`
```
mkdir instance
cp config.py.example ./instance/config.py
# Set secret keys accordingly...
```

## Redis
```
brew install redis
# start redis-server using config file 
redis-server /usr/local/etc/redis.conf

# or using brew services
brew services start redis
# logfile under: /usr/local/var/log/redis.log
# config file: /usr/local/etc/redis.conf
# data: /usr/local/var
```

Test redis using: `redis-cli ping` 

## Logstash
```
brew install logstash
```
Unfortunately, currently logstash doesn't seem to support daemonization out of the box. Consider docker version or write launchd script.

* Executable: `/usr/local/Cellar/logstash/5.3.1/bin/logstash`
* Execute from config: `/usr/local/Cellar/logstash/5.3.1/bin/logstash -f myconfig.config`
* Logfile: `/usr/local/var/log/logstash.log`
