## 1. Naming Conventions

Variables should have short and descriptive names. Getting names right will take time and practice. A common beginner’s mistake is to choose names that are overly long, like `user_first_name` instead of just `first_name`. But this is still better than the short and meaningless `fname`. We need to spend the time necessary to come up with good names, because that will make the code easier to read.

Different coding conventions apply to different entities. For example, class names should always be nouns that refer to the thing in the most short and precise manner possible (`User`, for example). Method names on the other hand should always be preceded by a verb (`getUsers`, for example).

At Lexys, we use the following naming conventions. There could be some exceptions, but they should always be carefully considered. Different programming languages have different preferred conventions, but the following conventions apply to most programming languages.

### Class

Name classes with the nouns. Just in case you are wondering what nouns are; they are words that refer to things. Like book or burger. If you want to create a class for user, the appropriate convention is to name it `User`; notice the singular. A class represents one entity, so we use a singular when naming it.

For classes, try to name them with just one word; the first letter always capitalized. If we need to have more than one word, use proper case; capitalizing the first letter of every word (`JobApplications`, for example). Avoid naming classes with more than two words as much as possible.

Examples of good class names: `User`, `Company`, `Job`, `RoleMaster`, `JobApplications`

### Variables

Name variables as descriptively as possible with nouns, but try to keep them short. Always use lower case for variable names; it is easier to type that way.

If you are writing a query that returns user records from a table, then the appropriate name for the object is `users`; preferably in plural because we are receiving more than one record. User singular if the query returns only one record. Avoid naming objects with generic names like `data`, because `data` could mean anything and is not very descriptive, whereas `users` is specific. `user_records`, on the other hand, would be redundant and long.

If a variable name needs two or three words, use snake case to chain them together. For example, `user_history` is an appropriate way to name an object with two words. As much as possible, avoid names longer than two words. If the object holds a Boolean value, precede it with a question like in the case of is_valid and set it to true or false.

Examples of good variable names: `users`, `transaction_log`, `session_history`, `is_valid`

### Methods

Name methods in the verb-noun style. For example, if you are writing a method to get user data, then name it `getUsers`. This way, it is clear to anyone what the method is doing. Similarly, if you want a method to remove a user, the appropriate name would be `removeUser`. Using the appropriate verb (the action we are taking) followed by a noun (on what entity) makes the code readable and clean.

For methods, camel case is the most appropriate, like `addCompany` because of the emphasis it gives to the entity on which we are performing an action.

Examples of good method names: `addJob`, `getUsers`, `generateReport`

### URLs

URLs should always be short and memorable; so it is important to pick short and readable names for HTML files and routes. As much as possible, name them with the appropriate noun in plural; `students` for example. If you must use more than one word, chain them together using a hyphen. For example, `live-classes` is a good name. Again, avoid names that have more than two words.

Never make the mistake of using underscore in routes or HTML filenames. They are easier to miss and make the link look clunky. Always prefer hyphens for readability.

Examples of good URL names: `user-history`, `login`, `logout`, `attendance-report`

### API

As

