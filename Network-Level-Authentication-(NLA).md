# Network Level Authentication

Network Level Authentication is a technology used in RDP that requires a user to authenticate themselves before a session is established with the server. It also provides mechanism to ensure the integrity of the remote server to prevent providing credentials to an un-trusted remote host. This is done using a Security Support Provider CredSSP.

CredSSP is used in combination with NTLM, Kerberos or Smartcard. rdesktop does implement Kerberos and Smartcard parts but lacks support for NTLM (see issue [#72](https://github.com/rdesktop/rdesktop/issues/72)).

This means that if a client wants to connect using NLA, which is server side required by default, one needs to install and configure Kerberos on the client side. A client that wants to use Kerberos needs to have network access to the domain controller (Active directory) server which runs the Kerberos Domain Controller service or configured slave KDC.

Install the Kerberos client that provides the tools `kinit` and `klist` for you distribution, on RHEL-based distributions this package is named `krb5-workstation`. Then you need to configure the client to work against your Windows domain. Here follows an example configuration of the Kerberos client (/etc/krb5.conf) for a Windows domain `lab.example.com`:

```
[libdefaults]
default_realm = LAB.EXAMPLE.COM

[realms]
LAB.EXAMPLE.COM = {
  kdc = ad.lab.example.com
  admin_server = ad.lab.example.com
}

[domain_realm]
.lab.example.com = LAB.EXAMPLE.COM
lab.example.com = LAB.EXAMPLE.COM
```

To verify that you have succeeded to configure the Kerberos client, run the command `kinit <username>@LAB.EXAMPLE.COM` to request a Kerberos ticket granting ticket (TGT) for the user of your choice. You will be prompted for a password for chosen user in the Windows domain and when authenticated your ticket cache is updated with a TGT.

Verify that you got a Kerberos TGT using the command `klist` which would show you something like:

```
Ticket cache: KEYRING:persistent:1234:1234
Default principal: myuser@LAB.EXAMPLE.COM

Valid starting       Expires              Service principal
03/26/2018 16:36:01  03/27/2018 02:36:01  krbtgt/LAB.EXAMPLE.COM@LAB.EXAMPLE.COM
	renew until 04/02/2018 11:37:49
```

Now when you connect to your server using the same username as you own a Kerberos TGT for, you will succeed with NLA connection. Upon the connection your TGT will be used to request a service ticket which is used to verify the integrity of the remote server. Use the command `klist`and you will see that it has been populated with another ticket for the service 'TERMSRV'.

```
Ticket cache: KEYRING:persistent:1234:1234
Default principal: myuser@LAB.EXAMPLE.COM

Valid starting       Expires              Service principal
03/26/2018 16:47:08  03/27/2018 02:36:01  TERMSRV/rds11.lab.example.com@LAB.EXAMPLE.COM
	renew until 04/02/2018 11:37:49
03/26/2018 16:36:01  03/27/2018 02:36:01  krbtgt/LAB.EXAMPLE.COM@LAB.EXAMPLE.COM
	renew until 04/02/2018 11:37:49

```

Note that the above is a minimalistic approach for fulfilling requirements for NLA. This will require you to populate your Kerberos ticket cache with a TGT every time it expires or once you logged on. If your workstation is configured to authenticate against the Windows domain controller using for example the `realmd` tool, a Kerberos TGT would automatically be requested when you log into your workstation and everything would just work as expected.