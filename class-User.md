# class User
class User represents a polytoria user, given a unique ID.

## class methods:
* `static User MostActiveUser(User[] users)` - returns the `User` object from the given list with the most recent `date_last_seen` property
* `static User GetUserById(int id)` - returns the `User` object that has the same `id` property as the given parameter
* `static User GetUserByUsername(string username)` - returns the `User` object that has the same `username` property as the given parameter
* `static UserProto[] GetUserProtoFriends(int mainUserId)` - returns an array of `UserProto` objects corresponding to the given player by id. Fastest way to get friends array.
* `static User[] GetUserFriends(int mainUserId)` - returns an array of `User` objects containing the player's friends found by user id. (Takes a lot of time for bigger lists.)
* `static User GetUserFromUserProto(UserProto user)` - returns an `User` objects that corresponds to the `UserProto` object of the same user.
* `static UserAppearance GetUserAppearance(int userId)` - returns an `UserAppearance` object that corresponds to the given user, got by user id.
* `User NextUser([int incr = 1])` - returns a `User` object with an ID that equals current user's id + incr variable, which is 1 by default

## class properties:
* `public int id { get; protected set; }` - property containing user's id, derived from `UserProto` class.
* `public string username { get; protected set; }` - property containing user's name as displayed at the profile page, derived from `UserProto` class.
* `string description { get; private set; }` - property containing user's custom description.
* `string avatar_hash { get; private set; }` - property containing user's avatar hash which is used to display user's avatar image.
* `string rank { get; private set; }` - property containing user's rank in the polytoria hierarchy. Possible values are `ADMINISTRATOR`, * * `ASSET_UPLOADER`, `DEFAULT`.
* `string membership { get; private set; }` - property containing user's membership type. Possible values are `NONE`, `PRO_UNLIMITED`, `PRO`.
* `int time_joined { get; private set; }` - property containing user's join date and time stored in unix time format.
* `int last_seen { get; private set; }` - property containing user's last site registered session stored in unix time format.
* `DateTime date_joined { get; private set; }` - property containing user's join date stored in c#'s `DateTime` object
* `DateTime date_last_seen { get; private set; }` - property containing user's last registered site session stored in c#'s `DateTime` object
* `int trade_value { get; private set; }` - property containing user's net worth as displayed at the site. Summary of player's assets' value properties.

## class usage examples:
* Get a most active friend of the given user: 
```cs
User.MostActiveUser(User.GetUserByUsername("Beriff").GetUserFriends())
```
* Get a name of given user's shirt:
```cs
User.GetUserByUsername("Beriff").GetUserAppearance().GetShirt().name
```