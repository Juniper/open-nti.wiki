
# I'm streaming data from devices but I'm not seeing anything on the Dashboard

To reach the dashboard, traffic have to go through the following path:  
**Device** >(A)> **Host** >(B)> **Container** >(C)> **Fluentd** >(B)> **InfluxDB** >(E)> **Grafana**

### A - Check that traffic is reaching the Host

The best solution is to use TCPDUMP on the Host and filter on destination port
```
On Unix/Mac
tcpdump -i <ingress interface> -n dst port <dest port number>
```

### B - Check that traffic is reaching the container
The best solution is to use TCPDUMP inside the container
```
./docker.cli.sh
tcpdump -i eth0 -n dst port <dest port number>
```

### C - Check Fluentd
Check fluentd logs, inside the container
```
./docker.cli.sh
tail -f /var/log/fluentd.log
```
Nothing should be printed if everything is right

### D - Check if data is properly reaching the database
- connect on Influxdb management interface with a browser on port 8083
- Select Juniper as database on top right corner
- Run query ```show measurements``` to see what is present
- Execute query for ```SELECT * FROM "<measurements>"```

> Destination tables will vary depending of the incoming traffic
> - For MX > jnpr.jvision
> - For QFX5100/EX4300 > jnpr.analyticsd


