
Please report a bug/issue with the following command log messages:

     ps aux | grep webiopi | grep -v grep
     egrep -v ' (DEBUG|INFO) ' /var/log/webiopi | tail -100
     lsb_release -a
     cat /proc/cpuinfo | egrep '(Hardware|Revision)'
     find /usr/share/webiopi/htdocs/ | wc -l
     uname -a
     grep -v '^#' /etc/webiopi/config | grep -v '^$'
     ls -lh `which python`
     dpkg -l | egrep '(webiopi|setuptools|on-dev|on3-dev|gpio)'
     sudo webiopi -d -l /var/log/webiopi -c /etc/webiopi/config


     curl -u webiopi:raspberry http://localhost:8000/
     curl -u webiopi:raspberry http://localhost:8000/app/gpio-header
     curl -u webiopi:raspberry http://localhost:8000/map
     curl -u webiopi:raspberry http://localhost:8000/revision
     curl -u webiopi:raspberry http://localhost:8000/version
     curl -u webiopi:raspberry 'http://localhost:8000/GPIO/*'
     sudo grep python /var/log/syslog

