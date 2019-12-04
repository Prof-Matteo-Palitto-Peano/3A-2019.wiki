`matteo@miniPC:~$ cat simpleWebServer.sh`

```shell
thisScript=$$ # memorizza il process ID di questo Script
# ps $thisScript
# aggiungo named pipe che va a fornire nc con la risposta da mandare
mkfifo in
(echo -n; sleep 999) > in & # devo mantenere il pipe aperto
nc -q1 -lp 8080 < in | while read key value; do
  # Per poter rilevare il Carriage Return che indica la fine dell'HTTP header
  specialChar="$(echo -ne $key | od -An -c)" 
  # echo "$specialChar"
  if [ "$specialChar" = "  \r" ]; then 
    echo HEADER end
    # mando una risposta al Browser
    # TODO: inviare la risorsa richiesta
    echo -e "HTTP/1.1 200 OK\r\n$(date)\r\n\r\n<h1>hello world from $(hostname) on $(date)</h1>\r\n" > in
    # termino la connessione una volta risposto al Browser
    read father children <<< $(ps --forest -o pid= -g $(ps -o sid= -p $thisScript))
    kill -9 $children # senza eliminare il padre (la shell)
    rm -f in
    exit
  fi
  echo $key | sed l | (read key; read g; read g)
  echo "parsing: $key $value"
  case $key in
    'GET')
	echo "detected $key method"
	method=$key
	echo $value | read path version
	;;
    'User-Agent:')
	echo "detected $key"
	userAgent="$value"
	;;
    'Host:')
	echo "detected $key"
	host="$value" 
	;;
    *)
	;;
  esac
done
```