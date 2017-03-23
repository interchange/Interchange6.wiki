###Installing Modules
Perl is the core of Interchange6 and requires certain modules to work correctly.  This document will outline the modules necessary to install Interchange6.  Many methods and tool exist for [installing Perl modules](http://www.cpan.org/modules/INSTALL.html).<br />

**Core Modules**
* [Dancer2](http://search.cpan.org/~cromedome/Dancer2/)
* [Dancer2::Plugin::Interchange6](http://search.cpan.org/~syspete/Dancer2-Plugin-Interchange6/)
* [Interchange6](http://search.cpan.org/~hornburg/Interchange6/)
* [Interchange6::Schema](http://search.cpan.org/~hornburg/Interchange6-Schema/)

**HOWTO**
* [Setup local Perl](https://github.com/interchange/Interchange6/wiki/Install-with-Local-Perl)
* [Setup Perl with Perlbrew](https://github.com/interchange/Interchange6/wiki/Install-with-Perlbrew)

**Known Issues**
* **Net::HTTP::Any** may fail and require both Net::SSLeay and Crypt::SSLeay to build.