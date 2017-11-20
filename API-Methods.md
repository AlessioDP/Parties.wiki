This page is dedicated to explain how `PartiesAPI` methods work.

You can find relative methods with the documentation **[into the source code](../blob/master/api/src/main/java/com/alessiodp/partiesapi/interfaces/PartiesAPI.java)**.

When you call a method that edits the player, or the party, automatically will be called the `updateParty` method to save the new data into the database. (You don't have to care about data saving)

<br>

## Status class
Some methods return a `Status` class, that exist to give a specific callback for the developer.

`Status` is a simple `enum` that contains the callback of a method, you can read about every value **[here](../blob/master/api/src/main/java/com/alessiodp/partiesapi/enums/Status.java)**.
