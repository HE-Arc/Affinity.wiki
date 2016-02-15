Docker and it's VMs are quite a heavy to develop with Ruby on Windows. Here's a attempt at getting rid of launching Docker VMs everytime but staying on windows.

1. Install Ruby on Rails using RailsInstaller, being careful of using the 2.1 installer from : http://railsinstaller.org/en (I've been unable to install sucessfully the 2.2 version, though many tricks were tried to fix it)
2. Create you rails project using `rails new` (or your IDE if you use one)
3. Running `bundle install` will lead to a checksum error. You might want to either : 
    1. Install every missing gem manually
    2. Remove bundler of your project by running `gem uninstall bundler` and reinstall an older version (1.9 in my case) by running `gem install bundler -v 1.9`. You can now run `bundle install`.

Your project is now independent of docker. There may still be some work to do, according to databases, but you can use Ruby on Rails on a regular Windows console without getting in Docker

_Gabriel "Crumble_Z" Freitas_

> Getting rid of Windows? ;-)
>
> _Yoan_