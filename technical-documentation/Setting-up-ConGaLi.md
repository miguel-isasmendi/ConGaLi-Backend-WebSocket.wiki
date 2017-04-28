This are the instructions needed to run ConGaLi on your local environment.

This configuration uses a local installation of istambul for coverage, so you won't need to run any particular script before the build process. There are possible failures running Istanbul on Windows so, if any issue arises, yo will have to investigate on that direction.

This server is configured and is suggested to be tested along with the Web fronted developed along, although you can use whenever client you like, as long you provide the propper data to this endpoint.

##&nbsp;<img src="../images/toolbox.png" alt="Build Setup" width="22px"> Build Setup

``` bash
# install dependencies
npm install

# serve at localhost:3000, opens port for debugging process.
npm run dev|

# serve at localhost:3000
npm run app

# run unit tests
npm run unit

# run coverage
npm coverage

# run all tests
npm test
```
