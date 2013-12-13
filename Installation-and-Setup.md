# Setup Perl with Perlbrew and Carton

**Introduction:** In this document we will show you how to install a standalone version of [Perlbrew](http://perlbrew.pl/) with [Carton](http://search.cpan.org/~miyagawa/Carton-v1.0.12/lib/Carton.pm) Perl module management support for the new user ic6.

1. **As root user** <br />
`$ adduser ic6`<br />
`$ cd ~ic6 && su ic6`<br />

2. **Using curl install perlbrew quickly copy the following line into your terminal shell.**<br />
`\curl -L http://install.perlbrew.pl | bash`<br />

3. **Initialize perlbrew**<br />
`$ echo "source ~/perl5/perlbrew/etc/bashrc" >> ~/.bash_profile`

4. **Update shell**<br />
`$ source ~/.bash_profile`

5. **List available Perl versions**<br />
`$ perlbrew available`<br />
  perl-5.18.1 <br />
  perl-5.16.3 <br />
  perl-5.14.4 <br />
  ...<br />
  
# install perl
perlbrew install perl-5.16.3

read more on perlbrew and other install methids
https://metacpan.org/pod/App::perlbrew

# Install Interchange6::Schema