
The idea of this repo is to figure out how to publish a Dart package in an unofficial way -- i.e. to write a library that can be imported directly from a Github link.

The sample application that consumes this library is: <https://github.com/easoncxz/dart-lang-sample-app-1>

# Getting started

TL;DR:

- install Dart. I used the zip download.
- `dart create ...`
- `dart run`

## Setting up a source code repo

Suppose we want to write some code -- either a library or an application. 

For some reason, the first page that mentions the initialisation-command (`dart create`) is this one:

- [Install shared packages](https://dart.dev/tutorials/libraries/shared-pkgs)

## Running the first program

- [Write command-line apps](https://dart.dev/tutorials/server/cmdline)

```
$ dart create --template console-full new-dir-for-dart-app
$ cd new-dir-for-dart-app
$ dart run
$ dart test
```

Turns out `dart compile exe` seems to produce some kind of native executable.

The `lib/`, `bin/`, `test/` directories are self explanatory. `pubspec.yaml` is the package metadata file, like `package.json` for NodeJS.

Notable piece of language feature: imports can be qualified, using `as`, `show`, or `hiding`: ([ref](https://dart.dev/guides/packages#importing-libraries-from-packages))

```
import 'package:dart_lang_sample_library_1/calculations.dart' as Calculations;
```

## Using external packages

- How to use packages: using [JsonDecoder](https://api.dart.dev/stable/2.16.2/dart-convert/JsonDecoder-class.html) as an example
  - built-in library reference for: [`dart:convert`](https://api.dart.dev/stable/2.16.2/dart-convert/dart-convert-library.html)
  - 3rd-party library, e.g. [`package:json_annotation`](https://pub.dev/documentation/json_annotation/latest/json_annotation/json_annotation-library.html)
    - Example taken from Flutter's page on [JSON serialisation](https://docs.flutter.dev/development/data-and-backend/json#creating-model-classes-the-json_serializable-way).
  - importing unofficial packages: [syntax for importing from Git URLs](https://dart.dev/tools/pub/dependencies#git-packages)

## Defining a package

[Creating packages](https://dart.dev/guides/libraries/create-library-packages#what-makes-a-library-package)

Turns out there's only two pieces of information:

- Where is the package source code? (e.g. `https://github.com/easoncxz/some-repo`)
- What is the package name? This is defined in `pubspec.yaml`.

From there, all source files are just read from `lib/`, however they are named or wherever they are placed. Note that in the `import` line, `dart:` is a special prefix used for builtin libraries; external libraries (aka "packages") use the `package:` prefix instead. Example:

```
import 'dart:convert' as Convert;
import 'package:dart_lang_sample_application_1/mini.dart' as Mini;
import 'package:dart_lang_sample_library_1/calculations.dart' as Calculations;
```

# Key language details

- Type system
  - `dynamic` is like TypeScript's `any`: it's unsafe. Example: [`JsonDecoder#convert`](https://api.dart.dev/stable/2.16.2/dart-convert/JsonDecoder/convert.html), which is a `dynamic` override of the superclass's interface, which is more specific (which is inherited from [`Convertor#convert`](https://api.dart.dev/stable/2.16.2/dart-convert/Converter/convert.html))
  - runtime type-checking: [`is` keyword](https://dart.dev/guides/language/language-tour#type-test-operators)
  - runtime type-checking: [`Object#runtimeType` method](https://api.dart.dev/stable/2.16.2/dart-core/Object/runtimeType.html)
- Function-type signature syntax: [StackOverflow](https://stackoverflow.com/a/17617533) (e.g. `ReturnType Function(A a, B b)`)
  - There is a [`Type`](https://api.dart.dev/stable/2.16.2/dart-core/Type-class.html) type, of which `Object` is an instance. Lots of reified stuff.
- Number types hierarchy: [num class](https://api.dart.dev/stable/2.16.2/dart-core/num-class.html)
  - as per [`JsonDecoder#convert`](https://api.dart.dev/stable/2.16.2/dart-convert/JsonDecoder/convert.html)
    - as per (once again) [Flutter's page on JSON serialisation](https://docs.flutter.dev/development/data-and-backend/json#serializing-json-manually-using-dartconvert)
- Exception handling:
  - "Exception" (expected) vs "Error" (unexpected); [docs](
  - `ArgumentError` class [reference](https://api.dart.dev/stable/2.16.2/dart-core/ArgumentError-class.html)
- OOP:
  - Constructors are not inherited (use case: defining error sub-classes
- There is arrow-function syntax (for lambdas, aka anonymous functions).
  - They are closures, and currying works.

# Dealing with tests

- Overview: <https://dart.dev/guides/testing>
- [`test` package](https://pub.dev/packages/test#writing-tests): this gives examples of how to write tests
- reference docs [for `expect`](https://pub.dev/documentation/test_api/latest/expect/expect.html)
- obligatory QuickCheck clone: [dart-check](https://github.com/wigahluk/dart-check)