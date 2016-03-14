When using this page for your status reports, use the following format for referencing requirements:

[Section Code]-[Requirement Code] 

ex) "Audio Settings menu" would be referenced as UI-1.iii.a OR UI-1.3.1

[[User Interface|requirements#user-interface-ui]]

[[Networking|requirements#networking-n]]

[[Gameplay|requirements#gameplay-g]]

#User Interface [UI]
1. Main Menu
  1. Host Game menu
    1. Max Player Count
      1. Host can see current max player count
      2. Host can increase/decrease max player count using arrows
    2. Server Password
      1. Host can enter password for the server they are hosting
    3. Player Name
      1. Player can enter their desired username
  2. Join Game menu
    1. Server IP Address
      1. Player can enter IP of the server to join
    2. Server Password
      1. Player can enter password of server to join
    3. Player Name
      1. Player can enter their desired username
  3. Settings menu
    1. Audio Settings menu
      1. General Volume
        1. Player can use a slider to change the master volume
      2. Music Volume
        2. Player can use a slider to change the music volume
      3. Sound Effect Volume
    2. Video Settings menu
      1. Fullscreen / Windowed
      2. Resolution
      3. Antialiasing
    3. Gameplay Settings menu
      1. Edge Scroll Sensitivity
      1. Menu Scroll Sensitivity
    4. Keybinds Settings menu
  4. About menu
2. Lobby
  1. Player List
    1. Player Name
    2. Player Ping
  2. Game Settings
    1. Map Type
    2. Map Size
  3. Chat
    1. Sender
    2. Message
  4. Exit Button
3. In-Game
  1. Player Module
    1. Gold Count
    2. Ship Count
    3. Income Panel
    4. Ship List
  2. Map Module
    1. Zoom Buttons
    2. Player Blips
    3. Enemy Blips
    4. Other Blips
  3. Combat Module
    1. Player Ship List
    2. Enemy Ship List
    3. Combat Dock
      1. Hit Chance
      2. Projected Damage
      3. Shot Type Selection
      4. Initiate Combat Button
  4. Skill Tree Module
  5. Ship Detail Pane
    1. Ship Name
    2. Ship Stats (All)
  6. Ship Stat Block
    1. Ship Name
    2. Ship Stats (Health, Speed, Cargo, Cannons)
  7. Tooltip
    1. Message
  8. Escape Menu
    1. Settings Menu
    2. Leave Game
  9. Feedback Panel
  10. Console
  11. Port Window
    1. Market
    2. Shipyard
    3. Crew
4. UI Customization
  1. Move UI elements
  2. Resize UI elements

#Networking [N]
1. Lobby
  1. Player information panels instantiated across network
  2. Game settings synced
  3. Chat messages instantiated across network
  4. Host can start game, putting all clients into game scene
2. In-Game
  1. Ships
    1. Ship names synced
    2. Ship stats synced
    3. Ship position synced
  2. Ports
    1. Port names updated across all clients
    2. Port market updated across all clients

#Gameplay [G]
1. Main Menu
  1. User can navigate main menu using buttons
  2. Separate menu sections will have separate panels
  3. Main menu music
  4. Button clicking sound effect
2. Lobby
  1. User can enter messages into chat box
  2. User can view list of connected players
3. In-Game
  1. Fleets
    1. Players can create fleets from their ships
    2. Players can move ships between fleets
    3. Players can move fleets around the board
  2. Ships
    1. Players can manage the cargo of ships
    2. Players can upgrade ships
    3. Players can rename ships
    4. Players can sink ships (for some reason)
    5. Players will lose ships with low morale
  3. Ports
    1. Players can buy and sell resources
    2. Players can buy and sell ships
    3. Players can hire more crew
    4. Players can visit tavern to raise crew morale
  4. Combat
    1. Players can initiate combat with an enemy fleet
    2. Players can select which ship they want to attack with
    3. Players can select which ship they want to attack
    4. Players can select which shot type they want to use
  5. Turns
    1. All commands will be queued up for a turn
    2. Commands will be resolved once all players have ended their turns
    3. Fleets can only make one movement per turn
    4. Fleets can engage in one round of combat per turn
  6. Nations (English, Spanish, French, Dutch, Pirate)
    1. Players will have a relation level with each nation in the game
    2. Players can be allied or at war with nations, depending on relation level
    3. Players can pledge their allegiance to a nation
    4. Players relation levels will depend on who they attack, allegiances, etc.
    5. Players will be blocked from ports of nations they are at war with
    6. Nations will pursue their enemies
  7. NPCs
    1. NPCs will randomly appear on the board, with a randomly assigned nationality
    2. NPCs can have an aggressive AI
    3. NPCs can have a passive AI
    4. Ghost Ship???
  8. Console
    1. Create console commands