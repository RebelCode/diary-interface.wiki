The `diary-interface` repository consists of the base interfaces used in Diary that make up the core API.

The purpose for separating the interfaces from the implementation is to

* clearly distinguish between the core standards set by the Diary library
* have a solid package that serves as the API model
* facilitate the versioning of the API
* allow the implementation(s) to depend on specific version of the API
* allow the inclusion of the interfaces alone for other possible implementations
