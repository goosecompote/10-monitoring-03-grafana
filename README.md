## Домашнее задание к занятию 14 «Средство визуализации Grafana». Павлов Дмитрий

### Задание 1:  
![Задание 1](/pic/pic01.png)  
![Задание 1](/pic/pic02.png) 

### Задание 2:  
PromQL-запросы:  
1.Утилизация CPU, % (100 − idle)  
100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)  
2.CPU Load Average 1 / 5 / 15  
node_load1  
node_load5  
node_load15  
3.Свободная оперативная память.  
node_memory_MemAvailable_bytes  
4.Свободное место на файловой системе. 
node_filesystem_avail_bytes{mountpoint="/",fstype!~"tmpfs|devtmpfs|overlay|squashfs"}  
![Задание 2](/pic/pic03.png)  

### Задание 3:  
![Задание 3](/pic/pic04.png)  

### Задание 4:  
[json model](https://github.com/goosecompote/10-monitoring-03-grafana/blob/main/json.model)  
