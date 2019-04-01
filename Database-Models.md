Below is a list of database models currently in the application, with some brief descriptions as to what they are.

A database model is basically just a database table that our API allows you to modify in certain ways.

The specific API endpoints per model will be in the wiki pages for the model's name (i.e. if you're working on events, check the **Event** page). There will also be specific info on each model's fields, and potentially some example usage scenarios with `fetch()` in JavaScript.

### Owner
Represents a person who owns a lock. Owners are basically the primary users of our system. Each owner can own a lock, or they can be just registered in our system without any locks.

### Lock
Represents a lock system. Each lock has exactly one **Owner** associated with it.

### Visitor
Represents a non-owner of a lock. Examples of this might be visitors you want to temporarily authenticate, or people you want to register permanently for access to your lock.

### VisitorImage
Represents a visitor of a lock. 