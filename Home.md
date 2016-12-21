The `diary-interface` repository consists of the base interfaces used in Diary that make up the core API.

## Purpose

The purpose for separating the interfaces from the implementation is to

* clearly outline the core concepts and standards of the Diary library
* have a solid package that serves as the API model
* have the API separated from the implementation
* facilitate the versioning of the API
* allow the implementation(s) to depend on specific version of the API
* allow the inclusion of the interfaces alone for other possible implementations
