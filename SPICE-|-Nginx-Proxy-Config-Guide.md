Nginx, along with many other webserver options, are incredibly powerful tools of which many people do not realize the full potential of. This guide will outline how the filestructure of Nginx is laid out but also to provide working examples of various methods of which one could use Nginx to achieve different functional goals.

## How Nginx is Laid Out

While it may look really confusing at first, at least with less-sophisticated systems, the layout of Nginx is pretty simple. The primary files and directories you should know about are:
- nginx.conf
- conf.d

### nginx.conf

As you may have guessed, nginx.conf is responsible for dictating a lot of the host-wide functionality of the service. While you can take a more in depth look at most of this functionality [here](https://google.com), the only thing I'll point out is the lines containing the following:

include /etc/nginx/conf.d/*.conf;
include /etc/nginx/sites-enabled/*

These are a couple of lines to point out because, depending on your method of setting up your Nginx modules, you're likely better off commenting out the include of the directory you're not using to prevent any unintended functionality where Nginx is finding configs for the same subdomain in both directories.

### conf.d

While it pains me to say this, conf.d is the better choice in organizing configuration files in Nginx. As you may or may not know, historically, we would use the sites-available/sites-enabled structure (though only strictly for debian-based OS's) to dictate whether or not a site should be present depending on whether or not you have a sym-link present in sites-enabled to a config in sites-available. However, due to it's presence only on Debian and the admittedly more intuitive method of conf.d filestructure, I'll be moving forward with conf.d in this guide. I will, however, include a segment at the end of this guide on sites-available/sites-enabled since it's something that you'll very likely run into at some point or another (older infrastructure, etc.).





.conf files for your subdomains. In Nginx's current state, the whole conf.d | sites-available/sites-enabled dichotomoy can be a little confusing, however there's a bit of useful information I think I can provide for this situation. While I (and many others, to my knowledge) prefer the sites-available/sites-enabled setup where you can just set a sym-link in sites-enabled to easily manage what sites are enabled vs. disabled, this isn't really the best practice nowadays. At this point, not only is sites-enabled/sites-