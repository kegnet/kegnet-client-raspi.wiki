[Home](/kegnet/kegnet-client/wiki) | [Install](Install) | [pourd](pourd) | [kegnet-client](kegnet-client) | [GPIO Pin Assignment](GPIO)
***
# kegnet-client

kegnet-client is the KegNet client temperature and pour transmitter daemon.  The current kegnet-client uses [Xively](https://xively.com).  The older version signs the data and transmits to a custom REST backend written in Liferay.

## Function

* Reads temperature from W1 device
* Transmits temperature at regular intervals
* Monitors /usr/share/kegnet-client/spool for new .pour files
* Transmits pour data
* Deletes .pour file upon successful transmission

## Code

* Written in Python, code at pourd.py
* Uses [ConfigParser](http://docs.python.org/2/library/configparser.html) to read configuration
* Uses [Pyinotify](http://pyinotify.sourceforge.net/) to monitor directory for new files
* Uses [xively-python](https://github.com/xively/xively-python) to transmit data to Xively
* Uses [syslog](http://docs.python.org/2/library/syslog.html) library to write logs

## Operation

* Executable located at /usr/share/kegnet-client/lib/client.py
* Started and managed as a daemon by [systemd](http://www.freedesktop.org/wiki/Software/systemd)
* Service configuration file is /usr/share/kegnet-client/service/kegnet-client.service
* .service file is linked into /etc/systemd/system/multi-user.target.wants to start up on multi-user run level
* To manually start kegnet-client execute /usr/share/kegnet-client/start-kegnet-client or systemctl start kegnet-client.service
* To manually stop kegnet-client execute /usr/share/kegnet/stop-kegnet-client or systemctl stop kegnet-client.service

## Configuration

* Reads configuration from /usr/share/kegnet-client/conf/client.conf
* Conf file contains 2 parameters: feedId and apiKey
* feedId is the device's assigned Xively feed id
* apiKey is the device's assigned Xively key

## Output

* Logs using syslog to /var/log/user.log