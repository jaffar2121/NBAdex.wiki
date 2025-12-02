Definitions

“Application” or “Discord application” refers to the NBAdex Discord bot, including its owners, operators, and any Discord servers where the bot is active.

“Data” refers to all information stored by an individual NBAdex instance, which may include user-related or non-personal operational data.

“App” or “instance” refers to the running version of the NBAdex bot software, along with its associated data and configuration.

“Collectible” refers to any item intended to be obtained or collected within NBAdex, such as players, items, or any future in-game assets (for example: virtual currencies or digital tokens).

“Application owners” refers to the individuals who maintain administrative control over the NBAdex bot, including those with access to authentication methods, configuration files, and stored instance data.

“NBAdex moderation team” or “moderation team” refers to the application owners as well as any users who have been granted moderation responsibilities. A list of current moderators can be found within the NBAdex Discord server.



---

Open-Source Information

NBAdex is built using the codebase of BallsDex, which is released as open source under the MIT License.
The original BallsDex code can be found at the following repository:

https://github.com/laggron42/BallsDex-DiscordBot

A copy of the MIT License is available within that repository and is included here for reference.



---

Data Collected by NBAdex

NBAdex collects certain information from Discord solely for the purpose of operating the application:

From Discord

User IDs:
Used to uniquely identify users in the NBAdex database.

Server (guild) IDs:
Used to store configuration and preferences for each server where NBAdex is active.

Channel IDs:
Used to determine which channels are eligible for collectible spawns and bot features.


NBAdex-Specific Data

NBAdex also creates and maintains additional data directly related to gameplay:

Collectible ownership lists:
Records showing which collectibles are owned by each user.

Trade history:
A log of collectible transactions, including previous owners of each item.



---

How Data Is Stored

All application data is stored securely in a PostgreSQL database.
Connections between the NBAdex bot and the database are handled through Tortoise ORM, communicating exclusively through secure, private channels.


---

Data Access

Access to NBAdex data is strictly limited.
Only the application owners controlling the bot have authorization to view or manage stored data.
No other users, moderators, or third parties are permitted to access the stored information unless explicitly granted permission by the owners.
