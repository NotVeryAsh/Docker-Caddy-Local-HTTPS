This project allows you to access localhost via HTTPS through Docker, Caddy and PHP FPM.

Caddy supports HTTP/3 with the QUIC protocol by default, and so some of your network requests will use these protocols.

Feel free to copy this project into your own PHP project- it is compatible with major frameworks like `Laravel` as well as custom projects.

## Setup

To build the docker containers, you may run:

```bash
docker-compose up 
```

OR 

```bash
docker compose up 
```

depending on your system.

## Trusting Certificates

Caddy will automatically generate self-signed certificates `in caddy/data/caddy/pki/authorities/local`

You will need to `install` these certificates in order for local HTTPS to work. Here's how to:

### Windows

1. Locate these certificates in the `File Explorer`.
2. `Double-click` the intermediate.crt and `root.crt` certificates
3. Click `Install Certificate` > `Current User` > `Place all certificates in the following store` > `Browse`
4. For the `intermediate.crt` certificate, click `Intermediate Certification Authorities` > `OK`
5. For the `root.crt` certificate, click `Trusted Root Certification Authorities` > `Yes` / `OK`
6. Click `Next` > `Finish`

### Mac

1. Open `Keychain Access` in `Applications` > `Utilities`
2. Drag and drop the certificate file into `Keychain Access`, or go to `File` > `Import Items`
3. Double-click the imported certificates
4. Expand the `Trust` section
5. Set `When using this certificate` to `Always Trust`
6. Close the window and enter your admin password when prompted

### Ubuntu

1. Run `sudo cp caddy/data/caddy/pki/authorities/local/intermediate.crt /usr/local/share/ca-certificates/`
2. Run `sudo cp caddy/data/caddy/pki/authorities/local/root.crt /usr/local/share/ca-certificates/`
3. Run `sudo update-ca-certificates`

### Finalization

After a few seconds you should now be able to access https://localhost/index.php with no privacy errors. If not, try in an incognito browser.