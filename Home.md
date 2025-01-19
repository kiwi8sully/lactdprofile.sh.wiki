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

In its simplest form

`echo '{"command":"list_devices"}' | ncat -U /run/lactd.sock`

should return something similar to this.
> {"status":"ok","data":[{"id":"1002:731F-1DA2:E409-0000:28:00.0","name":"Navi 10 [Radeon RX 5600 OEM/5600 XT / 5700/5700 XT]"}]}

Some other useful commands are as follows. ( $LACTD_PROFILE is the name of your lact-gui profile that you have created. )

`echo '{"command":"list_profiles"}' | ncat -U /run/lactd.sock`

`echo '{"command":"set_profile","args":{"name":"'"$LACTD_PROFILE"'"}}' | ncat -U /run/lactd.sock`

Where

`ID=$( echo '{"command": "list_devices" }' | ncat -U /run/lactd.sock | cut -d , -f 2 | cut -d \" -f 6 )`

`echo '{"command":"set_power_profile_mode","args":{"id":"'"$ID"'","index":null,"custom_heuristics":[]}}' | ncat -U /run/lactd.sock`

Commands that write to the hardware tend to need a confirm_pending_config within a timeout to take effect.

`echo '{"command": "confirm_pending_config","args":{"command": "confirm"}}' | ncat -U /run/lactd.sock`

* ## Using lactd function
