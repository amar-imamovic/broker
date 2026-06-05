# Hack The Box - Easy - Broker

## Which open TCP port is running the ActiveMQ service?

- Answer: 61616

## What is the version of the ActiveMQ service running on the box?

- Answer: 5.15.15

## What is the 2023 CVE-ID for a remote code execution vulnerability in the ActiveMQ version running on Broker?

- Answer: CVE-2023-46604

## What user is the ActiveMQ service running as on Broker?

- Answer: activemq

- Repository: git clone https://github.com/STK-Security/CVE-2023-46604-ActiveMQ-RCE-Python

Get the shell :)

## Submit the flag located in the activemq user's home directory.

- Answer: d82bd9e0b5c02c063f5c1292d0f782b7

## What is the full path of the binary that the activemq user can run as any other user with sudo?

- Answer: /usr/sbin/nginx

## Which nginx directive can be used to define allowed WebDAV methods?

- Answer: dav_methods

## Which HTTP method is used to write files via the WebDAV protocol?

- Answer: put

## Which flag is used to set a custom nginx configuration by specifying a file?

- Answer: -c

## Submit the flag located in the root user's home directory.

Get the config from the repo "nginx-malicious-config.txt"

- Command ( TARGET ): sudo nginx -c ~/nginx-malicious-config.txt

Go to web browser http://TARGET:1337

- Answer: a005e0df3ea703b8b1b406dbff36b6ea
