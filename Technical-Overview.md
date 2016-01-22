The site uses the Jekyll static site generator. The build process happens on Travis CI which pushes the output back to GH for serving via GitHub Pages. CloudFlare sits between GH and the end-user to supply SSL/TLS and cachy/CDN features.

Content is in _content. News/blog in _posts.

Assets and other small binaries are stored in the repo.

Photos and all editor added images are stored on SmugMug, the smug_picture_tag plugin deals with retrieval of these assets.

Show data is stored *somewhere* in the repo, a common ID with the ticketing system is used to allow bookings.