AntsDB can be either configured as a secured service or unsecured service. The unsecured service is suitable for personal development environment where simplicity overweights security. It is the default mode. In a production environment, it is recommended to have security enabled. 

### Kerberos Authentication

AntsDB inherits the security model from Hadoop. It uses Kerberos protocol and the same Authentication Server as configured in the Hadoop cluster. To enable security, the following settings must be set in the configuration file

`kerberos.enable: true`

`krb_realm: name of the Kerberos realm`

`krb_kdc: name of the Kerberos KDC`

`krb_jaas: location of the Java JAAS configuration file`

### SSL 

AntsDB also supports encryption as part of the MySQL network protocol. The following settings must be set in order to enable SSL encryption

`ssl.key_file: location of the SSL key file`