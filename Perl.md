###Installing Perl Modules
Perl is the core of Interchange6 and requires certain modules to work correctly.  This document will outline the modules necessary to install Interchange6.

* [Dancer](http://search.cpan.org/~yanick/Dancer/)
* [Dancer::Plugin::Interchange6](http://search.cpan.org/~hornburg/Dancer-Plugin-Interchange6/)
* [Interchange6](http://search.cpan.org/~hornburg/Interchange6/)
* [Interchange6::Schema](http://search.cpan.org/~hornburg/Interchange6-Schema/)

###Known Issues
* **Net::HTTP::Any** may fail and require both Net::SSLeay and Crypt::SSLeay to build.