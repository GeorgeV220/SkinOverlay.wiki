# Permissions

### Base Commands:

- Vote: voterewards.vote
- FakeVote: voterewards.fakevote
- Hologram: voterewards.hologram
- Rewards: voterewards.rewards
- VoteParty: 
- - VoteParty basic command: voterewards.voteparty
- - VoteParty give crate: voterewards.voteparty.give
- - VoteParty start: voterewards.voteparty.start
- - VoteParty claim crate: voterewards.voteparty.claim
- VoteRewards: voterewards.basic
- Votes: voterewards.votes
- VoteTop: voterewards.votetop

### Other:

- Updater: voterewards.updater

### Rewards based permissions:
in your config you have this section:
```yaml
Rewards:
  # Permission based rewards (eg: voterewards.permission.starter , voterewards.permission.vip )
  Permission:
    starter:
      commands:
        - 'give %player% minecraft:nether_star 50'
        - 'eco give %player% 5000'
    vip:
      commands:
        - 'eco give %player% 10000'
        - 'give %player% minecraft:nether_star 100'
````
If you want to give a player rewards from the starter section then you will give him the permission:
voterewards.permission.starter  
#### CAUTION!!  
If a group inherits permissions from another group and you want, for example, the Member group to have the starter and the VIP to have the vip,  
you must deny the starter permission to the VIP depending on the group plugin you have.  
For example if you want to deny the starter permission in **[GroupManager](https://www.spigotmc.org/resources/groupmanager.38875/)** you will add it like this on VIP group: `-voterewards.permission.starter`
