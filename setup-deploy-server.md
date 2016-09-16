### Itamae usage.

**■ Server constitution**  
* local
  * deploy (itamae installed)
    * web1
    * web2
    * dbm

**■ install rbenv in deploy**  

1. `$ sudo apt-get install zlib1g-dev libssl-dev libreadline-dev libyaml-dev libsqlite3-dev sqlite3 libpq-dev libxml2-dev libxslt1-dev libcurl4-openssl-dev libffi-dev`
2. `$ sudo -s`
3. `# cd /usr/local`
4. `# git clone https://github.com/sstephenson/rbenv.git rbenv`
5. `# git clone https://github.com/sstephenson/ruby-build.git rbenv/plugins/ruby-build`
6. `# rbenv/plugins/ruby-build/install.sh`
7. `# vi /etc/profile.d/rbenv.sh`  
`export RBENV_ROOT="/usr/local/rbenv"`  
`export PATH="${RBENV_ROOT}/bin:${PATH}"`  
`eval "$(rbenv init --no-rehash -)"`  
8. `# . /etc/profile.d/rbenv.sh`
9. `# rbenv install 2.3.1`
10. `# rbenv rehash`
11. `# rbenv global 2.3.1`
12. `# gem install bundler --no-ri --no-rdoc`
13. `# mkdir -p /var/deploy`
14. `$ chown -R vagrant:vagrant /var/deploy`
15. `$ cd /var/deploy`
16. `$ git clone https://github.com/label8/itamae-recipe.git/ ./`
17. `$ . /etc/profile.d/rbenv.sh`
18. `$ bundle install --path vendor/bundle`

**■ itamae command in deploy server**  

_rbenv recipe_  
`$ bundle exec itamae ssh -h 192.168.xx.xx -i /home/vagrant/.ssh/id_rsa_web1 -y nodes/rbenv.yml -l debug recipes/rbenv_recipe.rb`

_nginx recipe_  
`$ bundle exec itamae ssh -h 192.168.xx.xx -i /home/vagrant/.ssh/id_rsa_web1 -l debug recipes/nginx_recipe.rb`