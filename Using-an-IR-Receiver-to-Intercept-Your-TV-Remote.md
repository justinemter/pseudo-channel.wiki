## Introduction

There are multiple ways to accomplish the task of setting up a remote to interface with your **controller** device. One method is by using a USB remote and another method is to use an IR receiver circuit and your current TV remote. In this particular setup, I will discuss that latter. 

## Setting up the IR Receiver & Your Raspberry Pi

The best way to accomplish this, and the how-to I personally used to get this working for my own setup, is by following this tutorial:

http://ozzmaker.com/how-to-control-the-gpio-on-a-raspberry-pi-with-an-ir-remote/

...everything works great as long as you spend some time following their tutorial exactly. 

## Altering the "ozzmaker.com" tutorial C code.

Very little needs to be done to get the most basic usage working. Toward the end of the above tutorial, you finally create an `example.c` file that is the executable used to trigger LED's to turn on with your TV remote buttons. Rather than calling my file `example.c` as it is in the tut, I chose to call it `pseudo-remote.c` and added some minor changes to make it work with my application. Here I am simply mapping the "play" button on my TV remote to trigger the `startstop.sh` script that is located in the single `pseudo-channel/` directory (you could setup multiple channels but more on this in a different tutorial). From there you can use this method to set up multiple channels or various use-cases to map different remote buttons to different scripts, etc.

```C
#include <wiringPi.h>
#include <errno.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <lirc/lirc_client.h>
#include <time.h>
 
void flipLED (int led);
 
//The WiringPi pin numbers used by our LEDs
#define LED1 4
#define LED2 5
#define LED3 6
 
#define ON 1
#define OFF 0
 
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
 
        pinMode (LED1, OUTPUT);
        pinMode (LED2, OUTPUT);
        pinMode (LED3, OUTPUT);
 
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
                                                //flipLED(LED1); //<-- commented original code out
                                                system("cd /home/pi/channels && ./channelup.sh");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_CHANNELDOWN")){
                                                printf("MATCH on KEY_CHANNELDOWN\n");
                                                //flipLED(LED1); //<-- commented original code out
                                                system("cd /home/pi/channels && ./channeldown.sh");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_STOP")){
                                                printf("MATCH on KEY_STOP\n");
                                                //flipLED(LED1); //<-- commented original code out
                                                system("cd /home/pi/channels && ./stop-all-channels.sh");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_PLAY")){
                                                printf("MATCH on KEY_PLAY\n");
                                                //flipLED(LED1); //<-- commented original code out
                                                system("cd /home/pi/channels && ./manual.sh 01");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_1")){
                                                printf("MATCH on KEY_1\n");
                                                //flipLED(LED1); //<-- commented original code out
                                                system("cd /home/pi/channels && ./manual.sh 01");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_2")){
                                                printf("MATCH on KEY_2\n");
                                                //flipLED(LED1); //<-- commented original code out
                                                system("cd /home/pi/channels && ./manual.sh 02");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_3")){
                                                printf("MATCH on KEY_3\n");
                                                //flipLED(LED1); //<-- commented original code out
                                                system("cd /home/pi/channels && ./manual.sh 03");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_4")){
                                                printf("MATCH on KEY_4\n");
                                                //flipLED(LED1); //<-- commented original code out
                                                system("cd /home/pi/channels && ./manual.sh 04");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_5")){
                                                printf("MATCH on KEY_5\n");
                                                //flipLED(LED1); //<-- commented original code out
                                                system("cd /home/pi/channels && ./manual.sh 05");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_6")){
                                                printf("MATCH on KEY_6\n");
                                                //flipLED(LED1); //<-- commented original code out
                                                system("cd /home/pi/channels && ./manual.sh 06");
                                                buttonTimer = millis();
                                        }
                                        if(strstr (code,"KEY_7")){
                                                printf("MATCH on KEY_7\n");
                                                //flipLED(LED1); //<-- commented original code out
                                                system("cd /home/pi/channels && ./manual.sh 07");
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
}
```

After completing the tutorial linked above and altering the `example.c` code to trigger the `pseudo-channel/startstop.sh` script, we have successfully triggered the start/stop of PseudoChannel.py using our TV remote. Although this is nice on its own to serve as a power saving option (to be able and turn off the playback of the channel when not being watched), it is best used when using the multi-channel configuration. More on this later. 