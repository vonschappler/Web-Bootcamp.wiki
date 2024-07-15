## Computer File paths

The easier way to understand what file paths are, it to simply think about those as a set of directions from the current folder to a different unique location to another folder or file on our hard drive.

There are many ways used to navigate through files on your computer. The most common one is by graphically (using the operational system user interface) to click on folders and or files which we desire to go to.

Another way is using the concept of paths by using the CLI (command line interface) with the command `cd` (this stands for `change directory`) followed by the location of a folder we want to go.

These locations provided on the CLI can either be both **absolute** or **relative**. Absolute paths relates to the **whole** path from the root of the hard drive until the folder / file of destiny, while relative paths relates to the path of our destiny file / folder if we start from the current location we are, being most used in webdevelopment.

Below there are some of the most used commands on CLIs to navigate through files:

```powershell
# shows the current directory
pwd

# navigates to the folder given by <folder_name> if folder_names is a subfolder of the current_location
cd .\<folder_name>
# example
cd Projects

# goes back to the previous folder
cd ..

# navigates to the root directory of a hard drive
cd /

# navigates to the folder given by <folder_name> from the root directory, usually relative to the root of the hard drive, eg. c, d, e and so on
cd .\full\path\to\<folder_name>

# navigates to the folder given by <folder_name> from the a hard driver to another, then changes to the destiny hard drive,
# where <destiny_root> is usually the given letter of a hard drive
cd <destiny_root>:\full\path\to\<folder_name>
<destiny_root>

# example
cd D:\MyProjects\Project_01 # while being on C drive
D:

# example
cd C:\Users\public\Desktop\Projects
```

> [!important]
> The commands above are listed for Windows based operational system and used on **powershell**.
>
> One or more commands may differ depending on your operational system and on the CLI / shell used!

> [!note]
> In web development when working with paths, we have to consider a few things:
>
> 1. We make use of the notation `..` in order to move up "one level" in our file system folder structure
> 1. We make use of the notation `.` to remain on the same "folder level" in our file system folder structure
> 1. `\` should be replaced by `/`, so instead of using for example `.\images\image.png` we use `./images/image.png`

<hr>

## What are Webpages?

As discussed before, HTML stands for **HyperText Markup Language**, which means that we make use of markups to create the contents of this file.

We also already have some knowledge about the **anchor** tag, which is used to create links between a webpage to another webpage or site.

When we join those two concepts and stat creating multiple HTML files that are placed inside the same project, with links between them, we have then what we can **Multi-page websites**.

```mermaid
sequenceDiagram
  participant index.html
  participant about.html
  index.html->>about.html: #lt;a href='./about.html'>About#lt;/a> in index.html
  about.html->>index.html: #lt;a href='./index.html'>Home#lt;/a> in about.html
```

> [!note]
> The diagaram above shows a simple representation on how multiple-pages websites are. There we have a file `index.html`, which contains an `anchor tag` that links index.html to `about.html`. When clicked on that, we are then sent to the contents of the file `about.html`, which now containers a `hyperlink` to `index.html`, which, when clicked, redirects us back to `index.html`.

<hr>

## The HTML Boilerplate

So far, up until this moment, we have working with HMTL files, but without making use of any strucuture. Here we need to point out an important thing: **just like any other documents, such as letters, articles, and many others, HTML files also have an strcuture**, and this strucutre is called the **HTML boilerplate**.

Essentialy, this boilerplate consists into two parts:

1. **Head** - defined by the the `<head>` tag, which is used to add extra information about the HTML file, like for example the **title of the page**. This part is not visible when the website is displayed on the browser
1. **Body** - defined by the `<body>` tag, this is the appropared place for the website contents and this is what will be displayed on the browser

The code below shows the basic structure of an HTML file. If you, as a developer are using VsCode, this can easly be creacted by using the default snippet `!` then pressing `enter` while inside **ANY** file with the extension HTML.

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
  </head>
  <body></body>
</html>
```

> [!important]
> Even though an HTML file have two parts, the default boilerplate comes with some extra lines, as detailed below:
>
> 1. DOCTYPE - this tells the browser which version of HTML we are using to write the file - the current version is HTML5
> 2. `<html lang='en'></html>` - this is the tag that indicate the begin and end of our HTML code. The attribute lang inside this tag specifies the language of the content of the page and this attribute is important to be declared because screen readers will take this defined language to help visual imparied users to understand the contents of the website
> 3. `<meta attribute=value />` - this is a tag that tells the browser some sort of metadata that will help the browser in displaying the website correctly - the most common used attribute in this tag is the charset, which specifies which type of character is being used in the HTML file, but we can have as many meta tags as necessary, each one with a different metadata definition
> 4. `<title>` - this is the tag that sets the page title, which is displayed on the browser when the HTML file is opened
> 5. This is where the indentation concept comes really important, because the correct indentation helps us, developers, to easly understand the structure of the website and make sure that any tags created have their respective closing tags (when not working with void elements)

<hr>

## How to host a website on Github

Webhosting is the process on which we make websites available to anyone on the internet, so that when an user types on their browser the corresponding URL to our hosted site, the site is then displayed on their computer.

```mermaid
flowchart LR
  subgraph a["Local Development Environment"]
    local
  end
  subgraph b["Online Environment"]
    server["Web server"]
    internet["Internet"]
    user["User"]
  end
subgraph local[Project Folder]
  direction LR
    f1
    f2
    f3
end
f1["index.html"]
subgraph f2["/public"]
  direction LR
  f2_1["contact.html"]
  f2_2["about.html"]
end
subgraph f3["/assets"]
  direction RL
  f3_1["image1.png"]
  f3_2["image2.png"]
end
local -- is sent to --> server
server -- is connected to --> internet
user -- has access to --> internet
```

One of the easiet ways to host our website on the internet is by making use of [Github](https://www.github.com) and taking advantages of **Github pages**.

Each account on **Github** allows the user to host a static website (the set of files created in local development) when the github pages is properly setup, as described below:

1. Either login or create a new account on github
1. Click on the `+` icon to create a new repository
1. On the screen that shows up, give a name to the repository and fill up the other fields
1. Set the repository as public, or else it's not possible to convert it into a website
1. Click on the button create repository

With te new reposutory created, there are many different ways of uploading files to the repository created, but the easiest way is to click on the `Upload files` button on the page that shows as soon as the repository is created.

That will show up a dialog on which we can navigate to the folder where our local files were created, and then after having all those files selected, we can upload them and then click on the button `Commit changes`.

 After all the required files are ulpload to the the repository, the next step is  to enable **Github pages** for that repository:

1. Click on the `Settings` button
1. Click on `Pages` link
1. On the page that loads, there will be a few drop down menus - the one that we need to change is under `Branch` section of the page, where originally it'll be showing `None`.

    There we need to select the option `main` and then save the changes.

If everything goes as expected, it should be able to see a small pop-up that displays the url for the website and a button `Visit site` - click on the button and check if you can see your website.


> [!note]
> Keep in mind that the whole process on the 3rd step above can take up to 10 minutes, depending on how busy **Github** server are