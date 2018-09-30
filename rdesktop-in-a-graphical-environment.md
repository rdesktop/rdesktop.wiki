**rdesktop** is a terminal program which creates an X11 window to/for a graphical remote session. rdesktop does not provide a graphical user interface, see issue [#140](https://github.com/rdesktop/rdesktop/issues/140), which introduces a few restrictions when using rdesktop in a graphical desktop environment. To control rdesktop it uses command line arguments and text prompts where you as user provides servername, authentication credentials and other various options.

A work around for issue [#140](https://github.com/rdesktop/rdesktop/issues/140) is to create a wrapper script for the rdesktop binary that provides the needed graphical input fields for example; username  and password, that is then captured and used for the launch of rdesktop.

Here follows two examples, the first example uses the currently logged on user and shows a dialog prompt for password to be used for authentication against remote server. The first example requires that `gnome-ssh-askpass` is installed, which is part of ssh client installation

/usr/local/bin/rdesktop-askpass.sh
```
#!/bin/bash
/usr/libexec/openssh/gnome-ssh-askpass "RDP Remote password" | rdesktop -p - @?
```

Example usage where current logged on user is used for authentication in specified domain:
```
# rdesktop-askpass.sh -d MYDOMAIN rds_server.local
```

The second example, is a script which shows a dialog in which you enter username and password used for authentication against the remote server. It requires the zenity binary for showing a graphical dialog.

/usr/local/bin/rdesktop-auth.sh
```
#!/bin/bash -x
zenity_bin=$(which zenity)
rdesktop_bin=$(which rdesktop)
if [ ! -x "${zenity_bin}" ] || [ ! -x "${rdesktop_bin}" ]; then
    echo "Couldn't find required 'rdesktop' or 'zenity' binary."
    exit
fi

dialog_result=(`${zenity_bin} --forms --add-entry=username --add-password=password \
                              --title="Connect to RDS" --ok-label="&Connect" \
                              --text="Login as" --separator " "`)

echo ${dialog_result[1]} | ${rdesktop_bin} -u ${dialog_result[0]} -p - $@
```

Use it like this:
```
# rdesktop-auth.sh -d MYDOMAIN rds_server.local
```