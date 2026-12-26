<!--
@license
Copyright (c) Audanika. All Rights Reserved.

Use of this source code is governed by terms that can be
found in the LICENSE file in the root of this package.
-->

# Send an integer as 64 bits

## Motivation

- OSC has two integers, `i` with 32 bits and `h` with 64. A Dart `int` says
  nothing about its width, so every one got the tag `i`.
- A receiver that takes `h` only, for example for a place in a long file, could
  not be reached with a small number.

## Strategy

- Let the sender state the width with a type of its own.
- Leave a plain `int` as it is, so that no message that is sent today changes.

## The argument

- `AudOscInt64(5)` is an argument of an `AudOscMessage` with the type tag `h`,
  however small its value is.
- In JSON it is an object with the key `h`, as the other tagged arguments are.
- Two messages are equal only if the width of their integers is, too.

## Proof

- Tests of the tag string of a message with both kinds, of JSON there and back,
  and of the equality. No test that was there changed.

## Open Points

- An `h` that arrives becomes a plain `int`: a receiver in Dart does not learn
  the width.
