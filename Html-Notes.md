# Resources
- [HTML5 Boilerplate](https://html5boilerplate.com/)
- [HTML and CSS validator](https://validator.w3.org/)
  - It has a [github repo](https://github.com/validator/validator) that talks about the api and the docker image.
- [Codepen](https://codepen.io/)
  - A portfolio like site to display the power of HTML and CSS (with some use of JS).
- [inkscape](https://inkscape.org/)
  - Tool to create SVGs ( Scalable Vector Graphics)
- [tinypng](https://tinypng.com/)
  - PNG and JPEG compression/optimization
- [MDN page detailing how to handle common HTML and CSS problems](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Cross_browser_testing/HTML_and_CSS)
- [Favicon generator](https://favicon.io/favicon-converter/)
  - Takes your square image and generates the different sizes your need for favicon icons.
- [HTML Spec](https://html.spec.whatwg.org/)
  - Very informative and has plenty of examples and tutorials.
- [How to read the CSS spec](https://www.w3.org/Style/CSS/read.en.html)
  - Guide to how you should go about reading the CSS Spec.


# Docker Notes:
## Nginx example:
- Assumption: Your index.html file is located at `/home/crazcalm/Documents/Github/HTML5_boilerplate`
- `podman run --name some-nginx -p 8080:80 --rm -v /home/crazcalm/Documents/Github/HTML5_boilerplate:/usr/share/nginx/html:ro -d nginx`

The above command creates a new container with the following properties:
- name `some-nginx`
- mapping container's port 80 to your localhost:8080
- creates a volume that maps `/Documents/Github/HTML5_boilerplate` to the containers `/usr/share/nginx/html` (the `:ro` is for Read-Only)
- `--rm` will remove the container after it stops
- `-d` run the container as a daemon
- `nginx` is the name of the container you are pulling from online (most likely docker hub or Quay.io ). 
