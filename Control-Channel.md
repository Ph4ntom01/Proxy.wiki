# What is it about

Invite the new member to accept the server's terms of use by having him add a reaction, he will receive a role.

The default reaction is: :white_check_mark: `:white_check_mark:`

# How to use it

1. Don't use another bot to assign a role when a member joins the server.

2. Make sure Proxy's role is directly in the uppermost position.

3. Set the role to assign to the member by using `!defrole @role` or `!defrole roleID`.

4. Create a text channel, set your message (your rules, etc) and don't forget to specify the reaction that the member needs to add to your message.

5. Deny read messages permission from @everyone to all your channels except the channel your created at point 4.

6. Grant read messages permission from the default role (specified at point 2) to all your channels.

7. Set the control channel by using `!controlchan #channel` or `!controlchan channelID`

8. You are done ! Now the new members will only see one channel and have to accept the rules.