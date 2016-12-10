### Install ruby
The default Ruby package inside Debian 8 (jessie) repository is ruby2.1 which was released on late 2013, so in order to install the latest Ruby version 2.3 on debian 8 (Jessie), do the following :
```bash
sudo apt-get install zlib1g-dev libssl-dev libreadline-dev libgdbm-dev openssl
mkdir RUBY
cd RUBY
wget https://cache.ruby-lang.org/pub/ruby/2.3/ruby-2.3.0.tar.gz
tar xvfz ruby-2.3.0.tar.gz
cd ruby-2.3.0
./configure
make
sudo make install
```
Then check that all is OK :
```bash
ruby -v
ruby 2.3.0p0 (2015-12-25 revision 53290) [x86_64-linux]
```
### Install rsync
To connect through ssh tunnel: first, you'll need to install rsync:
```bash
sudo apt-get install rsync
```
### Installation
That's easy:
```bash
gem install wordmove
```
### Usage
```bash
> wordmove help
Tasks:
  wordmove help [TASK]  # Describe available tasks or one specific task
  wordmove init         # Generates a brand new Movefile
  wordmove pull         # Pulls WP data from remote host to the local machine
  wordmove push         # Pushes WP data from local machine to remote host
```

### Links
1. [Wordmove](http://welaika.github.io/wordmove/)  
2. [How to setup an rsync server](http://www.linuxawy.org/node/12)  
3. [Installing Ruby 2.3 On Debian 8 (Jessie)](https://blog.tocconsulting.fr/installing-ruby-2-3-on-debian-8-jessie/)  
4. [Fix Error: invalid byte sequence in US-ASCII (Argument Error)](http://stackoverflow.com/questions/17031651/invalid-byte-sequence-in-us-ascii-argument-error-when-i-run-rake-dbseed-in-ra#answer-17031697)  