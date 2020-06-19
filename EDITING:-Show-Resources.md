Show Resources are our way of offering downloads and links to files that will be useful for making shows at the theatre. 

They are handled using an include tag, referencing either the single file or the group of files to list. See the [include tags wiki page](https://github.com/newtheatre/website/wiki/Includes#resource-cards-resource_cardhtml) for more info on the include tag.

# Show Resource Fields
## Name
The name that will appear for the resource (easy enough)
## Description
Some longer text about the resource
## Colour 
Pick from any of the [brand colours](https://newtheatre.org.uk/branding/) (eg. `purple-dark` or `stuff-crimson`). 
## Link 
The link to the file. See [Storage Options](#storage-options) below for how to get your link.
## File-type
A [fontawesome file icon](https://fontawesome.com/icons?d=gallery&q=file&m=free). Any icon that begins `file-` eg. `file-pdf`. _Special case: `folder` will work_

# Storage Options

To add a file to the Show Resources page, you need to host that file somewhere. You can put it on this repo, or link to it from elsewhere (such as the NNT Google Drive or even Smugmug).

## 1. Under /static 
**Best for pdfs and things that otherwise don't change much**

### Via GitHub

Upload your file to https://github.com/newtheatre/website/tree/master/static, in a subfolder if you wish. The link to this file will then be `https://newtheatre.org.uk/static/ ... ` (eg `https://newtheatre.org.uk/static/technical/making_lights_flash.pdf`
The advantage of using GitHub means that you can pick a directory and organise things more sensibly.

### Via Forestry

Upload your file to the media manager. Select the file and click the 'Copy URL' button.
Everything uploads to /static/, so you can't organise it neatly. But it does get the job done quicker!

## 2. Externally

You can also host files elsewhere, such as on Google Drive, and paste the public link in the link field. 

### Google Drive

**Best for sharing Drive items (docs, sheets) that aren't pdfs; things that change; or whole folders of content**

Select the file, and select share. You will need to make sure that it is accessible with anyone who has the link (not just anyone in the organisation who has the link). You probably want those people to be view-only.

### Still with pretty links

You could even then make a new file on the website with a redirect, so you get a pretty link that redirects to a Google Drive file...

Eg:

```yml
---
permalink: "/static/packs/show-pack/"
redirect_to: "https://drive.google.com/filelinkthingy"
---
```

Thus, `htttps://newtheatre.org.uk/static/packs/show-pack/` would redirect to the externally hosted file.