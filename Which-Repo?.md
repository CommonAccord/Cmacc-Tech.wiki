The naming scheme is that:

1. A repository called Site-Foo will have a folder called Doc/Foo that is the official, most up-to-date version on the subject "Foo."  It can have other documents, too, but those are in support and aren't official.  (Soon I hope that we will solve this management problem, with a git function or via browser-based rendering.)  

1. Site-Foo also contains all the stuff needed to make a whole site - and to present the site, fully functioning - as foo.commonaccord.org.  (Done automatically through Heroku.) Each update ("commit") to Site-Foo cause a generation of the web site foo.commonaccord.org with the new materials.  (Note: you CAN edit documents at foo.commonaccord.org, but whenever we update the github repo, those materials get thrown away.)

1. Soon I hope that we will no longer need to have all the other stuff, and the repo Doc-Foo will have all the foo documents. 

1. Not all subjects have a separate repo, so also look in [commonaccord.org](http://commonaccord.org) and elsewhere.
