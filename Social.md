# Social

Add or Remove Social media account from being automatically checked.

### Adding Accounts

#### Twitter
Command:

`!social add twitter twitterName guildChannel hexColor checkFrequency`

`!social add twitter omnidestiny #fuck-with-bernard #1da1f2 10`

|Parameter |Type|
|----------|------------------------------------------------------------|
|twitterName  |Account name for user e.g. omnidestiny                                                                |
|guildChannel |Channel name for the bot to post in can be either name or id. e.g. #DestinyHub or 283012703159844864  |
|hexColor       |This is the color the embed should. Please provide the color in a hex format e.g. #FF851B           |
|checkFrequency   |How often the bot should check the account in **SECONDS**. Cant be less than five                 |


#### Youtube
Command:

`!social add youtube youtubeName guildChannel hexColor checkFrequency`

`!social add youtube destiny #fuck-with-bernard  #cd201f 300`

|Parameter |Type|
|----------|------------------------------------------------------------|
|youtubeName  |Account name for user e.g. destiny                                                                |
|guildChannel |Channel name for the bot to post in can be either name or id. e.g. #DestinyHub or 283012703159844864  |
|hexColor       |This is the color the embed should. Please provide the color in a hex format e.g. #FF851B           |
|checkFrequency   |How often the bot should check the account in **SECONDS**. Cant be less than five                 |

#### Youtube
Command:

`!social add twitch twitchChannel guildChannel hexColor checkFrequency deleteMessage pinMessage discordMessage`

`!social add twitch destiny #fuck-with-bernard #cd201f 60 false false Destiny is now live at <https://www.destiny.gg/bigscreen>. Check <#291758537808412690> for all the deets.`

|Parameter |Type|
|----------|------------------------------------------------------------|
|twitchName  |Account name for user e.g. destiny                                                                |
|guildChannel |Channel name for the bot to post in can be either name or id. e.g. #DestinyHub or 283012703159844864  |
|hexColor       |This is the color the embed should. Please provide the color in a hex format e.g. #FF851B           |
|checkFrequency   |How often the bot should check the account in **SECONDS**. Cant be less than five                 |
|deleteMessage|This is a `true` or `false`. If this is true then the message created in the discord channel will be deleted when the stream is finished                |
|pinMessage|This is a `true` or `false`. If this is true then the bot pine the message in the discord channel. Bot would need extra permissions for this              |
|discordMessage  |Message to be sent along with the embed e.g. "Destiny is now live at <https://www.destiny.gg/bigscreen>. Check <#291758537808412690> for all the deets."|

