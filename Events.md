# Creating events with wafflebot
Wafflebot can help you set up events and tracking participants. This system has been designed with ctf teams and matches in mind, for maximum efficiency and convenience.

## How it works
After setting up an event (see below), wafflebots posts 2 messages: 
1. The announcement message<br>
![Announcement message](https://i.imgur.com/HjkqUuU.png)<br>
Just like a normal announcement message, however people may sign up by reacting. Easy stuff.<br><br>
2. The participants list<br>
![Participants list](https://i.imgur.com/JZbeln3.png)<br>
This is where the users that reacted on the announcement are listed. Also contains the event description again.<br><br>(Both screenshots feature my amazing [Discord dark theme](https://github.com/hallopiu/betterdiscord-dark-theme).)
## Setting up an event
### 1. Enabling the module
Before you get started, enable the event module: `!module on event`

### 2. Creating a new event
To start the setup process, do `!event`. Users with Administrator permissions or a role named `event manager` can do this.
From there on, follow the instruction messages step by step:<br><br>
You can cancel the process with `!cancel` at any time.<br>
For demonstration purposes, I will be creating a CTF match event here
1. **Event name**: Self explanatory, try to keep it short and use key words<br>
Example: `CTF Match`<br><br>
2. **Event description**: All details go here: time, date, rules, maps, etc.<br>
Example: 
```
ADV vs. TC
Saturday, June 30 @ 2pm EST

Maps: [...]
Rules:TBD
```
3. **Roles that may sign up**: Useful if you announce events in a global channel, but only want users with a specific roles to sign up.<br>
Variables: <br>``any``: No role limitation<br><br>
Example: `Member`<br><br>
4. **Announcement channel**: Where the announcement should be posted<br>
Variables:<br>
``here``: Use current channel<br><br>
Example: `#announcements`<br><br>
5. **Participants list channel**: Where the list of participants should be posted<br>
Variables:<br>
``here``: Use current channel<br><br>
Example: `here`<br><br>
6. **Annoucement tag roles**: Roles that should be tagged in the announcement message. Might want to only tag users with a Member role or something. Separate multiple roles with `,`<br>
Variables:<br>
`everyone`: Tag everyone<br>
`none`: Tag nobody<br><br>
Example: `Member`<br><br>
7. **Give role to players**: If you have a role for people that are participating in a match/event, enter the role name here and they'll receive it when they choose to participate in the event automatically.<br>
Variables:<br>
`none`: No role will be given<br><br>
Example: `playing in match`<br><br>
8. **Sign-up emoji**: What emoji to react with to participate.<br>
Variables:<br>
`none`: Don't use an emoji - this won't allow users to participate<br><br>
Example: `✅`<br><br>
9. **Reject emoji**: What emoji to react with if you don't participate. This is useful to have if you also want to know who can't participate, rather than just knowing who can.<br>
Variables:<br>
`none`: Don't use an emoji<br><br>
Example: `❌`<br><br>
10. **Double check everything**: wafflebot will show you a summary of the created event for you to double checking everything.<br>
If everything is ok - `!confirm`<br>
If you messed up - `!cancel`

<br><br><br>

Feel free to pm me if you need help.<br>
_Love and waffles!_