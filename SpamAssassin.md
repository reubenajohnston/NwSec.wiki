# Installation
1. Install spamassassin using: `$ sudo apt-get install spamassassin spamc`
1. Configure spamassassin
1. Configure postfix to use spamassassin as a filter by adding the following lines to `/etc/postfix/master.cf`
    ```
    # ==========================================================================
    # service type  private unpriv  chroot  wakeup  maxproc command + args
    #               (yes)   (yes)   (no)    (never) (100)
    # ==========================================================================
    spamassassin unix -     n       n       -       -       pipe
        user=spamd argv=/usr/bin/spamc -f -e  
        /usr/sbin/sendmail -oi -f ${sender} ${recipient} 
    ``` 
1. Enable spamassassin using: `$ sudo systemctl enable spamassassin`
1. Reload the new configurations using: `$ sudo systemctl daemon-reload`
1. Restart postfix using: `$ sudo systemctl restart postfix`
1. Start spamassassin using: `$ sudo systemctl start spamassassin`

# References
* https://www.binarytides.com/install-spamassassin-with-postfix-dovecot/

