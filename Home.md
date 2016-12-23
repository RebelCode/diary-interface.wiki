The `diary-interface` repository consists of the base interfaces used in Diary that make up the core API.

## Installation

Simply install the package as a dependency using Composer.

```
composer require rebelcode/diary-interface
```

## Purpose

The purpose of this repository is to:

* clearly outline the core concepts and standards of the Diary library
* have a solid package that serves as the API model
* have the API separated from the implementation
* facilitate the versioning of the API
* allow the implementation(s) to depend on specific version of the API
* allow the inclusion of the interfaces alone for other possible implementations

## Standards

All of the code in this repository adheres to [PSR-2][1] standards.

The namespacing of interfaces complies with [PSR-4][2] autoloading standards and uses Composer's generated autoloader.

[1]: http://www.php-fig.org/psr/psr-2/
[2]: http://www.php-fig.org/psr/psr-4/