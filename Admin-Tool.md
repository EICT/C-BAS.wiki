## Introduction
In order to facilitate administrative tasks for C-BAS, a Java based application has been developed. This standalone application (named C-BAS Admin Tool) offers a way to manage C-BAS members, slices and projects. In addition, it future release would include a tool to allow browsing through C-BAS event logs.

## Installation
This is a self contained application that does not require any package installation except Jave Runtime Environment. The source code is available under `javaadmintool` folder in the C-BAS repository. In addition, a compiled binary (jar file) can be found at `javaadmintool/bin/admintool.jar`

## Run
* Please make sure that C-BAS is running
* Run following commands to run the application
```
cd <path_to_cbas>
java -jar javaadmintool/bin/admintool.jar
```
* A startup screen will ask for the following parameters
    * C-BAS Host Name / IP Address: Address pointer to the C-BAS running host. Default value is localhost.
    * C-BAS Host Port: TCP port where C-BAS is listening for connections. Default value is set to 8008.
    * Root Member Certificate: This certificate gets generated during C-BAS installation/configuration and usually located at `<path_to_cbas>/admin/root-cert.pem`
    * Root Member Certificate Key: Generated along with above certificate, can be found at `<path_to_cbas>/admin/root-key.pem`
* Press *Connect* button.
* If connected with C-BAS, the application should display tabs to manage Members, Projects, and Slices. **NOTE:** You may see some example data inserted by C-BAS tests.