Welcome to the lactdprofile.sh wiki!

# Packet sniffing lactd
To see the communication between lact-gui and lactd use socat.

1.  ## Check lactd is running.
```
    systemctl status lactd
```
2.  ## Move the socket.
```
    sudo mv /run/lactd.sock /run/lactd.sock.original
```
3. ## To step into the middle start this command in a terminal.
```
    sudo socat -t100 -x -v UNIX-LISTEN:/run/lactd.sock,mode=777,reuseaddr,fork UNIX-CONNECT:/run/lactd.sock.original
```
4. ## Start the lact-gui or send some packets to lact in another terminal.
```
    echo '{"command":"list_devices"}' | ncat -U /run/lactd.sock
```    
You should see the communication between lactd and lact-gui in the "socat" terminal from step 3

5. ## Press [ctrl]+[c] on the "socat" terminal or close lact-gui


6. ## Move the socket back
```
     sudo mv /run/lactd.sock.original /run/lactd.sock
```

# Using the shell

## In its simplest form
```
echo '{"command":"list_devices"}' | ncat -U /run/lactd.sock
```
should return something similar to this.
> {"status":"ok","data":[{"id":"1002:731F-1DA2:E409-0000:28:00.0","name":"Navi 10 [Radeon RX 5600 OEM/5600 XT / 5700/5700 XT]"}]}

## More complex commands take the form of name:value pairs such as.
```
{"command":"set_power_profile_mode","args":{"id":"1002:731F-1DA2:E409-0000:28:00.0","index":"6","custom_heuristics":[[0,5,4,1800,4,800,3932160,-65536,0],[0,5,1,850,4,800,1310720,-6553,0],[0,5,4,850,4,800,327680,-65536,0]]}}
```
## Null true false
values of null | true | false return an error if quoted.

## Some other useful commands are as follows. 
$LACTD_PROFILE is the name of your lact-gui profile that you have created.

`echo '{"command":"list_profiles","args":{"include_state":true}}' | ncat -U /run/lactd.sock`

`echo '{"command":"set_profile","args":{"name":"'"$LACTD_PROFILE"'"}}' | ncat -U /run/lactd.sock`

`echo '{"command":"set_profile","args":{"name":null}}' | ncat -U /run/lactd.sock`
### GPU $ID
```
ID=$( echo '{"command": "list_devices" }' | ncat -U /run/lactd.sock | cut -d , -f 2 | cut -d \" -f 6 )`
echo '{"command":"set_power_profile_mode","args":{"id":"'"$ID"'","index":null,"custom_heuristics":[]}}' | ncat -U /run/lactd.sock
```
### Confirm pending config
Commands that write to the hardware tend to need a **confirm_pending_config** within a short timeout to take effect.
```
echo '{"command": "confirm_pending_config","args":{"command": "confirm"}}' | ncat -U /run/lactd.sock
```

# Using lactd function

The lactd function in lactd_profile.sh takes parameters in the form of command name1 value1 name2 value2 .....
which are easily scripted by passing variables. 
```
ID=$( echo '{"command": "list_devices" }' | ncat -U /run/lactd.sock | cut -d , -f 2 | cut -d \" -f 6 )
GFXCLK=0,5,4,1800,4,800,3932160,-65536,0
SOCCLK=0,5,1,850,4,800,1310720,-6553,0
MEMCLK=0,5,4,850,4,800,327680,-65536,0
INDEX=6

lactd set_power_profile_mode id "$ID" index "$INDEX" custom_heuristics '[['$GFXCLK'],['$SOCCLK'],['$MEMCLK']]'
lactd confirm_pending_config command confirm
```
## Other examples
```
lactd system_info
lactd list_profiles include_state true
lactd get_power_states id "$ID"
lactd set_power_profile_mode id "$ID" index 0
lactd confirm_pending_config command confirm
lactd set_profile name null auto_switch false
```