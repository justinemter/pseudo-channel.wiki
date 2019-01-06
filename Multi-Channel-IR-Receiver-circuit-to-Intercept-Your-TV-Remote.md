## Introduction

There are multiple ways to accomplish the task of setting up a remote to interface with your **controller** device. One method is by using a USB remote and another method is to use an IR receiver circuit and your current TV remote. In this particular setup, I will discuss that latter. 

## Setting up the IR Receiver & Your Raspberry Pi

The best way to accomplish this, and the how-to I personally used to get this working for my own setup, is by following this tutorial:

http://ozzmaker.com/how-to-control-the-gpio-on-a-raspberry-pi-with-an-ir-remote/

...everything works great as long as you spend some time following their tutorial exactly. 

## Altering the "ozzmaker.com" tutorial C code (using a Raspberry Pi as the PseudoChannel controller).

Very little needs to be done to get the most basic usage working. Toward the end of the above tutorial, you finally create an `example.c` file that is the executable used to trigger LED's to turn on with your TV remote buttons. Rather than calling my file `example.c` as it is in the tut, I chose to call it `pseudo-remote.c` and added some minor changes to make it work with my application. Here I am mapping the "play", "stop", "channel up", "channel down", "1-9" buttons on my TV remote to trigger the corresponding bash scripts for multi-channel functionality.

```C
#include <wiringPi.h>
#include <errno.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <lirc/lirc_client.h>
#include <time.h>
 
int main(int argc, char *argv[])
{
        struct lirc_config *config;
 
        //Timer for our buttons
        int buttonTimer = millis();
 
        char *code;
        char *c;
 
        //Initiate WiringPi and set WiringPi pins 4, 5 & 6 (GPIO 23, 24 & 25) to output. These are the pins the LEDs are connected to.
        if (wiringPiSetup () == -1)
            exit (1) ;
 
        //Initiate LIRC. Exit on failure
        if(lirc_init("lirc",1)==-1)
                exit(EXIT_FAILURE);
 
        //Read the default LIRC config at /etc/lirc/lircd.conf  This is the config for your remote.
        if(lirc_readconfig(NULL,&config,NULL)==0)
        {
                //Do stuff while LIRC socket is open  0=open  -1=closed.
                while(lirc_nextcode(&code)==0)
                {
                        //If code = NULL, meaning nothing was returned from LIRC socket,
                        //then skip lines below and start while loop again.
                        if(code==NULL) continue;{
                                //Make sure there is a 400ms gap before detecting button presses.
                                if (millis() - buttonTimer  > 400){
                                        if(strstr (code,"KEY_CHANNELUP")){
                                                printf("MATCH on KEY_CHANNELUP\n");
                                                system("cd /home/pi/channels && ./channelup.sh");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_CHANNELDOWN")){
                                                printf("MATCH on KEY_CHANNELDOWN\n");
                                                system("cd /home/pi/channels && ./channeldown.sh");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_STOP")){
                                                printf("MATCH on KEY_STOP\n");
                                                system("cd /home/pi/channels && ./stop-all-channels.sh");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_PLAY")){
                                                printf("MATCH on KEY_PLAY\n");
                                                system("cd /home/pi/channels && ./manual.sh 01");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_1")){
                                                printf("MATCH on KEY_1\n");
                                                system("cd /home/pi/channels && ./manual.sh 01");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_2")){
                                                printf("MATCH on KEY_2\n");
                                                system("cd /home/pi/channels && ./manual.sh 02");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_3")){
                                                printf("MATCH on KEY_3\n");
                                                system("cd /home/pi/channels && ./manual.sh 03");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_4")){
                                                printf("MATCH on KEY_4\n");
                                                system("cd /home/pi/channels && ./manual.sh 04");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_5")){
                                                printf("MATCH on KEY_5\n");
                                                system("cd /home/pi/channels && ./manual.sh 05");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_6")){
                                                printf("MATCH on KEY_6\n");
                                                system("cd /home/pi/channels && ./manual.sh 06");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_7")){
                                                printf("MATCH on KEY_7\n");
                                                system("cd /home/pi/channels && ./manual.sh 07");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_8")){
                                                printf("MATCH on KEY_8\n");
                                                system("cd /home/pi/channels && ./manual.sh 08");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_9")){
                                                printf("MATCH on KEY_9\n");
                                                system("cd /home/pi/channels && ./manual.sh 09");
                                                buttonTimer = millis();
                                        }
                                }
                        }
                        //Need to free up code before the next loop
                        free(code);
                }
                //Frees the data structures associated with config.
                lirc_freeconfig(config);
        }
        //lirc_deinit() closes the connection to lircd and does some internal clean-up stuff.
        lirc_deinit();
        exit(EXIT_SUCCESS);
}
```
## Altering the "ozzmaker.com" tutorial C code (using a **faster** device as the PseudoChannel controller).

In the above example, we used the Raspberry Pi as both the IR circuit & PseudoChannel Controller. This works fine except that my Raspberry Pi nano is too slow for me and takes ~20 to ~25 seconds to change channels. Using a faster machine to run PseudoChannel can help reduce this speed from ~20 seconds to as little as 5 seconds when switching channels. So to continue with this solution, we'll continue to use the Pi as our IR circuit for capturing the TV remote buttons but forward the commands to a separate machine using curl to send URL params to a simple PHP file. Below are both the updated C file to capture the TV remote buttons/send GET requests to another server hosting our multi-channel PseudoChannel controller, and the new index.php file to capture the URL params. 

*Setup a VM or a beefier machine to act as your multi-channel PseudoChannel controller as per the main README for this app and the [multi-channel README](https://github.com/justinemter/pseudo-channel/tree/master/multi-channel-bash-scripts). 

1) Create an `index.php` file in the `/channels` dir (where the multi-channel bash scripts reside). This file simply parses URL params and triggers the corresponding bash script. Add this code to the newly created .php file (Update `/home/justin/channels/` to your `channels` dir location):

```PHP
<?php
header("HTTP/1.1 200 OK");

if (isset($_GET['command'])) {
    echo $_GET['command'];
    $command = $_GET['command'];
} else {
    // Fallback behaviour goes here
}

$old_path = getcwd();
chdir('/home/justin/channels/');

if ($command == "KEY_PLAY"){
	$output = shell_exec('./manual.sh 01');
} else if ($command == "KEY_STOP"){
	$output = shell_exec('./stop-all-channels.sh');
} else if ($command == "KEY_CHANNELUP"){
	$output = shell_exec('./channelup.sh');
} else if ($command == "KEY_CHANNELDOWN"){
	$output = shell_exec('./channeldown.sh');
} else if ($command == "KEY_1"){
	$output = shell_exec('./manual.sh 01');
} else if ($command == "KEY_2"){
	$output = shell_exec('./manual.sh 02');
} else if ($command == "KEY_3"){
	$output = shell_exec('./manual.sh 03');
} else if ($command == "KEY_4"){
	$output = shell_exec('./manual.sh 04');
} else if ($command == "KEY_5"){
	$output = shell_exec('./manual.sh 05');
} else if ($command == "KEY_6"){
	$output = shell_exec('./manual.sh 06');
} else if ($command == "KEY_7"){
	$output = shell_exec('./manual.sh 07');
} else if ($command == "KEY_8"){
	$output = shell_exec('./manual.sh 08');
} else if ($command == "KEY_9"){
	$output = shell_exec('./manual.sh 09');
} else {
	//$output = shell_exec('./manual.sh 01');
}

chdir($old_path);

echo "<pre>$output</pre>";

?>
```
2) Make sure you have PHP installed (i.e. `sudo apt install php`) and run a simple PHP server in your `/channels` dir, updating the IP to whatever your controller IP is. (You'll have to update the IP/Port in the following C file as well - more on that in step 3):

`screen && php -S 192.168.1.112:8080`

*running `screen` allows you to log out of the terminal and keep the simple PHP server running in the background. Google "linux screen" to learn more (how to reattach a session/detach sessions, etc. - extremely useful).*

*Notice I am using an IP of 192.168.1.112 and a Port of 8080. The port is fine but make sure you update your IP to reflect your machine.*

3) Create a `pseudo-remote-web.c` file as per the ozzmaker.com tut as mentioned in the start of this documentation, and add the following (updating the IP addresses below to reflect your machine):

```C
#include <wiringPi.h>
#include <errno.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <lirc/lirc_client.h>
#include <time.h>
 
int main(int argc, char *argv[])
{
        struct lirc_config *config;
 
        //Timer for our buttons
        int buttonTimer = millis();
 
        char *code;
        char *c;
 
        //Initiate WiringPi and set WiringPi pins 4, 5 & 6 (GPIO 23, 24 & 25) to output. These are the pins the LEDs are connected to.
        if (wiringPiSetup () == -1)
            exit (1) ;
 
        //Initiate LIRC. Exit on failure
        if(lirc_init("lirc",1)==-1)
                exit(EXIT_FAILURE);
 
        //Read the default LIRC config at /etc/lirc/lircd.conf  This is the config for your remote.
        if(lirc_readconfig(NULL,&config,NULL)==0)
        {
                //Do stuff while LIRC socket is open  0=open  -1=closed.
                while(lirc_nextcode(&code)==0)
                {
                        //If code = NULL, meaning nothing was returned from LIRC socket,
                        //then skip lines below and start while loop again.
                        if(code==NULL) continue;{
                                //Make sure there is a 400ms gap before detecting button presses.
                                if (millis() - buttonTimer  > 400){
                                        if(strstr (code,"KEY_CHANNELUP")){
                                                printf("MATCH on KEY_CHANNELUP\n");
                                                system("curl -I --request GET http://192.168.1.112:8080/?command=KEY_CHANNELUP");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_CHANNELDOWN")){
                                                printf("MATCH on KEY_CHANNELDOWN\n");
                                                system("curl -I --request GET http://192.168.1.112:8080/?command=KEY_CHANNELDOWN");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_STOP")){
                                                printf("MATCH on KEY_STOP\n");
                                                system("curl -I --request GET http://192.168.1.112:8080/?command=KEY_STOP");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_PLAY")){
                                                printf("MATCH on KEY_PLAY\n");
                                                system("curl -I --request GET http://192.168.1.112:8080/?command=KEY_PLAY");
                                                //system("cd /home/pi/channels && ./manual.sh 01");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_1")){
                                                printf("MATCH on KEY_1\n");
                                                system("curl -I --request GET http://192.168.1.112:8080/?command=KEY_1");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_2")){
                                                printf("MATCH on KEY_2\n");
                                                system("curl -I --request GET http://192.168.1.112:8080/?command=KEY_2");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_3")){
                                                printf("MATCH on KEY_3\n");
                                                system("curl -I --request GET http://192.168.1.112:8080/?command=KEY_3");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_4")){
                                                printf("MATCH on KEY_4\n");
                                                system("curl -I --request GET http://192.168.1.112:8080/?command=KEY_4");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_5")){
                                                printf("MATCH on KEY_5\n");
                                                system("curl -I --request GET http://192.168.1.112:8080/?command=KEY_5");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_6")){
                                                printf("MATCH on KEY_6\n");
                                                system("curl -I --request GET http://192.168.1.112:8080/?command=KEY_6");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_7")){
                                                printf("MATCH on KEY_7\n");
                                                system("curl -I --request GET http://192.168.1.112:8080/?command=KEY_7");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_8")){
                                                printf("MATCH on KEY_8\n");
                                                system("curl -I --request GET http://192.168.1.112:8080/?command=KEY_8");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_9")){
                                                printf("MATCH on KEY_9\n");
                                                system("curl -I --request GET http://192.168.1.112:8080/?command=KEY_9");
                                                buttonTimer = millis();
                                        }
                                }
                        }
                        //Need to free up code before the next loop
                        free(code);
                }
                //Frees the data structures associated with config.
                lirc_freeconfig(config);
        }
        //lirc_deinit() closes the connection to lircd and does some internal clean-up stuff.
        lirc_deinit();
        exit(EXIT_SUCCESS);
}
```
4) Compile as-per the ozzmaker.com tut and run using `screen` to keep the process alive when you logout. 

`screen && ./pseudo-remote-web`

Running the controller on a beefier machine will make your multi-channel experience much more pleasant as channels will change much quicker. An added benefit is you now have a web-friendly API using your new controller URL: `http://192.168.1.112:8080/?command=KEY_CHANNELUP`, to switch channels/trigger bash scripts for PseudoChannel. Next steps are to experiment with Alexa to trigger this new API. Or how about a hand-clap circuit to trigger "KEY_CHANNELUP". Stay tuned while I rework some of this documentation to make it easier to follow. 

After completing the tutorial linked above and altering the `example.c` code to trigger the corresponding bash scripts, we have successfully set up multi-channel PseudoChannel.py using our TV remote. This is also useful for power-saving by hitting the "stop" button on your remote to stop any playing channel as mapped in the code. 