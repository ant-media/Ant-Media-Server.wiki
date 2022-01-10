
```
net.core.rmem_max=26214400
net.core.wmem_max=26214400
net.core.rmem_default=26214400
net.core.wmem_default=26214400
net.ipv4.ip_local_port_range = 1024 65000
```

```
cat << EOF >> /etc/security/limits.conf
	root soft     nproc          65535    
	root hard     nproc          65535   
	root soft     nofile         65535   
	root hard     nofile         65535

	antmedia soft     nproc          65535
	antmedia hard     nproc          65535
	antmedia soft     nofile         65535
	antmedia hard     nofile         65535
EOF