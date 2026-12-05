# Silverstripe email address database field module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-email_address_database_field.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-email_address_database_field)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-email_address_database_field/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-email_address_database_field/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-email_address_database_field/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-email_address_database_field?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/email_address_database_field/version)](https://packagist.org/packages/sunnysideup/email_address_database_field)
[![License](https://poser.pugx.org/sunnysideup/email_address_database_field/license)](https://packagist.org/packages/sunnysideup/email_address_database_field)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/email_address_database_field/d/monthly)](https://packagist.org/packages/sunnysideup/email_address_database_field)


## TL;DR

A database field specifically for email addresses.

### Usage in model

```php

    MyClass extends DataObject
    {
        private static $db = [
            "MyEmail" => "EmailAddress"
        ];
    }
```

### Usage in templates

```html
    $MyEmail.HiddenEmailAddress
```

### Example

Adding a tab to the CMS page where emails can be added in a GridField.

#### Definition of the classes

```php
    class Page extends SiteTree
    {

        private static $db = [
            'Email' => 'EmailAddress'
        ];

        /**
         * CMS Fields
         * @return FieldList
         */
        public function getCMSFields()
        {
            $fields = parent::getCMSFields();
            $fields->addFieldToTab(
                'Root.Emails',
                EmailField::create(
                    'Email',
                    'Email'
                )
            );
            return $fields;
        }

    }


```

#### Template file

```html
    <a href="mailto:$Email.HiddenEmailAddress">$Email.HiddenEmailAddress</a>
```

### Credits

Big thank you to [Ralph Slooten](https://github.com/axllent) for the inspiration.


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/email_address_database_field
```

### Configuration



In the `_config` folder you will find the `email_address_database_field.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `email_address_database_field.yml.example` files into your
`app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
  2. remove the .example extension,
  3. delete the lines you do not care about, and
  4. adjust the configurations that you would like to use.


## Contributing



We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance



You can pay us to create an improved / adapted version of this module for your own projects.  Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz).  For exmaple, we can write tests for this module.  

## Author



Sunny Side Up Ltd.


## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).
