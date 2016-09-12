# Presentation

The oae-jitsi module is in charge of a new type of resource in OAE : meetings. A meeting is an object representing a room in which people can connect and make a videoconference. To do so, it uses a Jitsi server.
You can find more information on Jitsi [here](https://jitsi.org/).

# Tables required

The oae-jitsi module requires one additional table in Apache Cassandra, names "MeetingsJitsi". It's goal is to save a meeting in database. The creation of this table is made by the file [init.js](https://github.com/Orodan/oae-jitsi/blob/master/lib/init.js).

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

# Functionalities

The oae-jitsi module allow you to create a new meeting, to manage it's access (add, update or delete members and managers), to retrieve and to delete it. All of these functionalities are exposed through a Rest api you can find [here](https://github.com/Orodan/oae-jitsi/blob/master/lib/rest.js).

# Organization

Functionalities in an Hilary module are organized with the following pattern :
* A [rest.js](https://github.com/Orodan/oae-jitsi/blob/master/lib/rest.js) file defines all the rest endpoints the module exposes.
* A [api.js](https://github.com/Orodan/oae-jitsi/blob/master/lib/api.js) file defines all the api functions that are called through the Rest api.
* A [dao.js](https://github.com/Orodan/oae-jitsi/blob/master/lib/internal/dao.js) file defines all the low-level functions that are called by the module api to interact with the database.

# Configuration

You can configure two things in the oae-jitsi module :
* the default visibility when you create a new meeting.
* the address to communicate with a Jitsi server. By default, it will communicate with the jitsi server you can find at https://meet.jit.si/.

This configuration is accessible at the [meeting.js](https://github.com/Orodan/oae-jitsi/blob/master/config/meeting.js) file, in the [config](https://github.com/Orodan/oae-jitsi/tree/master/config) folder.

# Activities

Many actions of the user about meetings will generate an activity. You can find all the events referenced and all the activities generated in the [constants.js](https://github.com/Orodan/oae-jitsi/blob/master/lib/constants.js) file.
The events are fired most of the time when an api function finished it's job. How to listen to these events and how are configured the activities are defined in the [activity.js](https://github.com/Orodan/oae-jitsi/blob/master/lib/activity.js) file.

# Meetings library

Every user and group have their own meetings library. It allows to distinguish meetings from other resources like 
a link or a text document for example.
You can find how the library is defined in the [library.js](https://github.com/Orodan/oae-jitsi/blob/master/lib/library.js) file.

# Meetings search

To finish, every time a meeting is created or updated one way or another, it is indexed. This way, you can look for meetings using key words. You can find the corresponding code in the [search.js](https://github.com/Orodan/oae-jitsi/blob/master/lib/search.js) file.

# Tests

The oae-jitsi module has some unit tests to make sure everything is functional.
To launch them, you need to be in the root directory of Hilary and write

`grunt test-module:oae-jitsi`

Your terminal will then display all the tests processed and it should end with no errors.
If you want to take a look at the tests, they are all defined in the [tests](https://github.com/Orodan/oae-jitsi/tree/master/tests) folder.
