Below is a list of database models currently in the application, with some brief descriptions as to what they are.

A database model is basically just a database table that our API allows you to modify in certain ways.

The specific API endpoints per model will be in the wiki pages for the model's name (i.e. if you're working on events, check the **Event** page). There will also be specific info on each model's fields.

_Note: A lot of endpoints require authentication in order to access them. See the **Authentication** and **Making API Calls** pages for more info on what to add to your requests to make authentication work._

### Owner
Represents a person who owns a lock. Owners are basically the primary users of our system. Each owner can own a lock, or they can be just registered in our system without any locks.

### Lock
Represents a lock system. Each lock has exactly one **Owner** associated with it.

### Visitor
Represents a non-owner of a lock. Examples of this might be visitors you want to temporarily authenticate, or people you want to register permanently for access to your lock.

### VisitorImage
Represents an image of a **Visitor**. Basically just logs a sequence of bytes (representing an image), along with a file extension and timestamp of when the picture was taken.


### Permission
Represents the allowed permissions for a **Visitor** for a given **Lock**. Controls general access parameters that can be retrieved if/when a visitor tries to unlock the door.


### Event
Represents a generic event happening around a **Lock**. Includes a timestamp and event type code.


### TempAuth
Represents a temporary authentication code given to a **Visitor** for a **Lock**. This code is randomly generated, and expires after 24 hours. See the **TempAuth** page for details on how exactly the database handles expiring codes and random authentication code generation.