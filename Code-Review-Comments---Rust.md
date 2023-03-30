# Code Review Comments/Preferences for mSupply Rust Code

## Run Clippy
Installing and running clippy can help identify a lot of common rust style issues, see https://github.com/rust-lang/rust-clippy

Unfortunately, a lot of our code doesn't follow clippy style guides right now, so it can be hard to identify where your code represented amongst other errors.

The list of clippy lints can be found here:
https://rust-lang.github.io/rust-clippy/master/index.html

## Prefer `.to_string()`
When working with strings in rust, there's a number of ways to convert a `str` value into a Owned String.

Given this code:
`let hello = "Hello World";`

We prefer using
```
let hello = hello.to_string();
``` 

This is fast to type, is easy to read, and logically the easiest to follow for less experienced rust developers.

**Avoid** alternatives such as `let hello = hello.to_owned();` or `let hello = String::from(hello);`

## Record `modified_datetime` and `created_datetime` in database records

When investigating an issue, it is often helpful to see when a record was first created and when it was last modified.
For most records that can be updated (e.g. master_data records, user accounts, items, etc) `modified_datetime` and `created_datetime` should be recorded in the database.

## Record `user_id` in database records

When investigating an issue, it is often helpful to see who last modified a record.