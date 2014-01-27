# Protector and Globalize

Globalize has some internal issues when used in conjuction with Protector due to the way it uses to create instances of localization sub-model. Basically you won't be able to save any restricted model – validations will always fail.

Use [Protector::Globalize](https://github.com/inossidabile/protector-globalize) to make things work. Simply add the following to your Gemfile: `gem 'protector-globalize'`