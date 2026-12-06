# Brawl Busters Server Emulator

A closed-source, reverse-engineered server emulator for **Brawl Busters**, a multiplayer online third-person action game originally released in 2011.

## About Brawl Busters

**Brawl Busters** was a multiplayer action game that began its Closed Beta in 2011 and was discontinued in 2013.

The game was published by **Rock Hippo Productions** in North America and Europe. It was also distributed under different names by regional publishers:

- **Brawl Busters** – Published by Rock Hippo Productions in North America and Europe.
- **ZombiRock** – Published by JoyGame in Turkey.
- **Brawl Busters** – Published by Asiasoft in Asia.
- **Brawl Busters** – Published by Level UP! in the Philippines.

Players could choose between five different classes and eight body types before jumping into action across seven different game modes.

## About This Project

This project is a reverse-engineered server emulator designed to bring Brawl Busters back online.

It supports three different client versions:

- **2.0** – Closed Beta client.
- **2.3** – Version 2.3 client.
- **4.3** – Final client version.

Each version has its own server implementation. The **4.3 server** is currently the most complete and stable implementation.

The emulator recreates a wide range of the original game's server-side functionality, including account management, player progression, inventory, matchmaking, and multiplayer gameplay.

This is a **closed-source project**. Its source code and internal implementation details are not publicly distributed.

> **Note:** This project does not include a `.bus` archive extractor or repacker.

## Supported Features (Version 4.3)

The following features are currently implemented and working with the 4.3 client.

### Account & Character System
- Tutorial completion and character creation.
- Nickname creation.
- Automatic redirection to the main menu after completing the tutorial.
- Returning registered accounts directly to the main menu.
- Persistent account and player data storage.

### Player Data & Progression
- Correct synchronization of player data through server packets.
- Cash, Gold, Gems, and Level synchronization.
- Main menu player statistics.
- Detailed player statistics screen.
- Ranked matches and rank progression.
- Leaderboards.

### Single Player
- Single-player missions.
- Mission completion tracking.
- Automatic unlocking of subsequent missions.
- Correct mission reward distribution.

### Inventory & Economy
- Inventory system.
- In-game shop.
- Capsule Machine.

### Multiplayer
- Match creation and launching.
- Game rule configuration (maps and other settings).
- Room creation.
- Channel system (Open, Rookie, etc.).
- Match spectating.
- Team balancing.
- Team switching.
- Class switching after dying during a match.
- Joining matches that are already in progress.

## In-Game Screenshots

<img width="742" height="637" alt="Main Menu" src="https://github.com/user-attachments/assets/ad1f0ad3-0402-4083-990a-028594373f1f" />

<img width="774" height="722" alt="Character Interface" src="https://github.com/user-attachments/assets/12411554-0424-45d9-8f5a-964cfaed73a8" />

<img width="1918" height="1078" alt="Gameplay" src="https://github.com/user-attachments/assets/ae780fe1-1855-436c-8f8f-d1b7ce25d657" />

<img width="1911" height="1070" alt="Gameplay" src="https://github.com/user-attachments/assets/24bd7774-5867-4b27-a702-1db3031773a8" />

<img width="1919" height="1079" alt="Gameplay" src="https://github.com/user-attachments/assets/05bf32ef-c497-419e-af9b-6cbcfbb88d01" />

<img width="509" height="343" alt="Interface" src="https://github.com/user-attachments/assets/cbb3b444-e28c-47c7-bd49-de51430ec84b" />

<img width="226" height="163" alt="Interface" src="https://github.com/user-attachments/assets/5ac1ecb3-7f15-4764-9c35-f23f8d49da24" />

<img width="1919" height="1079" alt="Gameplay" src="https://github.com/user-attachments/assets/b6661cc0-cb3e-4cd1-8797-e8c69e5f3685" />

<img width="1898" height="1071" alt="Gameplay" src="https://github.com/user-attachments/assets/3eca39bb-2d4d-4b78-82bf-1663516e60c3" />

<img width="1919" height="1079" alt="Gameplay" src="https://github.com/user-attachments/assets/0c171101-ddf5-467a-8544-2b0d022704f0" />

<img width="1919" height="1079" alt="Gameplay" src="https://github.com/user-attachments/assets/d624a5d0-4131-4a6f-9e75-9b0227e4ea3f" />

<img width="1919" height="1078" alt="Gameplay" src="https://github.com/user-attachments/assets/7806d2f5-7c1c-464b-a9ea-75c8830db6c8" />

<img width="1051" height="490" alt="Interface" src="https://github.com/user-attachments/assets/b1c08a0c-1457-4762-875f-64c8830db6c8" />

<img width="428" height="625" alt="Interface" src="https://github.com/user-attachments/assets/b4b85237-d164-4177-ab88-0099662b20a5" />

<img width="1280" height="720" alt="Gameplay" src="https://github.com/user-attachments/assets/4863f231-629a-484e-9c3a-c52f959fcb50" />

<img width="1280" height="720" alt="Capsule" src="https://github.com/user-attachments/assets/00006ee5-e02a-4e41-819f-d734885d179b" />

<img width="1280" height="720" alt="1206(2)" src="https://github.com/user-attachments/assets/23586712-19c9-4259-b993-0e86c2679165" />


### Fake Rooms

<img width="1114" height="1030" alt="Fake Rooms" src="https://github.com/user-attachments/assets/8deb835e-5400-4fcb-ad52-01609cd8cb49" />

## Disclaimer

This project is an independent, closed-source preservation effort. It is not affiliated with, endorsed by, or associated with Rock Hippo Productions, JoyGame, Asiasoft, Level UP!, or any other original publisher.

Brawl Busters and all related intellectual property remain the property of their respective owners.

This project is intended for educational, research, and game preservation purposes.
