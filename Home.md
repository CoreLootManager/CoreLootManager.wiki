# Introductory
## Profiles and Rosters
Each player/character needs to have his profile created within the AddOn (once). Rosters are the central element of the addon. They can represent different teams or phases of the game. Each of them has a separate Player, point standings and configuration pool.

## Raid Management and Auctioning
For auctioning and awarding items to work, a trusted player needs to create and start a raid first. It's advised that the auctioneer is a Raid Assist and Master Looter or Raid Leader. Initializing raid enables auto-handling of features like auto-point award for bonuses (On-Time, Interval, End of Raid, Boss kill).

## ACL (Access Control List)
There are four levels of access. Most important are `Manager` (full) and `Assistant` (limited).
* `Manager` is a player with guild rank allowing **writing officer notes**
* `Assistant` is a player with guild rank allowing **reading officer notes**
* `Guild Master` always has full rights
* Rest of the players are called `untrusted`

# Getting Started
## Before first Raid
### Create a Team Roster
_Only Managers are allowed to perform this action._
1. In-game, access the **Configuration** screen by clicking the **minimap icon** and selecting **Configuration** 
1. Under the **Classic Loot Manager** list item, press the + to expand
1. Click on **Rosters**
1. Under **Roster Name**, type in your team name. Press Enter to accept
1. Click on **Create**
1. You should see a list item created under the **Create** button with the name of your new team. Click on it
1. You can now configure your Roster and default raid options

### Adding Players to Classic Loot Manager
_This step is optional as, for players in your in-game raid, AddOn auto-creates profiles when starting CLM raid._
1. Access the **Profiles** screen through **minimap icon** > **Profiles** or by typing **/clm profiles**,
   - If this is the first time you are performing this function, you should see a blank screen with no existing characters (including your own)
1. Add players by selecting options under the **Management** title. Let's discuss each option:
   - Ranks: This allows you to add players in your guild by guild rank
   - Minimum Level: This allows you to set a minimum level that players will be added by
   - Fill from Guild: Adds players from your guild in correspondence to the above two settings, Rank and Minimum Level
   - Fill from Raid Roster: Adds players from your current in-game raid group
   - Add Target: Adds the player you are currently targetting
1. Once you've added players, you should see the list populated with player names. Please note, the **Spec** and **Main** columns will be empty. **Rank** is based on guild rank and represents CLM ACL level

### Adding Players to a Roster
_This step is optional as, for players in your in-game raid, AddOn auto-creates profiles when starting CLM raid._
1. Access the **Profiles** screen through **minimap icon** > **Profiles** or by typing **/clm profiles**
1. Assuming you've completed the above step successfully, you already have a screen full of names from guild members
1. To add a player to a roster, select one or more players from the list. Selecting no players will perform the action against everyone
1. Under the **Select Roster** label, from the dropdown box, select the **Roster** you would like to add players to
   - If this list is empty, you have not created a roster yet
1. Click on **Add to Roster** and accept the warning notification
1. Let's verify the players have successfully been added to the roster. Through the **minimap icon** > **Standings** or by typing **/clm standings**, access the **Standings** screen
1. At the top left corner of the screen, ensure that you've selected the correct roster
1. You should see all players that you've previously added to the roster in the list

## Your First Raid and Item Auctioning / Bidding
### Creating a Raid Event
_You cannot auction or award an item without starting a raid. Every raid to work requires to have a **trusted** person in it as either Raid Leader or Master Looter with Raid Assist. If at any point raid would loose the last trusted person, any online trusted person can join the in-game raid and afterwards needs to join the AddOn raid to take ownership of it to be able to do the auctioning._
1. Access the **Raid Manager** screen either through the **minimap icon** > **Raid** or by typing **/clm raid**
1. Under **Raid Name**, type a name for the new raid event. Press Enter to accept it
1. Under **Select Roster**, select the roster associated with the raid event
1. Click on **Create Raid**
   - It's recommended you do this ahead of your raid event start time
1. You will automatically join the raid event you've just created
1. You have now a raid event however, it's not started. **You cannot auction or award items until the raid event has started**
1. At the appropriate time, **start the raid event** by right-clicking on the raid event in the **Raid Manager** screen and selecting **Start Selected Raid**
1. Players will be notified in-game that the raid event has started
1. All players in your in-game raid will be added to the CLM raid
1. You can now move onto auctioning

### Auctioning
_Please note, if you are managing loot for your raid team, please ensure you are Assistant and Master Looter or Raid Leader_
**In some situations you might not be able to award loot during combat!**
1. Assuming you are part of a started raid event, from your inventory or loot window, **Alt + Left Click** an item to open Auctioning window. _This does not work for ElvUI_. You can also open the Auctioning window through the **minimap icon** > **Auctioning**
1. At this stage, the auction hasn't started and requires some input from you (unless preset earlier)
1. Optionally, add a note. This will be displayed to players in their bidding frame
1. Set the value ranges of the item. For static item values **max** is ignored
1. Set the auction length.
1. Set the Anti-snipe timeframe
   - Anti-snipe is a function that adds additional auction time when a player submits a bid within the final configured seconds of an auction
1. Click on **Start** to begin auctioning an item
1. As players make bids, you will see the bids filling the table at the bottom of the auctioning screen
1. When the auction ends you can then select them from the table and press **Award** to formaly award the item and charge the player DKP. CLM will announce the winner to the raid if enabled
1. You can now trade or assign the item to the player

### Bidding
1. When auction starts, by default, **Bidding** window will show up. If this is disabled or closed by accident then you can open the **Bidding** window through the **minimap icon** > **Bidding**
1. Input value you wish to bid and confirm it by pressing Enter
1. You can also bid **Base** and **Max** values by pressing the related buttons
1. You can cancel your bid by pressing **Cancel**

### Ending a Raid
_Please do this before players leave the raid group to record who was present._
1. Access the **Raid Manager** screen either through the **minimap icon** > **Raid** or by typing **/clm raid**
1. At the appropriate time, **end the raid event** by right-clicking on the raid event in the **Raid Manager** screen and selecting **End Selected Raid**
1. Players will be notified that the raid event has ended

## Everyday AddOn Usage
### Viewing DKP Standings
1. Access the **Standings** screen either through the **minimap icon** > **Standings** or by typing **/clm standings**
1. Under **Select Roster**, select the relevant team roster
1. Optionally, filter on players you are specifically interested in

### Viewing Loot History
_This list contains loot assignment history._
1. Access the **Loot History** screen either through the **minimap icon** > **Loot History** or by typing **/clm loot**
1. Under **Select Roster**, select the relevant team roster
1. Optionally, filter on players you are specifically interested in or on a particular player by selecting from the **Select Player** dropdown
1. **Trusted players** can right click an entry to get management menu (including removal of entry)

### Viewing Point History
_This list contains DKP assignment history including decay, manual adjustments and bonuses._
1. Access the **Point History** screen through the **minimap icon** > **Point History**
1. Under **Select Roster**, select the relevant team roster
1. Optionally, filter on players you are specifically interested in or on a particular player by selecting from the **Select Player** dropdown
1. **Trusted players** can right click an entry to get management menu (including removal of entry)

### Awarding DKP manually
T_here are a number of different types of DKP award reasons. Currently, these are just tags to make your DKP point history easier to navigate.
_
1. Access the **Standings** screen either through the **minimap icon** > **Standings** or by typing **/clm standings**
1. Under **Select Roster**, select the relevant team roster
1. Select one or more players you wish to modify the DKP of. Selecting no players will perform the action against all
1. Under **Award DKP Value** set the value. Press Enter to accept the value
   - positive or negative values are acceptable
1. Under **Reason**, select the reason
1. Click **Award** and confirm

### Decay DKP
_Only Managers are allowed to perform this action._
1. Access the **Standings** screen either through the **minimap icon** > **Standings** or by typing **/clm standings**
1. Under **Select Roster**, select the relevant team roster
1. Select one or more players you wish to decay. Selecting no players will perform the action against everyone
1. Under **Decay DKP %**, add the percentage amount you wish to decay by
1. Optionally, check the **Negatives** box if you also wish to decay players already in negative DKP
1. Click **Decay** and confirm