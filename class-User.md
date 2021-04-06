# class User
class User represents a polytoria user, given a unique ID.

## class methods:
* `static User MostActiveUser(User[] users)` - returns the `User` object from the given list with the most recent `date_last_seen` property
* `static User GetUserById(int id)` - returns the `User` object that has the same `id` property as the given parameter
* `static User GetUserByUsername(string username)` - returns the `User` object that has the same `username` property as the given parameter
* `static UserProto[] GetUserProtoFriends(int mainUserId)` - returns an array of `UserProto` objects corresponding to the given player by id. Fastest way to get friends array.