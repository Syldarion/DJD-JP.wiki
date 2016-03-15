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
        2. Text will show current master volume level
      2. Music Volume
        1. Player can use a slider to change the music volume
        2. Text will show current music volume level
      3. Sound Effect Volume
        1. Player can use a slider to change sound effect volume
        2. Text will show current sound effect volume level
    2. Video Settings menu
      1. Fullscreen / Windowed
        1. Button will show current display mode
        2. Clicking button will switch to other display mode
      2. Resolution
        1. Dropdown text will show current resolution
        2. Clicking dropdown will show list of available resolutions
      3. Antialiasing
        1. Dropdown text will show current antialiasing level
        2. Clicking dropdown will show list of available antialiasing levels
    3. Gameplay Settings menu
      1. Edge Scroll Sensitivity
        1. Player can move a slider to change edge scroll sensitivity
        2. Text will show current sensitivity level
      1. Menu Scroll Sensitivity
        1. Player can move a slider to change menu scroll sensitivity
        2. Text will show current sensitivity level
    4. Keybinds Settings menu
        1. Menu will show list of game commands, paired with their current key binding
        2. Clicking a key bind will allow player to modify that keybind
  4. About menu
    1. Menu will show list of game developers
2. Lobby
  1. Player List
    1. Player Name
      1. Text will show name of player associated with UI panel
    2. Player Ping
      1. Text will show the ping of the player to the host
  2. Game Settings
    1. Map Type
      1. Dropdown will show list of map types
      2. Host can select map type from list
      3. Clients will see currently selected map type
    2. Map Size
      1. Dropdown will show list of map sizes
      2. Host can select map type from list
      3. Clients will see currently selected map size
    3. Game Pace
      1. Dropdown will show list of game paces
      2. Host can select game pace from list
      3. Clients will see currently selected map size
  3. Chat
    1. Sender
      1. Text will show name of message sender
    2. Message
      1. Text will show message of the object
    3. Input field
      1. Finishing edit will send message to server
  4. Exit Button
3. In-Game
  1. Player Module
    1. Gold Count
      1. Text will show total gold count across all owned ships
    2. Ship Count
      1. Text will show total owned ships
    3. Income Panel
      1. Menu will show list of sources of resource income
    4. Ship List
      1. Menu will show list of owned ships
  2. Map Module
    1. Zoom Buttons
      1. Buttons will allow player to zoom in/out of minimap
    2. Player Blips
      1. Colored blips will show current position of owned ships
    3. Enemy Blips
      1. Colored blips will show current position of visible enemy ships
    4. Other Blips
  3. Combat Module
    1. Player Ship List
      1. List of ships in the fleet player entered combat with
    2. Enemy Ship List
      1. List of ships in the fleet player entered combat against
    3. Combat Dock
      1. Hit Chance
        1. Text will show current chance to hit enemy ship
      2. Projected Damage
        1. Text will show projected damage to enemy ship
      3. Shot Type Selection
        1. Buttons will allow player to select shot type to use against enemy ship
      4. Initiate Combat Button
        1. Button will initiate combat against enemy ship
  4. Skill Tree Module
  5. Ship Detail Pane
    1. Ship Name
      1. Text will show name of ship
    2. Ship Stats (All)
      1. Text will show used/free cargo space of ship
      2. Text will show number of cannons on ship
      3. Text will show speed of ship
      4. Text will show sail/hull health
  6. Ship Stat Block
    1. Ship Name
      1. Text will show name of ship
    2. Ship Stats (Health, Speed, Cargo, Cannons)
      1. Text will show used/free cargo space of ship
      2. Text will show number of cannons on ship
      3. Text will show speed of ship
      4. Text will show sail/hull health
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
  3. Ghost Ship UI
    1. Text color scheme will become an eerie sea green
    2. Everything will look more "ghost-like"

#Networking [N]
1. Lobby
  1. Player information panels instantiated across network
    1. Player name synced
    2. Player ping synced
  2. Game settings synced
    1. Map type synced
    2. Map size synced
    3. Game pace synced
  3. Chat messages instantiated across network
  4. Host can start game, putting all clients into game scene
2. In-Game
  1. Ships
    1. Ship names synced
    2. Ship stats synced
    3. Ship position synced
  2. Ports
    1. Port names synced
    2. Port market synced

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
    1. Clicking a port with a fleet selected will open the shop window  
      a. Dropdown menu in the shop will display a list of ships in the docked fleet  
      b. Clicking the dropdown will display the list of ships  
      c. Clicking a ship in the dropdown will select that ship  
      d. Shop repopulates the fleet resource list to reflect the cargo the selected ship contains  
      e. Players can buy/sell resources, which will be moved to/from the selected ship  
    2. Clicking the shipyard button will display the shipyard panel  
      a. Players can select which ships to buy/sell in the port shipyard  
      b. Players can buy and sell ships  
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