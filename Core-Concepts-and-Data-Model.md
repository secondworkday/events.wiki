# The core concepts of SWD Events

* [Tenant](#tenant)
* [User](#user)
* [Event](#event)
* [EventSession](#eventsession)
* [ParticipantGroup](#participantgroup)
* [Participant](#participant)
* [EventParticipant](#eventparticipant)

## Tenant

A `Tenant` is one paying customer, or one group of users.

_Ex. Assistance League Eastside is a tenant._

_Ex. The Greenville Soccer Club is a tenant._

**Tenant Properties**
* `ID` - a unique identifier for this object
* `Address` - add address that includes an address1, address2, city, state, and zip code
* `Website` - description coming soon
* `ClientSettings` - description coming soon

## User

A `User` has an account and can sign in to the app.  Some users have credentials (i.e. an email and password) while others may be able to sign in with just a special link or access code.

_Ex. Jane the System Admin is a user, Cindy the Event Manager is a user, and Jerry the Volunteer is a user.  Tommy the Participant is not necessarily a user, even though he is a person in real life.  If he cannot sign in and use the app in some way, shape, or form then he is not a user._

**User Properties**
* `ID` - a unique identifier for this object
* `Title` - description coming soon
* `Organization` - description coming soon
* `Address` - add address that includes an address1, address2, city, state, and zip code
* `Phone` - description coming soon

## Event

An `Event` is a series of one or more sessions.

_Ex. If a tenant is going to host three nights of shopping in the Fall of 2016, they should create a "Fall 2016" event and add all three nights to the event._

**Event Properties**
* `ID` - a unique identifier for this object
* `CreatedTimestamp` - a UTC date and time when this object was created
* `LastModifiedTimestamp` - a UTC date and time when this object was last modified, either by a user or by the system
* `Name` - description coming soon
* `Overview` - description coming soon
* `Sponsor` - description coming soon
* `Budget` - description coming soon
* `ParticipantGoal` - description coming soon
* `ParticipantCapacity` - description coming soon

## EventSession

An `EventSession` refers to a single session that occurs within an `Event`.

_Ex. A team might host a shopping night at a Fred Meyer store on October 1, 2016.  That would be one EventSession, or just "session" for short, and it would be part of the Fall 2016 event._

**EventSession Properties**
* `ID` - a unique identifier for this object
* `CreatedTimestamp` - a UTC date and time when this object was created
* `LastModifiedTimestamp` - a UTC date and time when this object was last modified, either by a user or by the system
* `Name` - description coming soon
* `Overview` - description coming soon
* `Location` - description coming soon
* `StartDate` - description coming soon
* `EndDate` - description coming soon
* `CheckInOpen` - description coming soon
* `ParticipantGoal` - description coming soon
* `ParticipantCapacity` - description coming soon
* `EventID` - description coming soon

## ParticipantGroup

A `ParticipantGroup` is simply a logical grouping of `Participants`.

_Ex. All of the students who go to East Lake Elementary would be part of the same ParticipantGroup, which would be called "East Lake Elementary" and would represent the school._

_Ex. All of the players who are on the Alien Invaders soccer team would be part of the same ParticipantGroup, which would be called "Alien Invaders" and would represent the team._

**ParticipantGroup Properties**
* `ID` - a unique identifier for this object
* `CreatedTimestamp` - a UTC date and time when this object was created
* `LastModifiedTimestamp` - a UTC date and time when this object was last modified, either by a user or by the system
* `Name` - description coming soon
* `ContactName` - description coming soon
* `Overview` - description coming soon
* `BadgeName` - description coming soon

## Participant

A `Participant` is a person who may attend a `Session` during an `Event`.

_Ex. A student is typically a participant.  They might not yet be assigned to a shopping night, but once they are assigned then they become an "EventParticipant" instead of just a "Participant."_

**Participant Properties**
* `ID` - a unique identifier for this object
* `CreatedTimestamp` - a UTC date and time when this object was created
* `LastModifiedTimestamp` - a UTC date and time when this object was last modified, either by a user or by the system
* `FirstName` - description coming soon
* `LastName` - description coming soon
* `Gender` - description coming soon
* `ParticipantGroupID` - description coming soon

## EventParticipant

A `EventParticipant` is a person who is expected to attend or has attended a `Session`.  By definition, an `EventParticipant` must have been assigned to a `Session` in an `Event`.

_Ex. A student who is signed up to attend a shopping night is an EventParticipant.  A student who has a record in the system but has not been assigned to any specific event is just a Participant._

**EventParticipant Properties**
* `ID` - a unique identifier for this object
* `ParticipantID` - description coming soon
* `CreatedTimestamp` - a UTC date and time when this object was created
* `LastModifiedTimestamp` - a UTC date and time when this object was last modified, either by a user or by the system
* `FirstName` - the first name of the EventParticipant (Ex. 'Jane')
* `LastName` - the last name of the EventParticipant (Ex. 'Smith')
* `Gender` - the gender of the EventParticipant (Ex. 'M' or 'F')
* `Grade` - the grade (in school) of the EventParticipant (Ex. 1, 2, or 3)
* `CheckInTimestamp` - a UTC date and time describing when this EventParticipant was officially checked in to the EventSession
* `CheckOutTimestamp` - a UTC date and time describing when this EventParticipant was officially checked out of the EventSession
* `DonationLimit` - the amount of money allotted for this EventParticipant
* `DonationAmount` - the amount of money actually given to this EventParticipant during the EventSession
* `EventID` - the Event to which this EventParticipant is assigned
* `EventSessionID` - the EventSession to which this EventParticipant is assigned