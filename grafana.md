# Monitor Terrason with grafana & influxdb

- fix terrason IP on your box/routeur/dhcp
- install grafana on a debian (On raspbian add official repository of the grafana project)
- install influxdb
- add measurements into crontab

```*/5 * * * * curl -i -XPOST 'http://localhost:8086/write?db=terrarium' --data-binary "temp value=`curl 192.168.2.101/temp`" &```

```*/5 * * * * curl -i -XPOST 'http://localhost:8086/write?db=terrarium' --data-binary "hum value=`curl 192.168.2.101/hum`" &```

(terrason ip is 192.168.2.101)

- add datasource in grafana
- add graphics