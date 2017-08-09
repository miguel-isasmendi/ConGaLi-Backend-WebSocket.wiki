[**HOME**](Home) > [**TECHNICAL DOCUMENTATION**](ConGaLi-Technical-documentation) > **SETTING UP CONGALI**

This are the instructions needed to run ConGaLi on your local environment.

This configuration uses a local installation of istambul for coverage, so you won't need to run any particular script before the build process. There are possible failures running Istanbul on Windows so, if any issue arises, yo will have to investigate on that direction.

This server is configured and is suggested to be tested along with the Web fronted developed along, although you can use whenever client you like, as long you provide the proper data to this endpoint.

## &nbsp;<img src="./images/toolbox.png" alt="Build Setup" width="22px"> Build Setup

### Using NPM

```
# install dependencies
**npm install**

# serve backend at localhost:3000, opens another port for debugging process.
**npm run dev**

# serve backend at localhost:3000
**npm run app**

# run unit tests
**npm run unit**

# run coverage
**npm coverage**

# run all tests
**npm test**
```
### Using Docker

#### Create new DB container: localContainerName
```
docker run -i -t --name localContainerName -p 3000:1996 image_name
(ctrl-c) to stop command

docker start localContainerName
docker network connect localNetworkName localContainerName
```
#### Build new WebSocket Backend bundle image:
```
cd {project-root}
docker build -t remoteurl/image_name:version .
// write a script to update the local version of the app
```
