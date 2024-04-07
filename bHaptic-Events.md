Below is a list of bHaptics Events and details about them.

## bHaptics Player Connected
This event is triggered when the Firebot Script connects to the bHaptics Player's API. Any registered keys within bHaptics Player are removed on Disconnect, so when the script connects there are no Keys Registered. This event is good to use for Registering all of the TACT files into Keys (see Effect: Register). This does not take any filters.

![image](https://github.com/V1perN3st/bHaptics-Firebot/assets/97814198/61f83a04-9248-4b05-b20b-9023fcc1d584)

## bHaptics Player Disconnected
This event is triggered when the Firbot Script disconnects from the bHaptics Player's API. This will remove any registered keys within bHaptics Player. The system will automatically try and reconnected every 5 seconds. This does not take any filters.

![image](https://github.com/V1perN3st/bHaptics-Firebot/assets/97814198/a10fd799-eb72-45ee-8e47-f4e35ac7f414)

## bHaptics Active Keys Changed
This event is trigger when a Key is submitted to bHaptics Player (to play on the suit). This does take a filter allowing Effects to be trigger when a specific Key is submitted.

![image](https://github.com/V1perN3st/bHaptics-Firebot/assets/97814198/2986e3ba-96c0-4f94-b8b6-429e50a9c369)

## bHaptics Registered Keys Changed
This event is trigger when a key is Registered. This does not take a filter.

![image](https://github.com/V1perN3st/bHaptics-Firebot/assets/97814198/5b5f5319-733e-456c-9eed-b1cd41086b4f)