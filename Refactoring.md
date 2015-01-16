## What is this?

Dokku started as a 100 line Bash script that managed the workflow around deploying Heroku apps to Docker containers on any standard Ubuntu host. And thanks to the fairly early addition of a plugin system, the project's capabilities have been greatly expanded by the community.

A year and a half later, though it went through a period of disrepair, a few stepped up to get the project back on track. Bugs were fixed, features were added, some refactoring happened. However, nothing to the degree I've had in mind. For the last year I've had a re-architected version of Dokku in mind that until the Deis sponsorship I haven't been able to spend time on.

Here I'm going to explain what I had in mind so that myself, maintainers, and contributors can combine forces to make this happen. But this is intended to be a living document based on discussions around it in `#dokku`.

## What's already great about Dokku?

Whatever we do, we don't want to abandon what makes Dokku great. Here is my breakdown of what makes Dokku great.

#### Bash

Love it or hate it, Bash is a big reason for Dokku's popularity across web developer communities. Even though most aren't great writing good Bash, it's accessible and familiar enough to read and hack on no matter what your primary language is. The shell model also suggested the plugin hook model that's been so central to Dokku.

#### Components

Most of the real work of Dokku is done by: Docker, buildstep, nginx, and sshd. Some smaller components such as pluginhook, sshcommand, and previously gitreceive helped glue everything together. Dokku itself is just a distribution of these components and a core workflow script and system of hooks. This made Dokku extremely learnable; first you'd start with the heart of Dokku, a 100 line (now 200 line) script, then move on to clearly defined components and core plugins. The components also lead to reuse and remixing, and helped spawn or support a number of other projects. 

#### SSH

The main interface to Dokku is git and the command line, both provided by SSH. For developers, it meant commands could be added as shell scripts. For users it meant no client was necessary other than a standard SSH client. The "normal" way of doing this is to design a REST API, build a web application, and write and distribute a client to use the API. We skipped all this, but still had a simple and secure interface with comparable user experience by leveraging SSH. 

#### Plugins

Being so simple and hackable meant it was easy to make changes and customizations to Dokku. But it wasn't until plugins were introduced that these could be shared by the community. The plugin system also helped further modularize core Dokku functionality. But the real value came from users sharing their integrations and new features, some of them making their way back into Dokku.

#### Single Host

The focus on being a single-host PaaS seemed like it would limit Dokku to being just a toy. And it is a fun toy! But the simplicity it has over real distributed, multi-host PaaS projects has made some users even prefer it for production use. The single host model definitely has a market; from personal use, to development environments, to application staging, to real production use. Dokku has more *varied* use than its more complex "production-grade" multi-host counterparts. 

#### Nginx

If you're deploying a web application the old fashioned way, you're probably going to be using Nginx. So why introduce something different here? Although there are lots of fancy new solutions, Nginx is robust and familiar. It's the modern industry standard for a reason. 

#### Quick Start

From the beginning, Dokku had been optimized for getting started quickly. Near instant gratification. As an example, in the early days, the Docker Hub was even slower than it is today. It was faster to download buildstep from S3, which helped keep Time to First Deploy under 5 minutes, as the [original demo video advertised](http://vimeo.com/68631325). As another example, configuration isn't necessary to get started, it just works right out of the box, trying to be intelligent about hostnames and virtualhosts. Creating apps before deploying is unnecessary because that just adds an extra step and barrier to seeing your app running on your own private Heroku. 

## What can be better about Dokku?

So almost all of the above areas can be improved, but at a high-level, here are some of the fundamental, foundational changes I have in mind for Dokku.

TODO (no i already know, I just have to write it!)

#### Plugin Installation

Are you a new user? Need to deploy an app with mysql? Tough luck picking a good plugin. We have no real plugin standards, and there aren't any ways for developers to automatically test their plugins against the latest version of dokku.
