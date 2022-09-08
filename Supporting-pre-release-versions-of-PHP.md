First, you'll want to make sure that the pre-release version of PHP is actually supported.

### Determining support

You can check the [source file](https://github.com/nicoverbruggen/phpmon/blob/main/phpmon/Common/Core/Constants.swift#L51) and see what pre-release version is supported. 

At the time of writing, **PHP 8.2** is the pre-release version that is scheduled to be released later this year, and it is **supported by PHP Monitor**.

### Installing PHP pre-release

You'll want to ensure you have the correct tap installed (it should have been installed when you ran `valet install`) but let's manually ensure that this happened:

```
brew tap shivammathur/php
```

Then, you'll want to install e.g. PHP 8.2:

```
brew install php@8.2
```

### Tweaking Valet

The version of Valet you have installed may not support PHP 8.2.

You need at least Laravel Valet **v3.1.11** which supports the pre-release version of PHP 8.2.

<details>
<summary>
If you are on an older version (like Valet 2.x) read here for a workaround:
</summary>

Depending on which version of Valet you have installed, [you may need to tweak a source file](https://github.com/laravel/valet/blob/master/cli/Valet/Brew.php#L10) in your local Valet installation (in `~/.composer/vendor/laravel/valet/cli/Valet/Brew.php`). 

If `php@8.2` is not listed in the array, add it:

```
const SUPPORTED_PHP_VERSIONS = [
        'php',
+       'php@8.2',
        'php@8.1',
        'php@8.0',
```

Continue with the guide like before.
</details>

### Finalizing

After installing the new PHP version and ensuring Valet is compatible with this version, you should close PHP Monitor and run:

```
valet install
```

Depending on how many secured domains you have, you'll have to enter your password a couple of times (or use Touch ID).

Then, start up PHP Monitor again. It should now list the pre-release version of PHP!

### Nico's Recommendation

I recommend switching globally to PHP 8.2 to test if it works correctly, and *switching back to the stable version afterward*. 

You can use site isolation to test PHP 8.2 with specific sites. 

The helper `. pm82` should also work correctly, if you want to invoke PHP 8.2 on the command line, while remaining on PHP 8.1 globally.

```
$ . pm82
PHP Monitor has enabled this terminal to use PHP 8.2.
$ php -v
PHP 8.2.0-dev (cli) (built: Sep  5 2022 00:36:41) (NTS)
Copyright (c) The PHP Group
Zend Engine v4.2.0-dev, Copyright (c) Zend Technologies
    with Zend OPcache v8.2.0-dev, Copyright (c), by Zend Technologies
```