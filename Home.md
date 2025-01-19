Welcome to the lactdprofile.sh wiki!

# Contents

* ## Packet sniffing lactd
To see the communication between lact-gui and lactd use socat.

1.  ### Check lactd is running.

    `systemctl status lactd`


2.  ### Move the socket.

    `sudo mv /run/lactd.sock /run/lactd.sock.original`


3. ### To step into the middle start this command in a terminal.

    `sudo socat -t100 -x -v UNIX-LISTEN:/run/lactd.sock,mode=777,reuseaddr,fork UNIX-CONNECT:/run/lactd.sock.original`


4. ### Start the lact-gui or send some packets to lact in another terminal.

    `echo '{"command":"list_devices"}' | ncat -U /run/lactd.sock`
    
    You should see the communication between lactd and lact-gui in the "socat" terminal from step 3


5. ### Press [ctrl]+[c] on the "socat" terminal or close lact-gui


6. ### Move the socket back

     `sudo mv /run/lactd.sock.original /run/lactd.sock`


* ## Using the shell
* ## Using lactd function
