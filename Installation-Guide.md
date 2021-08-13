This guide shows you how to install Skylight.

## What do you need?

You will need 3 things:<br>
- A domain
- A webserver
- The latest SkyLight package
- A FTP program

If your searching for a good place to get a domain and webserver, check out [bHosted](https://www.bhosted.nl?ref=97f4c4a4b13e269e12cfd4f0352ba527).  
They offer great webhosting for a affordable price.

A great free FTP program is FileZilla: [filezilla-project.org](https://filezilla-project.org/)

## Installation

1. Login to your server using FTP
2. Find the root folder  
This is different per hosting provider, mine is `public_html`, located at `/domains/yourdomain.com/public_html/`)
3. Unzip the zip file you downloaded and upload it to the root folder.  
You can also upload to subdirectories, if you want to have SkyLight installed at `yourdomain.com/blog` for example.

## Setup

After installation there are a few important things to do:

#### 1: Change the password

This step is quite simple. The option to change the password is located at the settings panel in the "Security" section.

#### 2: Change installation directory

This step is only required if you installed SkyLight in a subdirectory. 

Go to the settings panel and scroll down to the "Advanced" section. Here, you will find the option "Installation directory". 

If you installed SkyLight in `yourdomain.com/blog`, you need to change this value to `/blog`. If you installed it at `yourdomain.com/news/blog`, you need to change it to `/news/blog`. Make sure to do this correctly, because otherwise the site will not function correctly.

#### 3: Enter site information

You can change the title, description, footertext, copyright text and other stuff at the settings panel in the "General" section.

#### 4: Download a theme

The default theme is named Ugly Blue, and that is because it is quite UGLY (and also blue). If you want to change this, you can download new themes from the Theme Gallery in the themes panel.

#### 5: Create some content

Now it is time to add some content to your beautiful website. There are some example posts and comments on your new site that teach you exactly how to do this, but here's  a short summary:

To post a new blogpost, go the the blog panel and click "Compose new post"

To post a new page, go the the pages panel and click "Add new page"

To Moderate comments, go to the comments panel and click delete on the comments you don't want to be displayed on your posts