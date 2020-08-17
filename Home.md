# Updating Note

* [Gem & Bundler](https://sayaku.github.io/blog/2016/05/05/rubyde-rvm-gem-bundler/)

## Bundler command

> 不知為何自建 blog docker image 裡面的 `bundle` ( 指向 `/usr/jekyll/bin/bundle` ) 會卡住  
> `bundler` ( 指向 `/usr/local/bin/bundler` ) 就不會  
> 然後 `/usr/local/bin` 底下也有個 `bundle`，這個不會卡住  
> 目前統一用 `bundler` 比較不會出問題

```sh
bunlder install --clean # Install the dependencies specified in Gemfile. Remove any gems not present in the current Gemfile
bundler update # update all gems  
bundler update XXX # update XXX gem
bundler clean # Remove all unused gems in bundler directory
bundler list # list gems in Gemfile.lock 
bundler update --bundler # Update bundler
```
* [bundler update](https://bundler.io/man/bundle-update.1.html)
* [bundler install](https://bundler.io/man/bundle-install.1.html)  
* [How to update gems with Bundler](https://bundler.io/guides/updating_gems.html)
* [How to Upgrade to Bundler 2](https://bundler.io/guides/bundler_2_upgrade.html)


## Gem command

```
gem update # update all gems
gem update --system # update RubyGems  
gem install bundler # install latest bundler
gem list # list all gems
``` 

* [RubyGems gem cli](https://pjchender.github.io/2017/09/25/%E6%8C%87%E4%BB%A4-rubygems-gem-cli/)