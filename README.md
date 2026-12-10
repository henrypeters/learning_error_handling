# Error Handling in Rust: A Teaching Guide

> A complete lesson guide for teaching error handling in Rust, from `panic!` to custom error types.
> Each section has an explanation, runnable code, talking points and exercises.

---

## Table of Contents

1. [Lesson Overview](#1-lesson-overview)
2. [Why Error Handling Matters](#2-why-error-handling-matters)
3. [Two Kinds of Errors](#3-two-kinds-of-errors)
4. [Unrecoverable Errors: `panic!`](#4-unrecoverable-errors-panic)
5. [Recoverable Errors: `Result<T, E>`](#5-recoverable-errors-resultt-e)
6. [Handling a `Result` with `match`](#6-handling-a-result-with-match)
7. [Shortcuts: `unwrap` and `expect`](#7-shortcuts-unwrap-and-expect)
8. [Propagating Errors](#8-propagating-errors)
9. [The `?` Operator](#9-the--operator)
10. [`Option<T>` and How It Relates to `Result`](#10-optiont-and-how-it-relates-to-result)
11. [Useful Methods (Combinators)](#11-useful-methods-combinators)
12. [Returning `Result` from `main`](#12-returning-result-from-main)
13. [Custom Error Types](#13-custom-error-types)
14. [Converting Errors with `From`](#14-converting-errors-with-from)
15. [`Box<dyn Error>`: The Quick Catch-All](#15-boxdyn-error-the-quick-catch-all)
16. [Ecosystem Crates: `thiserror` and `anyhow`](#16-ecosystem-crates-thiserror-and-anyhow)
17. [When to Panic vs. When to Return `Result`](#17-when-to-panic-vs-when-to-return-result)
18. [Common Mistakes](#18-common-mistakes)
19. [Mini Project: Config File Parser](#19-mini-project-config-file-parser)
20. [Exercises](#20-exercises)
21. [Exercise Solutions](#21-exercise-solutions)
22. [Quiz](#22-quiz)
23. [Cheat Sheet](#23-cheat-sheet)
24. [Further Reading](#24-further-reading)

---

## 1. Lesson Overview

### Learning objectives

By the end of this lesson, students should be able to:

- Explain the difference between **recoverable** and **unrecoverable** errors
- Use `panic!` and know when it is appropriate
- Read, create and handle `Result<T, E>` values
- Use `match`, `unwrap`, `expect` and `if let` on results
- Propagate errors with the `?` operator
- Convert between `Option` and `Result`
- Write their own error types and implement `Display`, `Error` and `From`
- Choose between `Box<dyn Error>`, custom enums, `thiserror` and `anyhow`

### Prerequisites

Students should already know:

- Variables, functions and control flow
- Structs and enums
- `match` expressions
- `Option<T>` (at least the basics)
- Ownership and references

### Suggested timing (about 3 hours)

| Block | Sections | Time |
|-------|----------|------|
| Introduction and motivation | 2–4 | 20 min |
| `Result` basics | 5–7 | 30 min |
| Propagation and `?` | 8–9 | 30 min |
| ☕ Break | | 10 min |
| `Option`, combinators, `main` | 10–12 | 25 min |
| Custom errors and `From` | 13–15 | 30 min |
| Crates and best practices | 16–18 | 15 min |
| Mini project and exercises | 19–20 | 30+ min |

### Setup

```bash
cargo new error_handling_demo
cd error_handling_demo
cargo run
```

Students can also use the online playground: <https://play.rust-lang.org>

---

## 2. Why Error Handling Matters

Start the lesson with a question for the class:

> **"What should a program do when something goes wrong?"**

Collect answers. Examples of things that go wrong:

- A file doesn't exist
- The user types `"abc"` when we expect a number
- The network is down
- We divide by zero
- We access index 10 of a list with 3 items

### How other languages handle errors

| Language | Approach | Problem |
|----------|----------|---------|
| C | Return codes (`-1`, `NULL`) | Easy to forget to check |
| Java, Python, JS | Exceptions (`try/catch`) | Invisible: a function's signature doesn't tell you it can fail |
| Go | Returns `(value, err)` | Easy to ignore `err` |
| **Rust** | **`Result<T, E>` type** | **The compiler forces you to deal with it** |

### 🗣️ Key talking point

> In Rust, **errors are values**. A function that can fail says so **in its type signature**.
> You cannot accidentally use the result of a failed operation, because the compiler won't let you.

```rust
// You can tell from the signature alone that this can fail:
fn read_username() -> Result<String, std::io::Error>
```

---

## 3. Two Kinds of Errors

Rust divides errors into two categories:

| | Unrecoverable | Recoverable |
|---|---|---|
| **What it is** | A bug, or a state that should never happen | An expected failure that can be handled |
| **Examples** | Index out of bounds, broken invariant | File not found, invalid user input |
| **Rust tool** | `panic!` | `Result<T, E>` |
| **What happens** | Program stops (the thread unwinds) | Caller decides what to do |

### 🗣️ Analogy for students

- **Recoverable**: You go to a shop and it's closed. You go to another shop. 🏪
- **Unrecoverable**: You find out your car has no engine. You can't just keep driving. 🚗💥

---

## 4. Unrecoverable Errors: `panic!`

### 4.1 Calling `panic!` directly

```rust
fn main() {
    println!("Before the panic");
    panic!("Something went terribly wrong!");
    // println!("This never runs");
}
```

**Output:**

```text
Before the panic
thread 'main' panicked at src/main.rs:3:5:
Something went terribly wrong!
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
```

### 4.2 Panics caused by bugs

```rust
fn main() {
    let numbers = vec![1, 2, 3];
    let x = numbers[99]; // panics: index out of bounds
    println!("{x}");
}
```

```text
thread 'main' panicked at src/main.rs:3:20:
index out of bounds: the len is 3 but the index is 99
```

### 4.3 Backtraces

Show students how to find where a panic came from:

```bash
RUST_BACKTRACE=1 cargo run
```

### 4.4 Other macros that panic

| Macro | Use |
|-------|-----|
| `panic!("msg")` | General panic |
| `unreachable!()` | Code that should never run |
| `todo!()` | Code not written yet (handy while developing) |
| `unimplemented!()` | Feature deliberately left out |
| `assert!(cond)` | Panic if the condition is false |
| `assert_eq!(a, b)` | Panic if `a != b` |

```rust
fn get_discount(level: u8) -> f64 {
    match level {
        1 => 0.05,
        2 => 0.10,
        3 => 0.20,
        _ => unreachable!("level is validated before calling this"),
    }
}

fn future_feature() -> i32 {
    todo!("finish this next week")
}
```

### 🗣️ Talking point

> `panic!` is for **bugs**, not for normal failures. If a user can cause it by typing something wrong, it should **not** be a panic.

---

## 5. Recoverable Errors: `Result<T, E>`

### 5.1 The definition

`Result` is a normal enum from the standard library:

```rust
enum Result<T, E> {
    Ok(T),   // success, holds a value of type T
    Err(E),  // failure, holds an error of type E
}
```

- `T` = the type of the **success** value
- `E` = the type of the **error** value

`Result`, `Ok` and `Err` are in the prelude, so there's nothing to import.

### 5.2 Functions from the standard library that return `Result`

```rust
use std::fs::File;

fn main() {
    let result = File::open("hello.txt");
    // result has type Result<File, std::io::Error>
}
```

```rust
fn main() {
    let good: Result<i32, _> = "42".parse::<i32>();  // Ok(42)
    let bad: Result<i32, _> = "abc".parse::<i32>();  // Err(ParseIntError)

    println!("{:?}", good);  // Ok(42)
    println!("{:?}", bad);   // Err(ParseIntError { kind: InvalidDigit })
}
```

### 5.3 Writing your own function that returns `Result`

```rust
fn divide(a: f64, b: f64) -> Result<f64, String> {
    if b == 0.0 {
        Err(String::from("Cannot divide by zero"))
    } else {
        Ok(a / b)
    }
}

fn main() {
    println!("{:?}", divide(10.0, 2.0)); // Ok(5.0)
    println!("{:?}", divide(10.0, 0.0)); // Err("Cannot divide by zero")
}
```

### 🧪 Quick class activity

Ask students: *"What should the return type of each of these functions be?"*

1. A function that gets a user's age from a string → `Result<u32, ParseIntError>`
2. A function that reads a file's contents → `Result<String, io::Error>`
3. A function that adds two numbers → `i32` (it can't fail, so no `Result`)

---

## 6. Handling a `Result` with `match`

### 6.1 Basic `match`

```rust
fn main() {
    let input = "42";

    match input.parse::<i32>() {
        Ok(number) => println!("Got the number: {number}"),
        Err(e) => println!("Failed to parse: {e}"),
    }
}
```

### 6.2 Doing different things for different errors

```rust
use std::fs::File;
use std::io::ErrorKind;

fn main() {
    let file = match File::open("hello.txt") {
        Ok(file) => file,
        Err(error) => match error.kind() {
            ErrorKind::NotFound => match File::create("hello.txt") {
                Ok(fc) => fc,
                Err(e) => panic!("Problem creating the file: {e:?}"),
            },
            other => panic!("Problem opening the file: {other:?}"),
        },
    };

    println!("File ready: {:?}", file);
}
```

### 🗣️ Talking point

> This works, but it's deeply nested and hard to read. The rest of this lesson shows how to make it **much** cleaner.

### 6.3 `if let`: when you only care about one case

```rust
fn main() {
    let result = "123".parse::<i32>();

    if let Ok(n) = result {
        println!("Parsed {n}");
    }

    if let Err(e) = "xyz".parse::<i32>() {
        println!("Error: {e}");
    }
}
```

### 6.4 `let ... else`: get the value or leave early

```rust
fn print_double(input: &str) {
    let Ok(n) = input.parse::<i32>() else {
        println!("'{input}' is not a number");
        return;
    };
    println!("{} doubled is {}", n, n * 2);
}

fn main() {
    print_double("21");
    print_double("hello");
}
```

---

## 7. Shortcuts: `unwrap` and `expect`

### 7.1 `unwrap()`

Gives you the `Ok` value, and **panics** on `Err`.

```rust
fn main() {
    let n: i32 = "42".parse().unwrap();     // n = 42
    let m: i32 = "oops".parse().unwrap();   // PANIC!
}
```

```text
thread 'main' panicked at src/main.rs:3:33:
called `Result::unwrap()` on an `Err` value: ParseIntError { kind: InvalidDigit }
```

### 7.2 `expect("message")`

Works like `unwrap`, but you choose the panic message. **Prefer this over `unwrap`.**

```rust
use std::fs::File;

fn main() {
    let f = File::open("config.toml")
        .expect("config.toml should exist in the project root");
}
```

### 7.3 When are `unwrap`/`expect` OK to use?

| ✅ Acceptable | ❌ Avoid |
|---|---|
| Quick prototypes and examples | Library code |
| Tests | Handling user input |
| When you **know** it can't fail (explain why in the `expect` message) | Network and file operations in production |

```rust
// OK: this literal is always a valid IP address
let home: std::net::IpAddr = "127.0.0.1"
    .parse()
    .expect("hardcoded IP address should be valid");
```

### 🗣️ Talking point

> Write the `expect` message as **what you expected to be true**, not just "failed".
> ✅ `expect("env var DATABASE_URL should be set")`
> ❌ `expect("error")`

---

## 8. Propagating Errors

Often a function shouldn't handle an error itself. It should **pass it up** to the caller, who knows better what to do.

### 8.1 The long way, with `match`

```rust
use std::fs::File;
use std::io::{self, Read};

fn read_username_from_file() -> Result<String, io::Error> {
    let file_result = File::open("username.txt");

    let mut file = match file_result {
        Ok(file) => file,
        Err(e) => return Err(e),  // pass the error up
    };

    let mut username = String::new();

    match file.read_to_string(&mut username) {
        Ok(_) => Ok(username),
        Err(e) => Err(e),         // pass the error up
    }
}

fn main() {
    match read_username_from_file() {
        Ok(name) => println!("Hello, {name}!"),
        Err(e) => println!("Couldn't read username: {e}"),
    }
}
```

### 🗣️ Talking point

> Notice the pattern: *"if it's `Ok`, unwrap it; if it's `Err`, return it."* That pattern is so common that Rust has a single character for it...

---

## 9. The `?` Operator

### 9.1 Same function, with `?`

```rust
use std::fs::File;
use std::io::{self, Read};

fn read_username_from_file() -> Result<String, io::Error> {
    let mut file = File::open("username.txt")?;
    let mut username = String::new();
    file.read_to_string(&mut username)?;
    Ok(username)
}
```

### 9.2 What `?` does

```rust
let value = some_result?;
```

is (roughly) the same as:

```rust
let value = match some_result {
    Ok(v) => v,
    Err(e) => return Err(From::from(e)),  // note the From::from conversion!
};
```

Draw this on the board:

```text
          ┌──────────────┐
          │ some_result? │
          └──────┬───────┘
          Ok(v)  │  Err(e)
        ┌────────┴────────┐
        ▼                 ▼
  continue with v    return Err(e.into())
                     from the function
```

### 9.3 Chaining with `?`

```rust
use std::fs::File;
use std::io::{self, Read};

fn read_username_from_file() -> Result<String, io::Error> {
    let mut username = String::new();
    File::open("username.txt")?.read_to_string(&mut username)?;
    Ok(username)
}
```

### 9.4 Even shorter: the standard library helper

```rust
use std::fs;
use std::io;

fn read_username_from_file() -> Result<String, io::Error> {
    fs::read_to_string("username.txt")
}
```

### 9.5 ⚠️ Where `?` can be used

`?` only works inside a function whose return type is compatible: `Result`, `Option`, or another type that implements `FromResidual`.

```rust
use std::fs::File;

fn main() {
    let f = File::open("hello.txt")?;  // ❌ ERROR: main returns ()
}
```

```text
error[E0277]: the `?` operator can only be used in a function that returns
              `Result` or `Option` (or another type that implements `FromResidual`)
```

### 9.6 A real example: adding numbers from strings

```rust
use std::num::ParseIntError;

fn add_strings(a: &str, b: &str) -> Result<i32, ParseIntError> {
    let x: i32 = a.trim().parse()?;
    let y: i32 = b.trim().parse()?;
    Ok(x + y)
}

fn main() {
    println!("{:?}", add_strings("10", "32"));   // Ok(42)
    println!("{:?}", add_strings("10", "abc"));  // Err(ParseIntError { kind: InvalidDigit })
}
```

---

## 10. `Option<T>` and How It Relates to `Result`

### 10.1 Quick review

```rust
enum Option<T> {
    Some(T),  // there is a value
    None,     // there is no value
}
```

| Type | Meaning | Use when |
|------|---------|----------|
| `Option<T>` | "maybe a value" | Missing is normal and needs no explanation |
| `Result<T, E>` | "a value, or an error saying why not" | You need to say **why** it failed |

### 10.2 `?` works with `Option` too

```rust
fn first_char_uppercase(s: &str) -> Option<char> {
    let c = s.chars().next()?;  // returns None early if the string is empty
    Some(c.to_ascii_uppercase())
}

fn main() {
    println!("{:?}", first_char_uppercase("hello")); // Some('H')
    println!("{:?}", first_char_uppercase(""));      // None
}
```

> ⚠️ You can't mix them directly: `?` on an `Option` won't work in a function returning `Result`, and the other way round. Convert first (see below).

### 10.3 Converting between `Option` and `Result`

```rust
fn main() {
    // Option -> Result
    let maybe: Option<i32> = None;
    let r: Result<i32, &str> = maybe.ok_or("no value present");
    println!("{:?}", r); // Err("no value present")

    // ok_or_else builds the error only when it's needed
    let r2: Result<i32, String> = Some(5).ok_or_else(|| format!("missing"));
    println!("{:?}", r2); // Ok(5)

    // Result -> Option (the error is thrown away)
    let o: Option<i32> = "42".parse::<i32>().ok();
    println!("{:?}", o); // Some(42)

    let e: Option<std::num::ParseIntError> = "x".parse::<i32>().err();
    println!("{:?}", e.is_some()); // true
}
```

### 10.4 Practical example

```rust
use std::collections::HashMap;

fn get_user_age(users: &HashMap<&str, &str>, name: &str) -> Result<u32, String> {
    let age_str = users
        .get(name)
        .ok_or(format!("user '{name}' not found"))?;     // Option -> Result

    age_str
        .parse::<u32>()
        .map_err(|e| format!("invalid age for '{name}': {e}"))
}

fn main() {
    let mut users = HashMap::new();
    users.insert("alice", "30");
    users.insert("bob", "not-a-number");

    println!("{:?}", get_user_age(&users, "alice"));   // Ok(30)
    println!("{:?}", get_user_age(&users, "bob"));     // Err("invalid age for 'bob': ...")
    println!("{:?}", get_user_age(&users, "carol"));   // Err("user 'carol' not found")
}
```

---

## 11. Useful Methods (Combinators)

These methods let you work with a `Result` **without** writing a `match` every time.

### 11.1 Getting the value out

| Method | On `Ok(v)` | On `Err(e)` |
|--------|-----------|-------------|
| `unwrap()` | `v` | panic |
| `expect(msg)` | `v` | panic with `msg` |
| `unwrap_or(default)` | `v` | `default` |
| `unwrap_or_else(\|e\| ...)` | `v` | result of the closure |
| `unwrap_or_default()` | `v` | `T::default()` (e.g. `0`, `""`) |

```rust
fn main() {
    let a: i32 = "5".parse().unwrap_or(0);         // 5
    let b: i32 = "x".parse().unwrap_or(0);         // 0
    let c: i32 = "x".parse().unwrap_or_default();  // 0
    let d: i32 = "x".parse().unwrap_or_else(|e| {
        eprintln!("warning: {e}, using -1");
        -1
    });
    println!("{a} {b} {c} {d}");
}
```

### 11.2 Transforming values

| Method | What it does |
|--------|--------------|
| `map(f)` | Changes the `Ok` value, leaves `Err` alone |
| `map_err(f)` | Changes the `Err` value, leaves `Ok` alone |
| `and_then(f)` | Chains another step that can fail (`f` returns a `Result`) |
| `or_else(f)` | Tries to recover from an `Err` (`f` returns a `Result`) |

```rust
fn main() {
    // map: double the number if parsing worked
    let doubled = "21".parse::<i32>().map(|n| n * 2);
    println!("{:?}", doubled); // Ok(42)

    // map_err: turn the error into a friendlier String
    let friendly = "abc"
        .parse::<i32>()
        .map_err(|e| format!("Please enter a valid number ({e})"));
    println!("{:?}", friendly); // Err("Please enter a valid number (invalid digit found in string)")

    // and_then: parse, then check it's positive
    let positive = "-5".parse::<i32>()
        .map_err(|e| e.to_string())
        .and_then(|n| if n > 0 { Ok(n) } else { Err("must be positive".to_string()) });
    println!("{:?}", positive); // Err("must be positive")

    // or_else: try a fallback
    let value = "abc".parse::<i32>().or_else(|_| "100".parse::<i32>());
    println!("{:?}", value); // Ok(100)
}
```

### 11.3 Checking without consuming

```rust
fn main() {
    let r: Result<i32, String> = Ok(3);

    println!("{}", r.is_ok());                 // true
    println!("{}", r.is_err());                // false
    println!("{}", r.is_ok_and(|n| n > 2));    // true
}
```

### 11.4 Collecting many `Result`s

A powerful trick: `collect()` can turn a `Vec<Result<T, E>>` into a `Result<Vec<T>, E>`. It stops at the **first** error.

```rust
fn main() {
    let good = vec!["1", "2", "3"];
    let bad = vec!["1", "two", "3"];

    let nums: Result<Vec<i32>, _> = good.iter().map(|s| s.parse::<i32>()).collect();
    println!("{:?}", nums); // Ok([1, 2, 3])

    let nums: Result<Vec<i32>, _> = bad.iter().map(|s| s.parse::<i32>()).collect();
    println!("{:?}", nums); // Err(ParseIntError { kind: InvalidDigit })

    // Keep only the successes
    let only_ok: Vec<i32> = bad.iter().filter_map(|s| s.parse().ok()).collect();
    println!("{:?}", only_ok); // [1, 3]
}
```

### 🗣️ Talking point

> Combinators and `match` do the same job. Use whichever is **clearer**. Beginners can stick with `match` and `?` and still write great Rust.

---

## 12. Returning `Result` from `main`

`main` can return a `Result`, which means you can use `?` in it:

```rust
use std::error::Error;
use std::fs;

fn main() -> Result<(), Box<dyn Error>> {
    let contents = fs::read_to_string("data.txt")?;
    let number: i32 = contents.trim().parse()?;
    println!("The number is {number}");
    Ok(())
}
```

- If `main` returns `Ok(())`, the program exits with code **0** (success).
- If `main` returns `Err(e)`, Rust prints `Error: {e:?}` and exits with code **1**.

```bash
$ cargo run
Error: Os { code: 2, kind: NotFound, message: "No such file or directory" }
$ echo $?
1
```

> `Box<dyn Error>` means "any kind of error". It's explained in [section 15](#15-boxdyn-error-the-quick-catch-all).

---

## 13. Custom Error Types

In real programs, a function can fail in **several different ways**. A `String` error makes it hard for the caller to tell which one happened. A custom error **enum** fixes this.

### 13.1 Step 1: Define the enum

```rust
#[derive(Debug)]
enum BankError {
    InsufficientFunds { needed: u64, available: u64 },
    AccountNotFound(String),
    AccountLocked,
}
```

### 13.2 Step 2: Implement `Display` (the message users see)

```rust
use std::fmt;

impl fmt::Display for BankError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            BankError::InsufficientFunds { needed, available } => {
                write!(f, "insufficient funds: needed {needed}, available {available}")
            }
            BankError::AccountNotFound(id) => write!(f, "account '{id}' not found"),
            BankError::AccountLocked => write!(f, "account is locked"),
        }
    }
}
```

### 13.3 Step 3: Implement `std::error::Error`

```rust
impl std::error::Error for BankError {}
```

An empty `impl` is enough. The `Error` trait requires `Debug + Display`, which we already have.

### 13.4 Step 4: Use it

```rust
use std::collections::HashMap;
use std::fmt;

#[derive(Debug)]
enum BankError {
    InsufficientFunds { needed: u64, available: u64 },
    AccountNotFound(String),
    AccountLocked,
}

impl fmt::Display for BankError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            BankError::InsufficientFunds { needed, available } => {
                write!(f, "insufficient funds: needed {needed}, available {available}")
            }
            BankError::AccountNotFound(id) => write!(f, "account '{id}' not found"),
            BankError::AccountLocked => write!(f, "account is locked"),
        }
    }
}

impl std::error::Error for BankError {}

struct Account {
    balance: u64,
    locked: bool,
}

struct Bank {
    accounts: HashMap<String, Account>,
}

impl Bank {
    fn withdraw(&mut self, id: &str, amount: u64) -> Result<u64, BankError> {
        let account = self
            .accounts
            .get_mut(id)
            .ok_or_else(|| BankError::AccountNotFound(id.to_string()))?;

        if account.locked {
            return Err(BankError::AccountLocked);
        }

        if account.balance < amount {
            return Err(BankError::InsufficientFunds {
                needed: amount,
                available: account.balance,
            });
        }

        account.balance -= amount;
        Ok(account.balance)
    }
}

fn main() {
    let mut bank = Bank { accounts: HashMap::new() };
    bank.accounts.insert("alice".into(), Account { balance: 100, locked: false });
    bank.accounts.insert("bob".into(), Account { balance: 50, locked: true });

    for (who, amount) in [("alice", 30), ("alice", 500), ("bob", 10), ("carol", 5)] {
        match bank.withdraw(who, amount) {
            Ok(left) => println!("✅ {who} withdrew {amount}, {left} left"),
            Err(BankError::InsufficientFunds { .. }) => {
                println!("💸 {who}: not enough money")
            }
            Err(e) => println!("❌ {who}: {e}"),
        }
    }
}
```

**Output:**

```text
✅ alice withdrew 30, 70 left
💸 alice: not enough money
❌ bob: account is locked
❌ carol: account 'carol' not found
```

### 🗣️ Talking point

> The caller can **match on the exact error** (as with `InsufficientFunds` above) and react differently to each one. You can't do that reliably with a `String`.

---

## 14. Converting Errors with `From`

### 14.1 The problem

A function might call things that return **different** error types:

```rust
fn read_number_from_file(path: &str) -> Result<i32, ???> {
    let s = std::fs::read_to_string(path)?;  // io::Error
    let n = s.trim().parse::<i32>()?;        // ParseIntError
    Ok(n)
}
```

What should `???` be?

### 14.2 The solution: a wrapping enum plus `From`

Remember that `?` calls `From::from(e)` on the error. So if we implement `From`, `?` converts the error **for us**.

```rust
use std::fmt;
use std::fs;
use std::io;
use std::num::ParseIntError;

#[derive(Debug)]
enum AppError {
    Io(io::Error),
    Parse(ParseIntError),
    Negative(i32),
}

impl fmt::Display for AppError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            AppError::Io(e) => write!(f, "file error: {e}"),
            AppError::Parse(e) => write!(f, "parse error: {e}"),
            AppError::Negative(n) => write!(f, "number must not be negative, got {n}"),
        }
    }
}

impl std::error::Error for AppError {
    fn source(&self) -> Option<&(dyn std::error::Error + 'static)> {
        match self {
            AppError::Io(e) => Some(e),
            AppError::Parse(e) => Some(e),
            AppError::Negative(_) => None,
        }
    }
}

// These let `?` convert automatically
impl From<io::Error> for AppError {
    fn from(e: io::Error) -> Self {
        AppError::Io(e)
    }
}

impl From<ParseIntError> for AppError {
    fn from(e: ParseIntError) -> Self {
        AppError::Parse(e)
    }
}

fn read_number_from_file(path: &str) -> Result<i32, AppError> {
    let s = fs::read_to_string(path)?;   // io::Error       -> AppError::Io
    let n: i32 = s.trim().parse()?;      // ParseIntError   -> AppError::Parse
    if n < 0 {
        return Err(AppError::Negative(n));
    }
    Ok(n)
}

fn main() {
    match read_number_from_file("number.txt") {
        Ok(n) => println!("Read: {n}"),
        Err(e) => {
            eprintln!("Error: {e}");
            if let Some(src) = std::error::Error::source(&e) {
                eprintln!("  caused by: {src}");
            }
        }
    }
}
```

Try it with different contents in `number.txt`:

```bash
echo "42"  > number.txt && cargo run   # Read: 42
echo "abc" > number.txt && cargo run   # Error: parse error: invalid digit found in string
echo "-7"  > number.txt && cargo run   # Error: number must not be negative, got -7
rm number.txt          && cargo run   # Error: file error: No such file or directory (os error 2)
```

### 🗣️ Talking point

> `source()` lets errors form a **chain**: "the config failed to load *because* the file couldn't be read *because* permission was denied". Good error messages tell the whole story.

---

## 15. `Box<dyn Error>`: The Quick Catch-All

If you don't need the caller to tell errors apart, use `Box<dyn Error>`. It can hold **any** error type.

```rust
use std::error::Error;
use std::fs;

fn read_number_from_file(path: &str) -> Result<i32, Box<dyn Error>> {
    let s = fs::read_to_string(path)?;   // io::Error converted automatically
    let n: i32 = s.trim().parse()?;      // ParseIntError converted automatically
    if n < 0 {
        return Err("number must not be negative".into()); // &str -> Box<dyn Error>
    }
    Ok(n)
}

fn main() {
    match read_number_from_file("number.txt") {
        Ok(n) => println!("Read {n}"),
        Err(e) => println!("Error: {e}"),
    }
}
```

### Breaking down the name

- `dyn Error`: "some type that implements the `Error` trait" (a trait object)
- `Box<...>`: stored on the heap, because different errors have different sizes

### Comparison

| | Custom enum | `Box<dyn Error>` |
|---|---|---|
| Setup effort | More code | Almost none |
| Caller can `match` on the error kind | ✅ Yes | ❌ Not easily (only with downcasting) |
| Best for | Libraries, important logic | Applications, scripts, prototypes |

### Bonus: downcasting (optional, advanced)

```rust
use std::error::Error;
use std::num::ParseIntError;

fn main() {
    let err: Box<dyn Error> = "x".parse::<i32>().unwrap_err().into();

    if let Some(parse_err) = err.downcast_ref::<ParseIntError>() {
        println!("It was a ParseIntError: {parse_err}");
    }
}
```

---

## 16. Ecosystem Crates: `thiserror` and `anyhow`

Most real Rust projects use one or both of these crates. Show them as "what professionals use".

### 16.1 `thiserror`: custom error types without the boilerplate (for **libraries**)

```bash
cargo add thiserror
```

```rust
use thiserror::Error;

#[derive(Debug, Error)]
enum AppError {
    #[error("file error: {0}")]
    Io(#[from] std::io::Error),

    #[error("parse error: {0}")]
    Parse(#[from] std::num::ParseIntError),

    #[error("number must not be negative, got {0}")]
    Negative(i32),
}

fn read_number_from_file(path: &str) -> Result<i32, AppError> {
    let s = std::fs::read_to_string(path)?;
    let n: i32 = s.trim().parse()?;
    if n < 0 {
        return Err(AppError::Negative(n));
    }
    Ok(n)
}
```

### 16.2 `anyhow`: easy errors with context (for **applications**)

```bash
cargo add anyhow
```

```rust
use anyhow::{bail, Context, Result};

fn read_number_from_file(path: &str) -> Result<i32> {
    let s = std::fs::read_to_string(path)
        .with_context(|| format!("failed to read '{path}'"))?;

    let n: i32 = s
        .trim()
        .parse()
        .context("file did not contain a valid integer")?;

    if n < 0 {
        bail!("number must not be negative, got {n}");
    }
    Ok(n)
}

fn main() -> Result<()> {
    let n = read_number_from_file("number.txt")?;
    println!("Read {n}");
    Ok(())
}
```

**Output when the file is missing:**

```text
Error: failed to read 'number.txt'

Caused by:
    No such file or directory (os error 2)
```

### 16.3 Which one should I use?

```text
                Are you writing a library
                that other people will use?
                    /             \
                 YES               NO (an app or CLI)
                  |                 |
             thiserror           anyhow
       (callers can match     (easy, with good
        on error kinds)        context messages)
```

Many projects use **both**: `thiserror` in their library modules and `anyhow` in `main.rs`.

---

## 17. When to Panic vs. When to Return `Result`

### Use `Result` when:

- ✅ The failure is **expected** to happen sometimes (bad input, missing file, network down)
- ✅ The caller could reasonably **do something** about it
- ✅ You're writing a **library**

### `panic!` is fine when:

- ✅ It's a **bug** in the program (a broken invariant, impossible state)
- ✅ Examples, prototypes, **tests**
- ✅ You've already checked, and you know more than the compiler (use `expect` with a reason)
- ✅ Continuing could be **unsafe** or corrupt data

### Example: validating in a constructor

```rust
pub struct Percentage(u8);

impl Percentage {
    /// Returns an error if value > 100. Use this for user input.
    pub fn new(value: u8) -> Result<Self, String> {
        if value > 100 {
            Err(format!("percentage must be 0–100, got {value}"))
        } else {
            Ok(Percentage(value))
        }
    }

    pub fn value(&self) -> u8 {
        self.0
    }
}

fn main() {
    let p = Percentage::new(75).unwrap();
    println!("{}%", p.value());

    match Percentage::new(150) {
        Ok(p) => println!("{}%", p.value()),
        Err(e) => println!("Error: {e}"),
    }
}
```

---

## 18. Common Mistakes

| ❌ Mistake | ✅ Better |
|-----------|-----------|
| `unwrap()` everywhere | `?`, `match`, or `expect("reason")` |
| `Result<T, String>` in a large program | A custom error enum |
| Ignoring a `Result`: `do_thing();` | `do_thing()?;` or handle it. The compiler warns: `unused Result that must be used` |
| `let _ = do_thing();` without thinking | Only discard on purpose, and add a comment saying why |
| Using `?` in `main` that returns `()` | `fn main() -> Result<(), Box<dyn Error>>` |
| Mixing `Option` and `Result` with `?` | Convert with `.ok_or(...)` or `.ok()` |
| Panicking on user input | Return an `Err` and show a helpful message |
| Vague messages: `"error"` | Say what failed and why: `"failed to open config.toml: permission denied"` |
| Losing the original error: `.map_err(\|_\| "failed")` | Keep it: `.map_err(\|e\| format!("failed: {e}"))` or use `source()` |

### Show the "unused Result" warning live

```rust
fn might_fail() -> Result<(), String> {
    Err("oops".into())
}

fn main() {
    might_fail(); // ⚠️ warning: unused `Result` that must be used
}
```

---

## 19. Mini Project: Config File Parser

A small project that brings together **everything** from the lesson. Build it live with the class, or have students build it in pairs.

### The task

Read a `config.txt` file like this:

```text
name=MyServer
port=8080
max_connections=100
```

Parse it into a `Config` struct. Report **clear errors** for:

- A missing file
- A line with no `=`
- A missing required key
- A value that isn't a valid number

### Full solution

```rust
use std::collections::HashMap;
use std::fmt;
use std::fs;
use std::io;
use std::num::ParseIntError;

// ---------- Error type ----------

#[derive(Debug)]
enum ConfigError {
    Io(io::Error),
    MalformedLine { line_no: usize, content: String },
    MissingKey(&'static str),
    InvalidNumber { key: &'static str, source: ParseIntError },
}

impl fmt::Display for ConfigError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            ConfigError::Io(e) => write!(f, "could not read config file: {e}"),
            ConfigError::MalformedLine { line_no, content } => {
                write!(f, "line {line_no} is not in key=value format: '{content}'")
            }
            ConfigError::MissingKey(k) => write!(f, "missing required key '{k}'"),
            ConfigError::InvalidNumber { key, source } => {
                write!(f, "value for '{key}' is not a valid number: {source}")
            }
        }
    }
}

impl std::error::Error for ConfigError {
    fn source(&self) -> Option<&(dyn std::error::Error + 'static)> {
        match self {
            ConfigError::Io(e) => Some(e),
            ConfigError::InvalidNumber { source, .. } => Some(source),
            _ => None,
        }
    }
}

impl From<io::Error> for ConfigError {
    fn from(e: io::Error) -> Self {
        ConfigError::Io(e)
    }
}

// ---------- Config ----------

#[derive(Debug)]
struct Config {
    name: String,
    port: u16,
    max_connections: u32,
}

fn parse_pairs(text: &str) -> Result<HashMap<String, String>, ConfigError> {
    let mut map = HashMap::new();

    for (i, line) in text.lines().enumerate() {
        let line = line.trim();
        if line.is_empty() || line.starts_with('#') {
            continue; // skip blank lines and comments
        }

        let (key, value) = line.split_once('=').ok_or_else(|| ConfigError::MalformedLine {
            line_no: i + 1,
            content: line.to_string(),
        })?;

        map.insert(key.trim().to_string(), value.trim().to_string());
    }

    Ok(map)
}

fn get<'a>(map: &'a HashMap<String, String>, key: &'static str) -> Result<&'a str, ConfigError> {
    map.get(key)
        .map(|s| s.as_str())
        .ok_or(ConfigError::MissingKey(key))
}

fn get_number<T>(map: &HashMap<String, String>, key: &'static str) -> Result<T, ConfigError>
where
    T: std::str::FromStr<Err = ParseIntError>,
{
    get(map, key)?
        .parse::<T>()
        .map_err(|source| ConfigError::InvalidNumber { key, source })
}

fn load_config(path: &str) -> Result<Config, ConfigError> {
    let text = fs::read_to_string(path)?; // io::Error -> ConfigError via From
    let map = parse_pairs(&text)?;

    Ok(Config {
        name: get(&map, "name")?.to_string(),
        port: get_number(&map, "port")?,
        max_connections: get_number(&map, "max_connections")?,
    })
}

// ---------- main ----------

fn main() {
    match load_config("config.txt") {
        Ok(config) => println!("Loaded config: {config:#?}"),
        Err(e) => {
            eprintln!("❌ Error: {e}");
            std::process::exit(1);
        }
    }
}
```

### Test cases to try with the class

```bash
# 1. Valid file
printf "name=MyServer\nport=8080\nmax_connections=100\n" > config.txt
cargo run

# 2. Bad number
printf "name=MyServer\nport=eighty\nmax_connections=100\n" > config.txt
cargo run   # value for 'port' is not a valid number: invalid digit found in string

# 3. Port out of range (u16 max is 65535)
printf "name=MyServer\nport=99999\nmax_connections=100\n" > config.txt
cargo run   # value for 'port' is not a valid number: number too large to fit in target type

# 4. Malformed line
printf "name=MyServer\nport 8080\n" > config.txt
cargo run   # line 2 is not in key=value format: 'port 8080'

# 5. Missing key
printf "name=MyServer\nport=8080\n" > config.txt
cargo run   # missing required key 'max_connections'

# 6. Missing file
rm config.txt
cargo run   # could not read config file: No such file or directory (os error 2)
```

### Extension ideas

- Add an optional `debug=true/false` key with a default value
- Rewrite `ConfigError` using `thiserror`
- Rewrite `main` using `anyhow` and `.context(...)`
- Collect **all** errors instead of stopping at the first one

---

## 20. Exercises

Ordered from easiest to hardest. Solutions are in [section 21](#21-exercise-solutions).

### Exercise 1: Safe division ⭐

Write `fn safe_divide(a: i32, b: i32) -> Result<i32, String>` that returns an error when `b` is `0`.

### Exercise 2: Parse an age ⭐

Write `fn parse_age(input: &str) -> Result<u8, String>` that:
- Returns an error if the input isn't a number
- Returns an error if the age is greater than 150

### Exercise 3: Sum of strings ⭐⭐

Write `fn sum_all(items: &[&str]) -> Result<i32, std::num::ParseIntError>` that parses every string and returns the sum. Use `?` (or `collect`).

### Exercise 4: Fix the code ⭐⭐

This code doesn't compile. Fix it **without** using `unwrap`:

```rust
use std::fs;

fn main() {
    let contents = fs::read_to_string("notes.txt")?;
    println!("{contents}");
}
```

### Exercise 5: Find a user ⭐⭐

Given `let users = vec![("alice", 30), ("bob", 25)];`, write
`fn find_age(users: &[(&str, u32)], name: &str) -> Result<u32, String>`
that returns `Err("user X not found")` if the name isn't in the list. Use `.iter().find(...)` and `.ok_or(...)`.

### Exercise 6: Custom error enum ⭐⭐⭐

Create an enum `PasswordError` with the variants `TooShort`, `NoDigit` and `NoUppercase`. Implement `Display` and `Error` for it. Write `fn validate_password(p: &str) -> Result<(), PasswordError>`.

### Exercise 7: Temperature converter CLI ⭐⭐⭐

Read a line from stdin like `"100 C"` or `"212 F"` and convert it to the other unit. Use a custom error type covering:
- The wrong number of parts
- An invalid number
- An unknown unit

---

## 21. Exercise Solutions

<details>
<summary><b>Exercise 1: Safe division</b></summary>

```rust
fn safe_divide(a: i32, b: i32) -> Result<i32, String> {
    if b == 0 {
        Err("division by zero".to_string())
    } else {
        Ok(a / b)
    }
}

fn main() {
    println!("{:?}", safe_divide(10, 2)); // Ok(5)
    println!("{:?}", safe_divide(10, 0)); // Err("division by zero")
}
```
</details>

<details>
<summary><b>Exercise 2: Parse an age</b></summary>

```rust
fn parse_age(input: &str) -> Result<u8, String> {
    let age: u8 = input
        .trim()
        .parse()
        .map_err(|e| format!("'{input}' is not a valid age: {e}"))?;

    if age > 150 {
        return Err(format!("{age} is not a realistic age"));
    }
    Ok(age)
}

fn main() {
    println!("{:?}", parse_age("30"));   // Ok(30)
    println!("{:?}", parse_age("200"));  // Err("200 is not a realistic age")
    println!("{:?}", parse_age("abc"));  // Err("'abc' is not a valid age: ...")
}
```
</details>

<details>
<summary><b>Exercise 3: Sum of strings</b></summary>

```rust
use std::num::ParseIntError;

// Version A: a loop with ?
fn sum_all(items: &[&str]) -> Result<i32, ParseIntError> {
    let mut total = 0;
    for s in items {
        total += s.parse::<i32>()?;
    }
    Ok(total)
}

// Version B: iterators
fn sum_all_iter(items: &[&str]) -> Result<i32, ParseIntError> {
    items.iter().map(|s| s.parse::<i32>()).sum()
}

fn main() {
    println!("{:?}", sum_all(&["1", "2", "3"]));      // Ok(6)
    println!("{:?}", sum_all_iter(&["1", "x", "3"])); // Err(...)
}
```
</details>

<details>
<summary><b>Exercise 4: Fix the code</b></summary>

```rust
use std::fs;
use std::io;

fn main() -> Result<(), io::Error> {
    let contents = fs::read_to_string("notes.txt")?;
    println!("{contents}");
    Ok(())
}
```

Or handle the error directly:

```rust
use std::fs;

fn main() {
    match fs::read_to_string("notes.txt") {
        Ok(contents) => println!("{contents}"),
        Err(e) => eprintln!("Could not read notes.txt: {e}"),
    }
}
```
</details>

<details>
<summary><b>Exercise 5: Find a user</b></summary>

```rust
fn find_age(users: &[(&str, u32)], name: &str) -> Result<u32, String> {
    users
        .iter()
        .find(|(n, _)| *n == name)
        .map(|(_, age)| *age)
        .ok_or(format!("user {name} not found"))
}

fn main() {
    let users = vec![("alice", 30), ("bob", 25)];
    println!("{:?}", find_age(&users, "bob"));   // Ok(25)
    println!("{:?}", find_age(&users, "zoe"));   // Err("user zoe not found")
}
```
</details>

<details>
<summary><b>Exercise 6: Custom error enum</b></summary>

```rust
use std::fmt;

#[derive(Debug, PartialEq)]
enum PasswordError {
    TooShort,
    NoDigit,
    NoUppercase,
}

impl fmt::Display for PasswordError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        let msg = match self {
            PasswordError::TooShort => "password must be at least 8 characters",
            PasswordError::NoDigit => "password must contain a digit",
            PasswordError::NoUppercase => "password must contain an uppercase letter",
        };
        write!(f, "{msg}")
    }
}

impl std::error::Error for PasswordError {}

fn validate_password(p: &str) -> Result<(), PasswordError> {
    if p.len() < 8 {
        return Err(PasswordError::TooShort);
    }
    if !p.chars().any(|c| c.is_ascii_digit()) {
        return Err(PasswordError::NoDigit);
    }
    if !p.chars().any(|c| c.is_uppercase()) {
        return Err(PasswordError::NoUppercase);
    }
    Ok(())
}

fn main() {
    for pw in ["short", "longpassword", "longpassword1", "LongPassword1"] {
        match validate_password(pw) {
            Ok(()) => println!("✅ '{pw}' is valid"),
            Err(e) => println!("❌ '{pw}': {e}"),
        }
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn rejects_short() {
        assert_eq!(validate_password("Ab1"), Err(PasswordError::TooShort));
    }

    #[test]
    fn accepts_good() {
        assert!(validate_password("GoodPass1").is_ok());
    }
}
```
</details>

<details>
<summary><b>Exercise 7: Temperature converter CLI</b></summary>

```rust
use std::fmt;
use std::io::{self, Write};
use std::num::ParseFloatError;

#[derive(Debug)]
enum TempError {
    Io(io::Error),
    WrongFormat(String),
    InvalidNumber(ParseFloatError),
    UnknownUnit(String),
}

impl fmt::Display for TempError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            TempError::Io(e) => write!(f, "I/O error: {e}"),
            TempError::WrongFormat(s) => {
                write!(f, "expected '<number> <C|F>', got '{s}'")
            }
            TempError::InvalidNumber(e) => write!(f, "invalid number: {e}"),
            TempError::UnknownUnit(u) => write!(f, "unknown unit '{u}', use C or F"),
        }
    }
}

impl std::error::Error for TempError {}

impl From<io::Error> for TempError {
    fn from(e: io::Error) -> Self {
        TempError::Io(e)
    }
}

impl From<ParseFloatError> for TempError {
    fn from(e: ParseFloatError) -> Self {
        TempError::InvalidNumber(e)
    }
}

fn convert(input: &str) -> Result<String, TempError> {
    let parts: Vec<&str> = input.split_whitespace().collect();
    let [num, unit] = parts[..] else {
        return Err(TempError::WrongFormat(input.trim().to_string()));
    };

    let value: f64 = num.parse()?;

    match unit.to_uppercase().as_str() {
        "C" => Ok(format!("{value}°C = {:.1}°F", value * 9.0 / 5.0 + 32.0)),
        "F" => Ok(format!("{value}°F = {:.1}°C", (value - 32.0) * 5.0 / 9.0)),
        other => Err(TempError::UnknownUnit(other.to_string())),
    }
}

fn main() -> Result<(), TempError> {
    print!("Enter a temperature (e.g. '100 C'): ");
    io::stdout().flush()?;

    let mut line = String::new();
    io::stdin().read_line(&mut line)?;

    match convert(&line) {
        Ok(msg) => println!("{msg}"),
        Err(e) => eprintln!("Error: {e}"),
    }
    Ok(())
}
```
</details>

---

## 22. Quiz

Use these for a quick check at the end of the lesson.

**1. What are the two variants of `Result<T, E>`?**
<details><summary>Answer</summary><code>Ok(T)</code> and <code>Err(E)</code></details>

**2. What does `?` do when the value is `Err(e)`?**
<details><summary>Answer</summary>It returns early from the function with <code>Err(From::from(e))</code>, converting the error with <code>From</code> if needed.</details>

**3. Why does this fail to compile?**
```rust
fn main() {
    let n: i32 = "5".parse()?;
}
```
<details><summary>Answer</summary><code>main</code> returns <code>()</code>, and <code>?</code> needs the function to return a <code>Result</code> or <code>Option</code>. Fix: <code>fn main() -> Result&lt;(), Box&lt;dyn std::error::Error&gt;&gt;</code> and end with <code>Ok(())</code>.</details>

**4. What's the difference between `unwrap()` and `expect()`?**
<details><summary>Answer</summary>Both panic on <code>Err</code>/<code>None</code>, but <code>expect</code> lets you write a custom panic message.</details>

**5. How do you turn an `Option<T>` into a `Result<T, E>`?**
<details><summary>Answer</summary><code>.ok_or(err)</code> or <code>.ok_or_else(|| err)</code></details>

**6. Which trait must you implement so that `?` converts `io::Error` into your own `MyError` automatically?**
<details><summary>Answer</summary><code>impl From&lt;io::Error&gt; for MyError</code></details>

**7. Should a library return `Box<dyn Error>` or a custom error enum? Why?**
<details><summary>Answer</summary>Usually a custom enum (often made with <code>thiserror</code>), so callers can <code>match</code> on specific error kinds.</details>

**8. True or false: if a user types invalid input, the program should `panic!`.**
<details><summary>Answer</summary>False. Invalid user input is an expected, recoverable error, so return a <code>Result</code> and show a helpful message.</details>

**9. What is the type of `x`?**
```rust
let x = vec!["1", "2", "x"].iter().map(|s| s.parse::<i32>()).collect::<Result<Vec<_>, _>>();
```
<details><summary>Answer</summary><code>Result&lt;Vec&lt;i32&gt;, ParseIntError&gt;</code>. Its value here is <code>Err(...)</code> because <code>"x"</code> fails to parse.</details>

**10. What does `map_err` do?**
<details><summary>Answer</summary>It changes the error value inside an <code>Err</code> and leaves an <code>Ok</code> unchanged.</details>

---

## 23. Cheat Sheet

```rust
// ---------- Creating ----------
Ok(value)
Err(error)
Err("message".into())                    // into Box<dyn Error> or String

// ---------- Handling ----------
match result { Ok(v) => ..., Err(e) => ... }
if let Ok(v) = result { ... }
let Ok(v) = result else { return ...; };

// ---------- Propagating ----------
let v = result?;                         // return Err early, converting via From

// ---------- Getting the value ----------
result.unwrap()                          // panic on Err
result.expect("why it should be Ok")     // panic with a message
result.unwrap_or(default)
result.unwrap_or_else(|e| compute(e))
result.unwrap_or_default()

// ---------- Transforming ----------
result.map(|v| ...)                      // change Ok
result.map_err(|e| ...)                  // change Err
result.and_then(|v| another_result(v))   // chain steps that can fail
result.or_else(|e| fallback_result(e))   // recover

// ---------- Checking ----------
result.is_ok()
result.is_err()
result.is_ok_and(|v| ...)

// ---------- Option <-> Result ----------
option.ok_or(err)
option.ok_or_else(|| err)
result.ok()                              // Result -> Option (drops the error)
result.err()                             // Option of the error

// ---------- Collections ----------
iter.collect::<Result<Vec<_>, _>>()      // stops at the first Err
iter.filter_map(|r| r.ok())              // keeps only the Ok values

// ---------- main ----------
fn main() -> Result<(), Box<dyn std::error::Error>> { ...; Ok(()) }

// ---------- Custom error checklist ----------
// 1. #[derive(Debug)] enum MyError { ... }
// 2. impl fmt::Display for MyError
// 3. impl std::error::Error for MyError {}
// 4. impl From<OtherError> for MyError    (so ? converts automatically)
```

### Decision guide

```text
Can this operation fail?
├── No  → return T
└── Yes
    ├── Is it a bug, or an impossible state? → panic! / expect("why")
    └── Is it an expected failure?
        ├── Is there no need to explain why?  → Option<T>
        └── Is there a reason worth reporting? → Result<T, E>
            ├── Quick app or script → Box<dyn Error> or anyhow
            └── Library or important logic → custom enum or thiserror
```

---

## 24. Further Reading

- 📘 **The Rust Book, Chapter 9: Error Handling**: <https://doc.rust-lang.org/book/ch09-00-error-handling.html>
- 📗 **Rust by Example: Error handling**: <https://doc.rust-lang.org/rust-by-example/error.html>
- 📙 **`std::result` module docs**: <https://doc.rust-lang.org/std/result/>
- 📕 **`std::error::Error` trait**: <https://doc.rust-lang.org/std/error/trait.Error.html>
- 📦 **thiserror**: <https://docs.rs/thiserror>
- 📦 **anyhow**: <https://docs.rs/anyhow>
- 🦀 **Rustlings exercises** (the `errors` section): <https://github.com/rust-lang/rustlings>

---

*Happy teaching! 🦀*
