Below is a list of the bHaptics Effects, what they do, and any information about them. All of them are under the "Common" Effect.

## bHaptics Register TACT File
This is used to register a TACT file that was generated using bHaptics Studio. A key needs to be entered (it is not clear if spaces and/or special characters are allowed and there is no protection against it, so recommend not using spaces and/or special characters for now) so it can be submitted later on. The TACT can be imported either by pointing to the TACT file (needs to be .tact) or pasting in the content of the TACT file.

### Image:
![image](https://github.com/V1perN3st/bHaptics-Firebot/assets/97814198/2cd3be1b-4bea-44df-9a86-ac7c140d45f9)
### File:
![image](https://github.com/V1perN3st/bHaptics-Firebot/assets/97814198/8a6fc416-b974-4112-b091-396aa19b02ce)
### Raw:
![image](https://github.com/V1perN3st/bHaptics-Firebot/assets/97814198/4286a0dc-169d-4eff-9370-f0acb7e6ddd2)

## bHaptics Submit Registered Key
This is how you trigger the bHaptics Suit with the Registered TACT. You must register TACT files as a Key and bHaptics Player must running before setting up this Effect as it generates a list of Registered Keys to trigger. You can also select to submit the key with no modifications, a Scale modification, or a Rotate modification (only works on Vests according to bHaptics).

Please note, there is no built in Delay. If you send 2 submits in the same Effect list, the first on will be submitted and then the second one will be submitted causing them to both run. If you only want one trigger at a time, you will need to add a Delay Effect or setup a Queue.

### No Modification:
![image](https://github.com/V1perN3st/bHaptics-Firebot/assets/97814198/32680b94-5a0f-4d9b-baec-c2ece147a9ca)

### Scale Modification:
Intensity refers to how intense the motors vibrate based on the TACT setting. This can only be set from 0.2 to 5 and is a multiplier of the TACT setting.

Duration refers to how long the motors vibrate based on the TACT Settings. This can only be set from 0.2 to 5 and is a multiplier of the TACT setting.

![image](https://github.com/V1perN3st/bHaptics-Firebot/assets/97814198/171bda5d-851f-4ff5-a354-0bbbcba1910b)

### Rotate Modification:
Offset Angle X is referring to the X Axis (left to right) of the Vest. This can be 0 to 365 and plays the TACT with that X Offset (so 180 would play the effect on your back when it was normally played on the front).

Offset Y is referring to the Y Axis (up and down) of the Vest. This can be -0.5 to 0.5 (negative being down and positive being up).

![image](https://github.com/V1perN3st/bHaptics-Firebot/assets/97814198/b559f3dc-2430-40e6-ac1a-b262b22ab378)

## bHaptics Stop a Registered Key
This will stop a specific key if it is currently Active. If it is not Active, this effect will do nothing. Keys must be registered and bHaptics Player running to setup.

## Image: 
![image](https://github.com/V1perN3st/bHaptics-Firebot/assets/97814198/8be78b88-4917-4de4-969b-b70345c75f9d)

## bHaptics Stop All Active Keys
This will stop all active keys. There are no settings as part of the Effect.

###Image: 
![image](https://github.com/V1perN3st/bHaptics-Firebot/assets/97814198/97df9635-3178-49f3-b82c-d4dddd45848b)

## bHaptics Submit Dot (WIP)
This will active specific dots on submit. This currently does not work (so it is not visible) and is still a Work in Progress.

## bHaptics Submit Path (WIP)
This will active specific path of dots on submit. This currently does not work (so it is not visible) and is still a Work in Progress.

## Removing bHaptics Keys
Currently, there is no way to remove one registered key through the API. The current way is to disable the Register Effect within a bHaptics Connection Event and restart either Firebot or bHaptics as the disconnection from the API clears out all keys. If a bHaptics Connection Event is used, it will Register the Keys when Firebot connects to bHaptics Player.