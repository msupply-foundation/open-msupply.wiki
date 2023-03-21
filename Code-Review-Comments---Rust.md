# Code Review Comments/Preferences
For our rust code, we recommend reviewing the clippy Lint list
https://rust-lang.github.io/rust-clippy/master/index.html


## Prefer `.to_string()`
When working with strings in rust, there's a number of ways to convert a `str` value into a Owned String.

Given this code:
`let hello = "Hello World";`

You could convert `hello` to a owned string with
`let hello = hello.to_owned();`
or 
`let hello = String::from(hello);`

However we prefer using
```
let hello = hello.to_string();
``` 
This is fast to type, is easy to read, and logically the easiest to follow for less experienced rust developers.