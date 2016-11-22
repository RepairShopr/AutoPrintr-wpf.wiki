## Used tools:

* [Smart Install Maker](http://www.sminstall.com/)

## File:

"AutoPrintr-wpf\Installer\AutoPrintr.smm" - it's main installer project. The step by step wizards allow us to build an installer with complex pre- and post- install events, multiple steps installation process, shortcuts, configure uninstalling process and more.

The project contains pre installation scripts, which stop running application and service. Also there are scripts which remove the AutoPrintr version 1.0. Also there are post installation scripts, which start the service after finishing installation process.

## Result:

"Setup.exe" - This package are perfect for distributing over the internet, via disc or other media.
