Docker and it's VMs are quite a heavy to develop with Ruby on Windows. Here's a attempt at getting rid of launching Docker VMs everytime but staying on windows.

1. Install Ruby on Rails using RailsInstaller, being careful of using the 2.1 installer from : http://railsinstaller.org/en (I've been unable to install sucessfully the 2.2 version, though many tricks were tried to fix it)
2. Create you rails project using `rails new` (or your IDE if you use one)
3. Running `bundle install` will lead to a checksum error. You might want to either : 
    1. Install every missing gem manually
    2. Remove bundler of your project by running `gem uninstall bundler` and reinstall an older version (1.9 in my case) by running `gem install bundler -v 1.9`. You can now run `bundle install`.

Your project is now independent of docker. There may still be some work to do, according to databases, but you can use Ruby on Rails on a regular Windows console without getting in Docker

_Gabriel "Crumble_Z" Freitas_

> Getting rid of Windows? ;-)
>> _“It is unfortunate that he still has nonfree software in his computer. He needs to defenestrate it (which means, either throw Windows out of the computer or throw the computer out of the window).”_
>>
>> RMS
>
> Railsinstaller will give you SQLite out of the box. Although, you may have to rely on even more tricks to get Postgres or MySQL working as well. Good luck!
>
> You can make it lighter by removing the non required linked containers, e.g. memcached and mysql if you only want to use redis and postgres.
>
> If it is still not enough, I'd use a simple vagrant VM instead.
>
> If it is still not enough, go with the Nitrous or Cloud9 alternative.
>
> _Yoan_