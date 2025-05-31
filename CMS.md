# CMS
Looking to build or manage a website without the hassle of coding? A Content Management System (CMS) is the solution you need! Whether you're running a blog, an e-commerce site, or a business page, a CMS makes it easy to create, update, and organize content—all with a user-friendly interface. No technical expertise required! Discover how a CMS can save you time, simplify your workflow, and help your website grow seamlessly. Let’s dive in!

## Setup

In my example I'll be using [WordPress](https://wordpress.com/).

First we need to get the image form Docker Hub. This can be done using the following command.

```bash
docker pull wordpress
```
![afbeelding](https://github.com/user-attachments/assets/46407a32-94de-465e-9b16-61c4c082c245)

In this same folder I added a file called docker-compose.yml with the following contents:
```bash
services:

  wordpress:
    image: wordpress
    restart: always
    ports:
      - 8080:80
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: exampleuser
      WORDPRESS_DB_PASSWORD: examplepass
      WORDPRESS_DB_NAME: exampledb
    volumes:
      - wordpress:/var/www/html

  db:
    image: mysql:8.0
    restart: always
    environment:
      MYSQL_DATABASE: exampledb
      MYSQL_USER: exampleuser
      MYSQL_PASSWORD: examplepass
      MYSQL_RANDOM_ROOT_PASSWORD: '1'
    volumes:
      - db:/var/lib/mysql

volumes:
  wordpress:
  db:
```

Then by using the command ```bash docker-compose up -d``` I start the database.

![afbeelding](https://github.com/user-attachments/assets/74ba9900-51bc-427b-8769-0d0793844d0a)

Now that our Docker containers have been created and started, we can move on to the next step: installing WordPress.

Open your web browser and go to the following URL: http://localhost:8080/

A installation wizard will appear, follow it's instructions.

![afbeelding](https://github.com/user-attachments/assets/79d3449e-9d67-4eba-a155-03a737fd4825)

![afbeelding](https://github.com/user-attachments/assets/bb6de5df-e284-4d21-b270-63e91dc2b821)

Now that's all out of the way, we can finally begin.

![afbeelding](https://github.com/user-attachments/assets/7a83a1bd-df7b-4aa0-acbb-aad2eeeb6c56)

## General info
Here are a few key features you'll see in the Dashboard:
* Themes

    Appearance > Themes: You can change the look and feel of your website by selecting a theme. WordPress comes with a default theme, but you can browse free themes or install premium ones. You can also customize themes further using the Customizer.

* Plugins

    Plugins > Add New: Plugins are like apps for your website. They add functionality, such as contact forms, SEO tools, or social media integrations. You can search for plugins, install, and activate them easily.

* Pages & Posts

    Pages > Add New: This is where you can create static pages, like "About Us", "Contact", or "Privacy Policy."

    Posts > Add New: This is where you create blog posts. If your website has a blog section, this is where you'll publish articles.

* Settings

    Settings > General: You can set your website’s title, tagline, and time zone.

    Settings > Permalinks: You can choose how the URLs for your posts and pages will look (e.g., domainname.com/about-us).

* Customization

    Appearance > Customize: This gives you a live preview of your site as you make changes. You can customize colors, fonts, header settings, and more depending on the theme you’re using.

* Widgets & Menus

    Appearance > Widgets: Widgets are small blocks that you can place in sidebars, footers, or other areas of your website. Examples include search bars, recent posts, and social media links.

    Appearance > Menus: Here, you can create navigation menus for your site, making it easy for visitors to explore different pages.

* Media

    Media > Add New: This is where you can upload images, videos, and other media to use in your posts and pages.

* User Management

    Users > All Users: You can manage other users who have access to your site, and assign different roles like "Editor", "Author", or "Contributor".

## Customizing our page

First as described above, we best begin by choosing a theme.
To keep it simple, I went to Appearance > Themes, chose add new, and searched for Personal Resume.

![afbeelding](https://github.com/user-attachments/assets/0ae74f78-e6b8-47db-a905-c27cd91caf53)

This was what I found and will be using. It's as simple as pressing install, waiting a few moments and pressing activate.Now we have this:

![afbeelding](https://github.com/user-attachments/assets/8f80cbde-5599-4dab-ad17-fe85a4c1bea6)

Now we're getting somewhere! Now to change further details in this you see in the previous image top left the customize button. Click that and your own adventure can begin.

![afbeelding](https://github.com/user-attachments/assets/11b90036-7453-4e9b-8acd-b6b0505e100f)

Good luck and have fun! 