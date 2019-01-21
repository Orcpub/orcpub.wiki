## Requirements
Requires Microsoft Windows 10 Professional or Enterprise 64-bit. (Hyper-V Support **IS** required)

Install git with defaults. https://git-scm.com/downloads

Install Docker with defaults. (reboot is required) https://www.docker.com/get-started

Install Java SE Development Kit 8uxx from https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
Take the defaults.

Install Notepad++ https://notepad-plus-plus.org/download/ (optional but a good editor)

Install Cygwin https://www.cygwin.com/setup-x86_64.exe

Install to c:\cygwin\ and save the repository to c:\cygwin\

Next add c:\cygwin\bin\ to your path.

## Pre install checks

Check to see you have Java installed properly.

Open a cmd prompt (start -> cmd)  Type:

````
java -version
````

The output should be:

````
C:\Users\john>java -version
java version "1.8.0_201"
Java(TM) SE Runtime Environment (build 1.8.0_201-b09)
Java HotSpot(TM) 64-Bit Server VM (build 25.201-b09, mixed mode)
````

If it errors, add C:\Program Files\Java\jdk1.8.0_201\bin to your path where jdk1.8.0_201 is your version of Java installed to your path.

Check to see if you have OpenSSL installed (Part of Cygwin)

In the same cmd prompt type:
````
openssl
````

The output should look like

````
C:\Users\john>openssl
OpenSSL>
````
(CNTRL+C to exit)

## Install OrcPub

Open a cmd prompt (start -> cmd)

````
mkdir c:\orcpub
cd c:\orcpub
git clone https://github.com/Orcpub/orcpub.git
````

This will copy the orcpub from Github down to your orcpub dir
Now edit docker-compose.yaml with notepad++ and change settings:

Change:

````
EMAIL_SERVER_URL: ''  
EMAIL_ACCESS_KEY: ''  
EMAIL_SECRET_KEY: ''  
EMAIL_SERVER_PORT: 587  
# Email address to send errors to  
EMAIL_ERRORS_TO: ''
````

To your email server.  In this example we will use gmail to send our emails. (Do not use this enter your own)

````
EMAIL_SERVER_URL: 'smtp.gmail.com'  
EMAIL_ACCESS_KEY: '<your full gmail@gmail.com>'  
EMAIL_SECRET_KEY: '<yourpassword>'  
EMAIL_SERVER_PORT: 587  
# Email address to send errors to  
EMAIL_ERRORS_TO: '<email address to end errors to>  - or just leave blank'
````
Generate Certificates:

Open a cmd prompt (if you closed it) (start -> cmd)

````
cd c:\orcpub\orcpub\deploy\
snakeoil.bat
````

You should see the output

````
C:\orcpub\orcpub\deploy>snakeoil.bat

C:\orcpub\orcpub\deploy>openssl req -subj "/C=PL/ST=Warsaw/L=Warsaw/O=Orcpub Web/OU=Orcpub/CN=*/" -x509 -nodes -days 365 -newkey rsa:2048 -keyout "snakeoil.key" -out "snakeoil.crt"
Generating a 2048 bit RSA private key
....+++++
...............................................................................+++++
unable to write 'random state'
writing new private key to 'snakeoil.key'
-----
````
(or replace the ones under deploy with your real ones, file names can be found in the deploy/nginx.conf)

Start the docker:

````
cd c:\orcpub\orcpub\
docker-compose up --build
````

At this point you will see a lot of text scrolling by, if successful it will end with:

````
[main] INFO org.eclipse.jetty.server.ServerConnector - Started ServerConnector@1082883b{HTTP/1.1,[http/1.1, h2c, h2c-17, h2c-16, h2c-15, h2c-14]}{0.0.0.0}
[main] INFO org.eclipse.jetty.server.Server - Started @12505ms
````

Hit your ip address in your browser https://localhost or http://localhost and you should get the orcpub page.
