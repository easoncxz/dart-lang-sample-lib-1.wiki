
The idea of this repo is to figure out how to publish a Dart package in an unofficial way -- i.e. to write a library that can be imported directly from a Github link.

The sample application that consumes this library is: <https://github.com/easoncxz/dart-lang-sample-app-1>

# Dart lang basics

TL;DR:

- install Dart
- `dart create ...`
- `dart run`

## Initialise a package

For some reason, the first page that mentions the initialisation-command within the `dart` executable is this one:

- [Install shared packages](https://dart.dev/tutorials/libraries/shared-pkgs)

## Using packages

Related reading, all of which are in Dart's official docs:

- [Write command-line apps](https://dart.dev/tutorials/server/cmdline)
- Language syntax, especially on how to do runtime type-checking: [`is` keyword](https://dart.dev/guides/language/language-tour#type-test-operators)
- How to use packages: using [JsonDecoder](https://api.dart.dev/stable/2.16.2/dart-convert/JsonDecoder-class.html) as an example
  - built-in library reference for: [`dart:convert`](https://api.dart.dev/stable/2.16.2/dart-convert/dart-convert-library.html) (Note that the "protocol" of the import line is `dart:`.