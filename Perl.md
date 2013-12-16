###Installing Modules
Perl is the core of Interchange6 and requires certain modules to work correctly.  This document will outline the modules necessary to install Interchange6.  Many methods exist for installing Perl modules.  **MCPAN** `$ /path/to/perl -MCPAN -e 'install "Dancer"'`.  **[cpanm]**(http://search.cpan.org/~miyagawa/App-cpanminus/bin/cpanm)

* [Dancer](http://search.cpan.org/~yanick/Dancer/)
* [Dancer::Plugin::Interchange6](http://search.cpan.org/~hornburg/Dancer-Plugin-Interchange6/)
* [Interchange6](http://search.cpan.org/~hornburg/Interchange6/)
* [Interchange6::Schema](http://search.cpan.org/~hornburg/Interchange6-Schema/)

### HOWTO
* [Setup local Perl](https://github.com/interchange/Interchange6/wiki/Install-with-Local-Perl)
* [Setup Perl with Perlbrew](https://github.com/interchange/Interchange6/wiki/Install-with-Perlbrew)

###Known Issues
* **Net::HTTP::Any** may fail and require both Net::SSLeay and Crypt::SSLeay to build.