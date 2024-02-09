Accessing a MySQL server from a local container, is technically still a remote connection.  The perspective of the application accessing the database, and the MySQL server-service itself, both consider the connection remote.

This requires configuring both sides to address the connection as such.
The PHP mysqli_connect() function must specify the correct DB_HOST address.
```
$MyXs= array(
 '172.18.0.1',    // 'DB_HOST' 
 'myUser',        // 'DB_USER' 
 'thisPassWord',  // 'DB_PASS' 
 'my_data'        // 'DB_NAME' 
);
$mysqli = new mysqli($MyXs);
```

The order of this array matters. 
```
$mysqli = new mysqli("DB_HOST","DB_USER","DB_PASS","DB_NAME");
```


The MySQL user account must be created allowing connections from the remote address.

Security best practice reduces possible originating connections.  Defining the source of the connection when creating users and granting access is the preferred method.
With static server addressing its a no brainer.
Application server(10.18.5.23) will be connecting to the remote MySQL server.
```
CREATE USER 'myUser'@'10.18.5.23' IDENTIFIED BY 'thisPassWord';
``` 
Determining the MySQL server address is usually pretty straight forward. In some situations as with DHCP, control or knowledge may be limited.
Luckily MySQL account creation provides a few options.  Which is good as there are a few considerations.
To allow myUser from any address.  
```
CREATE USER 'myUser'@'%' IDENTIFIED BY 'thisPassWord';
```
To allow myUser from any host on the subnet 172.16.0.0/16.
```
CREATE USER 'myUser'@'172.16.%' IDENTIFIED BY 'thisPassWord';
CREATE USER 'myUser'@'172.16.0.0/255.255.0.0' IDENTIFIED BY 'thisPassWord';
```
NOTE: This access is intended only for this one application. Any monitoring, reporting and backup processes, external to this application should have different access credentials. Depending on your compliance regulations, it may be necessary to include new user account creation in MySQL each time a new container, instance, etc. spins up.

It is best when you can define the subnet to be used or even the address.  Not as useful with HA and Load balanced configurations. 
```
networks:
  phpAppNet:
      driver: bridge
      ipam:
          driver: default
          config:
              - subnet: "172.16.0.0/16"
                gateway: "172.16.0.1"
```