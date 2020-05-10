# Rules
* nginx server will post the team names and names of their members, as well as current score for the team
* Teams will have 3 servers
    * teamX-nfs1: insecure nfs
    * teamX-nfs2: secure nfs
    * teamX-kdc: kerberos kdc
* Each server needs at least two users: root and first name of one of your team members
* User passwords need to be a combination of words and no more than 10 characters

# Knowledge to gather
* Ip addresses of servers
* Function of servers (nfs insecure, nfs secure, or kdc)
* Usernames on servers
* Passwords on servers

