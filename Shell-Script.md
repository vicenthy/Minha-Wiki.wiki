# fast shell comand

get pid from port

`netstat -anop | grep 8080 | awk '{split(,a,"/"); print a[1]}'`