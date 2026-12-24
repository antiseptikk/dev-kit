
<p align="center">
    <a href="https://thomas-ferney.fr" target="_blank">
        <img src="https://thomas-ferney.fr/images/github-ban-dev-kit.png" />
    </a>
</p>

<h1 align="center">
    PHP dev-kit
</h1>

![Quality Assurance](https://github.com/antiseptikk/dev-kit/workflows/Quality%20Assurance/badge.svg?branch=main)
![Packagist Downloads](https://img.shields.io/packagist/dt/antiseptikk/dev-kit?label=Packagist)
![GitHub release (latest SemVer)](https://img.shields.io/github/v/release/antiseptikk/dev-kit?label=Last%20release)

Installation
--------------------

1. Allow the Composer plugin that registers the Slevomat sniffs, then install this package:

```bash
composer config allow-plugins.dealerdirect/phpcodesniffer-composer-installer true
composer require --dev antiseptikk/dev-kit
```

Without the first command, Composer asks whether to trust the plugin: answer yes.

2. Create a file named `ecs.php` in the root directory of your project:

```php
<?php

declare(strict_types=1);

use Symplify\EasyCodingStandard\Config\ECSConfig;

return ECSConfig::configure()
    ->withPaths([__DIR__ . '/src', __DIR__ . '/tests'])
    ->withSets([__DIR__ . '/vendor/antiseptikk/dev-kit/ecs.php']);
```

Requires Easy Coding Standard 12.2 or later.

Usage
--------------------

Report the violations, without changing any file. The exit code is not zero if there is something to fix, so this is the command to run in CI:

```bash
vendor/bin/ecs check
```

Fix them:

```bash
vendor/bin/ecs check --fix
```

Customization
--------------------

Use `withSkip()` to exclude paths or rules, and `withConfiguredRule()` to override the configuration of a rule:

```php
<?php

declare(strict_types=1);

use PhpCsFixer\Fixer\ClassNotation\VisibilityRequiredFixer;
use PhpCsFixer\Fixer\Operator\ConcatSpaceFixer;
use SlevomatCodingStandard\Sniffs\Commenting\InlineDocCommentDeclarationSniff;
use Symplify\EasyCodingStandard\Config\ECSConfig;

return ECSConfig::configure()
    ->withPaths([__DIR__ . '/src', __DIR__ . '/tests'])
    ->withSets([__DIR__ . '/vendor/antiseptikk/dev-kit/ecs.php'])
    ->withSkip([
        __DIR__ . '/src/Generated',
        InlineDocCommentDeclarationSniff::class . '.MissingVariable',
        VisibilityRequiredFixer::class => ['*/Legacy/*'],
    ])
    ->withConfiguredRule(ConcatSpaceFixer::class, ['spacing' => 'none']);
```
