# Installation

## Docker Setup (Recommended)

### Prerequisites
- Ubuntu Jammy 22.04 (LTS)
- [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
  - [Manage Docker as a non-root user](https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user)
- [Download the docker installation script](https://github.com/tomervazana/make_sense_image_bbox_anotation/blob/main/run_make_sense.sh)

```
# Navigate to the installation script (Supposing its in Downloads folder for this example, change it if you need to)
cd ~/Downloads/

# Provide it with execute permissions:
chmod +x ./run_make_sense.sh

# Run the installation script
./run_make_sense.sh
```

Docker will start make-sense container, it will use port 3000 by default when it is available. 
Navigate to: `http://localhost:3000/` on your web browser

URL source on docker:
![make-sense default url.png](https://github.com/tomervazana/make_sense_image_bbox_anotation/blob/main/img/make-sense%20default%20url.png)

---

## Set Up the Project Locally (Not Recommended)
see: [make-sense docs Local Setup](https://skalskip.github.io/make-sense/local-setup/)

### Prerequisites
- npm `6.x.x`
- node.js `v11.x.x`

```
# clone repository
git clone https://github.com/SkalskiP/make-sense.git

# navigate to main dir
cd make-sense

# install dependencies
npm install

# serve with hot reload at localhost:3000
npm start
```

To ensure proper functionality of the application locally, npm 6.x.x and node.js v11.x.x versions are required. More information about this problem is available in the [#16](https://github.com/SkalskiP/make-sense/issues/16).