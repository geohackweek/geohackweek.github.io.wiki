1- In the docker prompt:
  ```sh
   docker_machine ip default
``` 
let's call the returned values the __<ip_address>__

2 - On your command line:
```sh
docker run -itp 8888:8888 --name jupyter_container geohack2016/vectortutorial
```

3 - on your command line:
```sh
jupyter notebook --notebook dir=/notebooks --ip="*" --port 8888 --no-browser
```

4- in your browser, type:
```sh
_<ip_address>_:8888
``` 
