<pre>
 <h1> Docker Network </h1>
Create a network
mahsan@u22:~$ <b>docker network create --driver=bridge --subnet=192.168.0.1/24 --gateway=192.168.0.1 test-network</b>
879407b679a7b365ca37a03836b4e1927ec5a820de7c32cb6fb3e9ef62b211c2
mahsan@u22:~$ docker network ls
NETWORK ID     NAME           DRIVER    SCOPE
869a84b727b4   bridge         bridge    local
989a8e1f9a23   host           host      local
5cc787ac26d6   none           null      local
879407b679a7   test-network   bridge    local
mahsan@u22:~$ docker network inspect test-network
[
    {
        "Name": "test-network",
        "Id": "879407b679a7b365ca37a03836b4e1927ec5a820de7c32cb6fb3e9ef62b211c2",
        "Created": "2022-12-25T16:13:29.561502381Z",
        "Scope": "local",
        "Driver": "bridge",
        "EnableIPv6": false,
        "IPAM": {
            "Driver": "default",
            "Options": {},
            "Config": [
                {
                    "Subnet": "192.168.0.1/24",
                    "Gateway": "192.168.0.1"
                }
            ]
        },
        "Internal": false,
        "Attachable": false,
        "Ingress": false,
        "ConfigFrom": {
            "Network": ""
        },
        "ConfigOnly": false,
        "Containers": {},
        "Options": {},
        "Labels": {}
    }
]
mahsan@u22:~$ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:de:de:43 brd ff:ff:ff:ff:ff:ff
    inet 192.168.0.171/24 brd 192.168.0.255 scope global enp0s3
       valid_lft forever preferred_lft forever
    inet6 fd00:a84e:3f64:bab2:a00:27ff:fede:de43/64 scope global dynamic mngtmpaddr noprefixroute
       valid_lft 535426sec preferred_lft 401569sec
    inet6 fe80::a00:27ff:fede:de43/64 scope link
       valid_lft forever preferred_lft forever
3: docker0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default
    link/ether 02:42:76:7a:50:3f brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever
    inet6 fe80::42:76ff:fe7a:503f/64 scope link
       valid_lft forever preferred_lft forever
5: veth5066e63@if4: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master docker0 state UP group default
    link/ether 72:8d:57:e7:28:d3 brd ff:ff:ff:ff:ff:ff link-netnsid 0
    inet6 fe80::708d:57ff:fee7:28d3/64 scope link
       valid_lft forever preferred_lft forever
6: br-879407b679a7: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default
    link/ether 02:42:3b:9d:1f:57 brd ff:ff:ff:ff:ff:ff
    inet 192.168.0.1/24 brd 192.168.0.255 scope global br-879407b679a7
       valid_lft forever preferred_lft forever
mahsan@u22:~$ curl 192.168.0.171:8081

mahsan@u22:~$ docker run -itd --name c2 -p 8080:80 nginx
e0887f76ea8fdef6525cd8bba90be56eca8b5e806426b2845e0e3cf94c9223fe
mahsan@u22:~$ docker container ls
CONTAINER ID   IMAGE     COMMAND                  CREATED          STATUS          PORTS                                   NAMES
e0887f76ea8f   nginx     "/docker-entrypoint.…"   27 seconds ago   Up 26 seconds   0.0.0.0:8080->80/tcp, :::8080->80/tcp   c2
mahsan@u22:~$ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:de:de:43 brd ff:ff:ff:ff:ff:ff
    inet 192.168.0.171/24 brd 192.168.0.255 scope global enp0s3
       valid_lft forever preferred_lft forever
    inet6 fd00:a84e:3f64:bab2:a00:27ff:fede:de43/64 scope global dynamic mngtmpaddr noprefixroute
       valid_lft 535426sec preferred_lft 401569sec
    inet6 fe80::a00:27ff:fede:de43/64 scope link
       valid_lft forever preferred_lft forever
3: docker0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default
    link/ether 02:42:76:7a:50:3f brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever
    inet6 fe80::42:76ff:fe7a:503f/64 scope link
       valid_lft forever preferred_lft forever
6: br-879407b679a7: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default
    link/ether 02:42:3b:9d:1f:57 brd ff:ff:ff:ff:ff:ff
    inet 192.168.0.1/24 brd 192.168.0.255 scope global br-879407b679a7
       valid_lft forever preferred_lft forever
10: vetha015fd2@if9: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master docker0 state UP group default
    link/ether fe:4f:53:d9:9f:a9 brd ff:ff:ff:ff:ff:ff link-netnsid 0
    inet6 fe80::fc4f:53ff:fed9:9fa9/64 scope link
       valid_lft forever preferred_lft forever
mahsan@u22:~$


6: br-879407b679a7: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default
    link/ether 02:42:3b:9d:1f:57 brd ff:ff:ff:ff:ff:ff
    inet 192.168.0.1/24 brd 192.168.0.255 scope global br-879407b679a7
       valid_lft forever preferred_lft forever
10: vetha015fd2@if9: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master docker0 state UP group default
    link/ether fe:4f:53:d9:9f:a9 brd ff:ff:ff:ff:ff:ff link-netnsid 0
    inet6 fe80::fc4f:53ff:fed9:9fa9/64 scope link
       valid_lft forever preferred_lft forever
mahsan@u22:~$ docker network ls
NETWORK ID     NAME           DRIVER    SCOPE
869a84b727b4   bridge         bridge    local
989a8e1f9a23   host           host      local
5cc787ac26d6   none           null      local
879407b679a7   test-network   bridge    local
mahsan@u22:~$


mahsan@u22:~$ docker run -itd --name test2 --network test-network  nginx
7ddc08b6c672fd034a2e8d2c880bc055f287106d2301e17d1cb57d98737efbc8
mahsan@u22:~$ docker container ls
CONTAINER ID   IMAGE     COMMAND                  CREATED          STATUS          PORTS                                   NAMES
7ddc08b6c672   nginx     "/docker-entrypoint.…"   13 seconds ago   Up 12 seconds   80/tcp                                  test2
e0887f76ea8f   nginx     "/docker-entrypoint.…"   4 minutes ago    Up 4 minutes    0.0.0.0:8080->80/tcp, :::8080->80/tcp   c2
mahsan@u22:~$


mahsan@u22:~$ docker ps -a
CONTAINER ID   IMAGE     COMMAND                  CREATED         STATUS         PORTS                                   NAMES
7ddc08b6c672   nginx     "/docker-entrypoint.…"   3 minutes ago   Up 3 minutes   80/tcp                                  test2
e0887f76ea8f   nginx     "/docker-entrypoint.…"   7 minutes ago   Up 7 minutes   0.0.0.0:8080->80/tcp, :::8080->80/tcp   c2
mahsan@u22:~$ docker container inspect test2 | grep IPA
            "SecondaryIPAddresses": null,
            "IPAddress": "",
                    "IPAMConfig": null,
                    "IPAddress": "192.168.0.2",
mahsan@u22:~$ ping 192.168.0.2
PING 192.168.0.2 (192.168.0.2) 56(84) bytes of data.
From 192.168.0.171 icmp_seq=1 Destination Host Unreachable
From 192.168.0.171 icmp_seq=2 Destination Host Unreachable
From 192.168.0.171 icmp_seq=3 Destination Host Unreachable

 
mahsan@u22:~$ docker exec -it test2 bash
 
root@7ddc08b6c672:/# cat /etc/hosts
127.0.0.1       localhost
::1     localhost ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
192.168.0.2     7ddc08b6c672
root@7ddc08b6c672:/# exit
exit
mahsan@u22:~$

mahsan@u22:~$ docker run -itd nginx
2e6cc1ce3ccaa0b5e340604d11da4c6abcfc7d62e61980676823fede3f95a967
mahsan@u22:~$ docker run -itd nginx
3ab45c9ad6ad25154d7a3bba52f8c0353e785a221d3fd06bcd08407ae3466a03
mahsan@u22:~$ docker run -itd nginx
ca413ca8068ee645f5cb0e6b36609451b71487852ef835a22e617875aed6bfd6
mahsan@u22:~$ docker run -itd nginx
0f17cfdba904923ed9245fc6fc8441cd1c47007f52a59f82694a82bbee25abc8
mahsan@u22:~$ docker container ls
CONTAINER ID   IMAGE     COMMAND                  CREATED          STATUS          PORTS                                   NAMES
0f17cfdba904   nginx     "/docker-entrypoint.…"   2 seconds ago    Up 1 second     80/tcp                                  kind_golick
ca413ca8068e   nginx     "/docker-entrypoint.…"   3 seconds ago    Up 2 seconds    80/tcp                                  quirky_gates
3ab45c9ad6ad   nginx     "/docker-entrypoint.…"   4 seconds ago    Up 3 seconds    80/tcp                                  gallant_babbage
2e6cc1ce3cca   nginx     "/docker-entrypoint.…"   5 seconds ago    Up 5 seconds    80/tcp                                  zealous_grothendieck
7ddc08b6c672   nginx     "/docker-entrypoint.…"   8 minutes ago    Up 8 minutes    80/tcp                                  test2
e0887f76ea8f   nginx     "/docker-entrypoint.…"   12 minutes ago   Up 12 minutes   0.0.0.0:8080->80/tcp, :::8080->80/tcp   c2
mahsan@u22:~$ ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 08:00:27:de:de:43 brd ff:ff:ff:ff:ff:ff
    inet 192.168.0.171/24 brd 192.168.0.255 scope global enp0s3
       valid_lft forever preferred_lft forever
    inet6 fd00:a84e:3f64:bab2:a00:27ff:fede:de43/64 scope global dynamic mngtmpaddr noprefixroute
       valid_lft 535425sec preferred_lft 401568sec
    inet6 fe80::a00:27ff:fede:de43/64 scope link
       valid_lft forever preferred_lft forever
3: docker0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default
    link/ether 02:42:76:7a:50:3f brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever
    inet6 fe80::42:76ff:fe7a:503f/64 scope link
       valid_lft forever preferred_lft forever
6: br-879407b679a7: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default
    link/ether 02:42:3b:9d:1f:57 brd ff:ff:ff:ff:ff:ff
    inet 192.168.0.1/24 brd 192.168.0.255 scope global br-879407b679a7
       valid_lft forever preferred_lft forever
    inet6 fe80::42:3bff:fe9d:1f57/64 scope link
       valid_lft forever preferred_lft forever
10: vetha015fd2@if9: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master docker0 state UP group default
    link/ether fe:4f:53:d9:9f:a9 brd ff:ff:ff:ff:ff:ff link-netnsid 0
    inet6 fe80::fc4f:53ff:fed9:9fa9/64 scope link
       valid_lft forever preferred_lft forever
12: veth2cc1596@if11: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master br-879407b679a7 state UP group default
    link/ether ce:bb:90:07:c8:68 brd ff:ff:ff:ff:ff:ff link-netnsid 1
    inet6 fe80::ccbb:90ff:fe07:c868/64 scope link
       valid_lft forever preferred_lft forever
14: vethecd6eae@if13: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master docker0 state UP group default
    link/ether 4e:c0:4d:32:f3:98 brd ff:ff:ff:ff:ff:ff link-netnsid 2
    inet6 fe80::4cc0:4dff:fe32:f398/64 scope link
       valid_lft forever preferred_lft forever
16: veth9cb53ee@if15: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master docker0 state UP group default
    link/ether 4e:82:26:e1:44:b0 brd ff:ff:ff:ff:ff:ff link-netnsid 3
    inet6 fe80::4c82:26ff:fee1:44b0/64 scope link
       valid_lft forever preferred_lft forever
18: vethc13d22f@if17: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master docker0 state UP group default
    link/ether 2a:f3:a0:9c:b0:a2 brd ff:ff:ff:ff:ff:ff link-netnsid 4
    inet6 fe80::28f3:a0ff:fe9c:b0a2/64 scope link
       valid_lft forever preferred_lft forever
20: veth8b5be84@if19: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue master docker0 state UP group default
    link/ether 4e:4a:63:3d:a4:b4 brd ff:ff:ff:ff:ff:ff link-netnsid 5
    inet6 fe80::4c4a:63ff:fe3d:a4b4/64 scope link
       valid_lft forever preferred_lft forever
mahsan@u22:~$


mahsan@u22:~$ <b>docker rm -f $(docker container ls -a -q)</b>
0f17cfdba904
ca413ca8068e
3ab45c9ad6ad
2e6cc1ce3cca
7ddc08b6c672
e0887f76ea8f


mahsan@u22:~$ docker container ls
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
mahsan@u22:~$


CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
mahsan@u22:~$ <b> docker rmi $(docker image ls -a -q) </b>
Untagged: nginx:latest
Untagged: nginx@sha256:0047b729188a15da49380d9506d65959cce6d40291ccfb4e039f5dc7efd33286
Deleted: sha256:1403e55ab369cd1c8039c34e6b4d47ca40bbde39c371254c7cba14756f472f52
Deleted: sha256:0274f249eda4c376bde7cbe0b719ea3aef10201846d7262f37f7a0fc0b4fcf90
Deleted: sha256:e01fc49cb889c5dd6b11390e9863ba00f886315c5a403ee5955fb5c88d2aa576
Deleted: sha256:b2a367ee540c5d40c704fdece005b422f55f85a61b96a25bd99d6847669958a0
Deleted: sha256:2c1c6d39cbcc4767b0798aacc03f203951057e77c5edebca1fdfbcd4997f2919
Deleted: sha256:d260638126e1d2d3202dec36b67f124624fbcdad3afedd334e7260bf75dad8da
Deleted: sha256:8a70d251b65364698f195f5a0b424e0d67de81307b79afbe662abd797068a069
mahsan@u22:~$ docker images
REPOSITORY   TAG       IMAGE ID   CREATED   SIZE
mahsan@u22:~$


mahsan@u22:~$ docker run -dit --name c1 -p 8081:80 nginx
Unable to find image 'nginx:latest' locally
latest: Pulling from library/nginx
3f4ca61aafcd: Pull complete
50c68654b16f: Pull complete
3ed295c083ec: Pull complete
40b838968eea: Pull complete
88d3ab68332d: Pull complete
5f63362a3fa3: Pull complete
Digest: sha256:0047b729188a15da49380d9506d65959cce6d40291ccfb4e039f5dc7efd33286
Status: Downloaded newer image for nginx:latest
b3c31d72773232c8368778f4696c9f9c4dbb302534e543851214c16623e3b438
mahsan@u22:~$ docker network ls
NETWORK ID     NAME           DRIVER    SCOPE
869a84b727b4   bridge         bridge    local
989a8e1f9a23   host           host      local
5cc787ac26d6   none           null      local
879407b679a7   test-network   bridge    local
mahsan@u22:~$ docker run -dit --name c2 --network test-network -p 8082:80 nginx
29727697a961dacc8602c7b98474e3e822a2d1d6f8e5726204e914770619e248
mahsan@u22:~$ docker container ls
CONTAINER ID   IMAGE     COMMAND                  CREATED              STATUS              PORTS                                   NAMES
29727697a961   nginx     "/docker-entrypoint.…"   8 seconds ago        Up 7 seconds        0.0.0.0:8082->80/tcp, :::8082->80/tcp   c2
b3c31d727732   nginx     "/docker-entrypoint.…"   About a minute ago   Up About a minute   0.0.0.0:8081->80/tcp, :::8081->80/tcp   c1
mahsan@u22:~$


mahsan@u22:~$ docker container ls
CONTAINER ID   IMAGE     COMMAND                  CREATED              STATUS              PORTS                                   NAMES
29727697a961   nginx     "/docker-entrypoint.…"   8 seconds ago        Up 7 seconds        0.0.0.0:8082->80/tcp, :::8082->80/tcp   c2
b3c31d727732   nginx     "/docker-entrypoint.…"   About a minute ago   Up About a minute   0.0.0.0:8081->80/tcp, :::8081->80/tcp   c1
mahsan@u22:~$ docker container inspect c2 | grep -i IPa
            "SecondaryIPAddresses": null,
            "IPAddress": "",
                    "IPAMConfig": null,
                    "IPAddress": "192.168.0.2",
mahsan@u22:~$ docker container inspect c1 | grep -i IPa
            "SecondaryIPAddresses": null,
            "IPAddress": "172.17.0.2",
                    "IPAMConfig": null,
                    "IPAddress": "172.17.0.2",
mahsan@u22:~$

mahsan@u22:~$ docker container ls
CONTAINER ID   IMAGE     COMMAND                  CREATED         STATUS         PORTS                                   NAMES
29727697a961   nginx     "/docker-entrypoint.…"   6 minutes ago   Up 6 minutes   0.0.0.0:8082->80/tcp, :::8082->80/tcp   c2
b3c31d727732   nginx     "/docker-entrypoint.…"   7 minutes ago   Up 7 minutes   0.0.0.0:8081->80/tcp, :::8081->80/tcp   c1
mahsan@u22:~$ docker container inspect c1 | grep -i IPA
            "SecondaryIPAddresses": null,
            "IPAddress": "172.17.0.2",
                    "IPAMConfig": null,
                    "IPAddress": "172.17.0.2",
mahsan@u22:~$ docker container inspect c2 | grep -i IPA
            "SecondaryIPAddresses": null,
            "IPAddress": "",
                    "IPAMConfig": null,
                    "IPAddress": "192.168.0.2",


mahsan@u22:~$ docker network  connect test-network c2
Error response from daemon: endpoint with name c2 already exists in network test-network
mahsan@u22:~$ docker network  connect test-network c1
mahsan@u22:~$

"SandboxKey": "/var/run/docker/netns/1701926b9978",
            "SecondaryIPAddresses": null,
            "SecondaryIPv6Addresses": null,
            "EndpointID": "7a398dbc1bbdf0474bad63df0df5539945a819440b23fb8492a4ae248c7780f4",
            "Gateway": "172.17.0.1",
            "GlobalIPv6Address": "",
            "GlobalIPv6PrefixLen": 0,
            "IPAddress": "172.17.0.2",
            "IPPrefixLen": 16,
            "IPv6Gateway": "",
            "MacAddress": "02:42:ac:11:00:02",
            "Networks": {
                "bridge": {
                    "IPAMConfig": null,
                    "Links": null,
                    "Aliases": null,
                    "NetworkID": "869a84b727b4df5cb03c33daa79ce63fb19112a88876465c1afe0160db0ec8ec",
                    "EndpointID": "7a398dbc1bbdf0474bad63df0df5539945a819440b23fb8492a4ae248c7780f4",
                    "Gateway": "172.17.0.1",
                    "IPAddress": "172.17.0.2",
                    "IPPrefixLen": 16,
                    "IPv6Gateway": "",
                    "GlobalIPv6Address": "",
                    "GlobalIPv6PrefixLen": 0,
                    "MacAddress": "02:42:ac:11:00:02",
                    "DriverOpts": null
                },
                "test-network": {
                    "IPAMConfig": {},
                    "Links": null,
                    "Aliases": [
                        "b3c31d727732"
                    ],
                    "NetworkID": "879407b679a7b365ca37a03836b4e1927ec5a820de7c32cb6fb3e9ef62b211c2",
                    "EndpointID": "1ae3bf736b7e1657bd3ff130e9b099f0698d2023d44dd14f58fa412188c4590b",
                    "Gateway": "192.168.0.1",
                    "IPAddress": "192.168.0.3",
                    "IPPrefixLen": 24,
                    "IPv6Gateway": "",
                    "GlobalIPv6Address": "",
                    "GlobalIPv6PrefixLen": 0,
                    "MacAddress": "02:42:c0:a8:00:03",
                    "DriverOpts": {}
                }
            }
        }
    }
]
mahsan@u22:~$

mahsan@u22:~$ docker exec -it c1 bash
root@b3c31d727732:/# cat /etc/hosts
127.0.0.1       localhost
::1     localhost ip6-localhost ip6-loopback
fe00::0 ip6-localnet
ff00::0 ip6-mcastprefix
ff02::1 ip6-allnodes
ff02::2 ip6-allrouters
172.17.0.2      b3c31d727732
192.168.0.3     b3c31d727732
root@b3c31d727732:/# ping b3c31d727732
PING b3c31d727732 (172.17.0.2) 56(84) bytes of data.
64 bytes from b3c31d727732 (172.17.0.2): icmp_seq=1 ttl=64 time=0.025 ms
64 bytes from b3c31d727732 (172.17.0.2): icmp_seq=2 ttl=64 time=0.079 ms
^C
--- b3c31d727732 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1002ms
rtt min/avg/max/mdev = 0.025/0.052/0.079/0.027 ms
root@b3c31d727732:/# ping b3c31d727732
PING b3c31d727732 (172.17.0.2) 56(84) bytes of data.
64 bytes from b3c31d727732 (172.17.0.2): icmp_seq=1 ttl=64 time=0.023 ms
64 bytes from b3c31d727732 (172.17.0.2): icmp_seq=2 ttl=64 time=0.036 ms
^C
--- b3c31d727732 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1014ms
rtt min/avg/max/mdev = 0.023/0.029/0.036/0.006 ms
root@b3c31d727732:/# exit
exit
mahsan@u22:~$

mahsan@u22:~$ docker rm -f $(docker container ls -a -q)
29727697a961
b3c31d727732
mahsan@u22:~$ docker network rm test-network
test-network
mahsan@u22:~$ docker network ls
NETWORK ID     NAME      DRIVER    SCOPE
869a84b727b4   bridge    bridge    local
989a8e1f9a23   host      host      local
5cc787ac26d6   none      null      local
mahsan@u22:~$


</pre>

