## How to connect Docker UI using docker-machine on Windows.

Warning: WIP 

Docker-machine runs the default Docker with TLS enabled. We need to install the certificates used by Docker in Chrome to be able to connect to the Docker Remote API. 

 * Use ```docker-machine config default``` to find out where is the certificate we need to import in Chrome and the url to connect. In the screenshop below the connection url is ```https://192.168.99.100:2376``` and the certificates are located in ```C:\\Users\\borre\\.docker\\machine\\machines\\default```

![](https://raw.githubusercontent.com/felixgborrego/docker-ui-chrome-app/master/docs/windows/0_windows_docker_config.png)

If you try this url you will see an authentication error.

 * Before installing, we need to packege the certificate as ```.pfx```, we can use for that openssl:

```
    cd C:\\Users\\borre\\.docker\\machine\\machines\\default
    cat cert.pem ca.pem >> clientcertchain.pem
    openssl pkcs12 -inkey key.pem -in clientcertchain.pem -export -out import.pfx
```

 * To install the certificate go to Chrome Settings/Show Advanced Settings/Manage Certificates:

   * Import the Docker CA as a "Trusted Root Certification Authorities"

![](https://raw.githubusercontent.com/felixgborrego/docker-ui-chrome-app/master/docs/windows/2_windows_manager_install_ca.png)

   * Import the ```import.pfx``` as a Personal certificate.

![](https://raw.githubusercontent.com/felixgborrego/docker-ui-chrome-app/master/docs/windows/2_windows_manager_install_pfx.png)

After installing, we need to restart Chrome. Now you should be able to connect to your docker remote api, try:
```https://192.168.99.100:2376/_ping``` 
 
## How to connect Docker UI using Boot2Docker on Windows 

The easiest way to connect to Docker Remote API is by disabling TLS.
To do so, you need to:

* Log into the boot2docker virtual machine:

```boot2docker ssh```

* Add ```export DOCKER_TLS=no``` to the file ```/var/lib/boot2docker/profile``` (may not exist)

```echo "export DOCKER_TLS=no" | sudo tee /var/lib/boot2docker/profile```

* Restart boot2docker

 ```
boot2docker down
boot2docker up
```

* Open your browser and verify you can connect to http://192.168.59.103:2375/_ping 
Try to reconnect!

More info about how to disable TLS:
https://github.com/boot2docker/boot2docker/blob/master/README.md#tls-support