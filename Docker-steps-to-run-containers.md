## WINDOWS
1- In the docker prompt:
```sh
docker-machine ip default
``` 
let's call the returned values the "IPaddress"

2 - On your command line:
```sh
docker run -itp 8888:8888 --name jupyter_container geohackweek2016/arraystutorial
```

3 - on your command line:
```sh
jupyter notebook --notebook-dir=/notebooks --ip="*" --port=8888 --no-browser
```

4- in your browser, type:
```sh
IPaddress:8888
```

**NOTE: For vectortutorial, please activate `vectorenv` by command: `source activate vectorenv` before you open jupyter notebook**

## MAC OSX/Linux
1 - On your command line:
```sh
docker run -i -t -p 8888:8888 --name jupyter_container geohackweek2016/arraystutorial
```

2 - on your command line:
```sh
jupyter notebook --notebook-dir=/notebooks --ip="*" --port=8888 --no-browser
```

3 - in your browser, type:
```sh
localhost:8888
``` 

**NOTE: For vectortutorial, please activate `vectorenv` by command: `source activate vectorenv` before you open jupyter notebook**
