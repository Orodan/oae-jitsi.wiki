# Presentation

The oae-jitsi module is in charge of a new type of resource in OAE : meetings. A meeting is an object representing a room in which people can connect and make a videoconference.

# Tables required

The oae-jitsi module requires one additional table in Apache Cassandra, names "MeetingsJitsi". It's goal is to save a meeting in database. The creation of this table is made by the file "init.js".

# Model

A meeting is described by the following model : 

```javascript
{
    {Tenant}  tenant         The tenant to which the meeting belongs
    {String}  id             The resource id of the meeting
    {String}  createdBy      The id of the user who created the meeting
    {String}  displayName    The display name of the meeting
    {String}  description    The description of the meeting
    {Boolean} chat           True if the meeting chat should be activated by default
    {Boolean} contactList    True if the meeting contact list should be activated by default
    {String}  visibility     The visibility of the meeting
    {Number}  created        The timestamp (millis since epoch) that the meeting was created
    {Number}  lastModified   The timestamp (millis since epoch) that the meeting was last modified
    {String}  profilePath    The path to access the meeting
    {String}  resourceType   The resource type of the meeting
}
```

# Functionality

# Configuration

# Activities

# Meetings library



