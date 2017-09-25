## Introduction

There are multiple ways to accomplish the task of setting up a remote to interface with your **controller** device. One method is by using a USB remote and another method is to use an IR receiver circuit and your current TV remote. In this particular setup, I will discuss that latter. 

## Setting up the IR Receiver & Your Raspberry Pi

The best way to accomplish this, and the how-to I personally used to get this working for my own setup, is by following this tutorial:

http://ozzmaker.com/how-to-control-the-gpio-on-a-raspberry-pi-with-an-ir-remote/

...everything works great as long as you spend some time following their tutorial exactly. 

## Altering the "ozzmaker.com" tutorial C code.

Very little needs to be done to get the most basic usage working. Toward the end of the above tutorial, you finally create an `example.c` file that is the executable used to trigger LED's to turn on with your TV remote buttons. Rather than calling my file `example.c` as it is in the tut, I chose to call it `pseudo-remote.c` and added some minor changes to make it work with my application. Here I am simply mapping the "play" button on my TV remote to trigger the `startstop.sh` script that is located in the single `pseudo-channel/` directory (you could setup multiple channels but more on this in a different tutorial). From there you can use this method to set up multiple channels or various use-cases to map different remote buttons to different scripts, etc.

```C
                        if(code==NULL) continue;{
                                //Make sure there is a 400ms gap before detecting button presses.
                                if (millis() - buttonTimer  > 400){
                                        //Check to see if the string "KEY_1" appears anywhere within the string 'code'.
                                        if(strstr (code,"KEY_PLAY")){
                                                printf("MATCH on KEY_PLAY\n");
                                                //flipLED(LED1); //<-- commented original code out
                                                system("cd /home/pi/pseudo-channel && ./startstop.sh"); //<-- Added this
                                                buttonTimer = millis();
                                        }
                                        //...
                                }
```

After completing the tutorial linked above and altering the `example.c` code to trigger the `pseudo-channel/startstop.sh` script, we have successfully triggered the start/stop of PseudoChannel.py using our TV remote. Although this is nice on its own to serve as a power saving option (to be able and turn off the playback of the channel when not being watched), it is best used when using the multi-channel configuration. More on this later. 