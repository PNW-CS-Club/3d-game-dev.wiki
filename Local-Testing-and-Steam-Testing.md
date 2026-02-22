# Switching Between Local and Online Testing

## Local Testing
**Use this setup when running the game on one machine using ParellSync.**
### Network Manager Settings
The Network Manager game object should have the following components enabled:
* Network Manager
* Network Manager HUD

Inside the Network Manager component, under the Network Info group, drag the **Network Manager (Telepathy Transport)** component into the box. Disable the canvas under the Network Manager game object if it is enabled.

## Steam Testing
**Use this setup when running the game on two separate systems.**
### Network Manager Settings
The NetworkManager game object should have the following components enabled:
* Network Manager
* Fizzy Steamworks
* Steam Manager
* Steam Lobby

Inside the Network Manager component, under the Network Info group, drag the **Network Manager (Fizzy Steamworks)** component into the box. Enable the canvas under the Network Manager game object if it is disabled.