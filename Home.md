## How guildies are entered and mapped in the database.

1. A list of active members (family names and character names) are retrieved from the website.

2. If a database entry does not exist for family name, one is created.

3. Gets a list of Discord users with the @Guildies role.

4. List is iterated, display names are split at the first occurence of space or (. Assuming the first word of a user's display name is their family name: before: Voytek (Woitke), after: Voytek. re.split('\s+|\(+', guildie.display_name)[0]

5. Database query for an entry with the family name from last step. If exists: entry is updated with the guildie's Discord User ID. If an entry cannot be found, the family name is written to lostmembers.txt (temp)

6. The database entry for this guildie now looks like: 
    Family Name|Discord User ID   |Node War Participation|Guild Mission Participation|RSVP Status|Characters
    Voytek     |144359371999019008|NULL                  |NULL                       |NULL       |["Woitke"]

* Guildies with display names that do not have family first simply have to enter the command: !linknames family_name which links their discord user id to the family name they entered with the command.
* Members are removed from the database when: A) Their @Guildie role is removed or B) Their website profile is deactivated/deleted.