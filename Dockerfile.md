***

* dockerfile:
```
FROM centos:latest
RUN mkdir -p /data/tools/apache-tomcat-7.0.72
RUN mkdir -p /data/tools/jdk1.8.0_111
COPY apache-tomcat-7.0.72 /data/tools/apache-tomcat-7.0.72
COPY jdk1.8.0_111 /data/tools/jdk1.8.0_111
COPY apache-flume-1.7.0 /data/tools/apache-flume-1.7.0
COPY hosts /data
COPY start.sh /data
RUN chmod 755 /data/start.sh
ENTRYPOINT /data/start.sh
```

* start.sh
```
export JAVA_HOME=/data/tools/jdk1.8.0_111
export CLASSPATH=.:$JAVA_HOME/jre/lib/rt.jar:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar
export CATALINA_HOME=/data/tools/apache-tomcat-7.0.72
export PATH=$JAVA_HOME/bin:$PATH
cp /data/hosts /etc/
/data/tools/apache-tomcat-7.0.72/bin/startup.sh
/data/tools/apache-flume-1.7.0/bin/flume-ng agent -n a2 -c conf -f /data/tools/apache-flume-1.7.0/conf/flume-conf.properties &
tail -f /data/tools/apache-tomcat-7.0.72/logs/catalina.out
```

***