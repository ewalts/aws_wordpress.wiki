I've created this page. Because every online recommendation I found, were for older versions of Docker and would not work for me.
This works with Docker version 24.0.5.

Here are the steps to relocate Docker's data root directory.

Stop Docker service and socket
```
sudo systemctl stop docker.service
sudo systemctl stop docker.socket
```

Change the ExecStart value of the docker service.
```
sudo vi /lib/systemd/system/docker.service
```
Modify the ExecStart line to include the path to your desired path. 
This should be a different mount point. 
```
ExecStart=/usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock
ExecStart=/usr/bin/dockerd **--data-root={{ new_docker_path }}**  -H fd:// --containerd=/run/containerd/containerd.sock
```
Migrate all data from the original location to the new location.

```
sudo rsync -aqxp /var/lib/docker/  {{ new_docker_path }}
```
Reload the system daemon and start docker.
```
sudo systemctl daemon-reload
sudo systemctl start docker.service
```
Docker should now be accessing and storing containers, volumes, etc, in the new location.