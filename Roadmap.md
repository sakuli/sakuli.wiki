# Upcoming features and products
* Extended configuration possibilities for OCR and reverse OCR
* Interactive Sakuli Shell
* Graphical Sakuli Controller (Interactive shell extension)
* Test case recorder
* Video recording in case of an error during test/check execution
* Sakuli Studio MVP

# Next Sakuli release
## Sakuli open source
Changes staged for the next release can be found in the [CHANGELOG.md](https://github.com/sakuli/sakuli/blob/develop/CHANGELOG.md)

## Enterprise features

### Sakuli Enterprise Forwarder

##### Icinga Mapping

Due to a wrong mapping of Sakuli's Icinga2 forwarder, an error was reported as `UNKNOWN` by Icinga.


### Optical Character Recognition (OCR) Module

The OCR module allows you to convert the screen content into text.
Besides, the module also offers the possibility to do the reverse: search for a given text on the screen.
Further information can be found in our [docs](https://sakuli.io/docs/enterprise_features/ocr/).


### Sakuli Enterprise Container

##### LOG_MODE

With the `CI` log mode you can now switch the output to the same format as in the sakuli.log.

##### Node.js 14
From now on, Sakuli enterprise container uses the current active LTS version of node (v14, codename lts/fermium).

##### Packages Installation

The Sakuli Enterprise containers now provide the function to install packages defined in the `package.json` before the test execution.
To do this, you need to set the environment variable `INSTALL_PACKAGES`.

##### OCR module

Sakuli Enterprise containers come with a complete setup for using Sakuli's OCR features.
The OCR features can be used without any further setup.