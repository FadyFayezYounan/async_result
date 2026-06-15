## 1.2.0

- Add `AsyncResult.guard` and `AsyncResult.guardAsync` to capture throwing
  (synchronous and asynchronous) computations as an `AsyncResult`.
- Add asynchronous transformations `mapAsync` and `flatMapAsync`.
- Add `fold` to collapse a result into a single value.
- Add `recoverWith` to recover from an error into another `AsyncResult`.
- Add lazy fallbacks `getDataOrElseGet` and `getErrorOrElseGet`.
- Documentation fixes: corrected the `flatMap` example, exception generic
  parameters, and added missing API docs.
- Metadata: added `repository` and `issue_tracker`, fixed `homepage`.

## 1.1.3

- add fromJson and toJson methods to classes.

## 1.1.2

- add test and documentation for AsyncResult class.

## 1.1.1

- remove deprecated fields from equality check

## 1.1.0

- add value equality for Result class

## 1.0.9

- Marked `hasData` and `hasError` as deprecated. Use `isSuccess` and `isError` instead.

## 1.0.8

- Add more static methods such as `zip4` and `zip5`.

## 1.0.7

- Add more static methods such as `zip2`, `zip3`, `zipMultiple`.

## 1.0.6

- Add more static methods such as `anySuccess`, `anyLoading`, `anyCompeted` and `anyError`.

## 1.0.5

- Add new static methods.

## 1.0.4

- Add new methods and update readme file.

## 1.0.3

- Add new methods whenOrNull, maybeMap, mapOrNull and getDataOrElse.

## 1.0.2

- Updated examples.

## 1.0.1

- Updated toString.

## 1.0.0

- Initial version.
