# Implement 3D Scene Visualization Support using Potree and Integrate with MapMint
## Google Summer of Code 2021
- Student: Aryan Kenchappagol
- Mentor 1: Gerald Fenoy
- Mentor 2: Rajat Shinde
- Organization: OSGeo
- Developer Community: ZOO-Project

## Abstract:
MapMint is a web-based Geographic Information System (GIS), which is designed to
facilitate Spatial Data Infrastructure (SDI) deployment. In order to make use of the
spatial information in an efficient and flexible way, the Spatial Data Infrastructure (SDI),
geographic data, metadata, tools and the users are connected through a framework in
an interactive manner. Users can build their own maps and web-applications as
MapMint combines various different softwares in a complete and coherent web mapping
platform. These web-services are built on top of the ZOO-Project.


The ZOO-project is a Web Processing Service (WPS) whose implementation is done
using C, Python and JavaScript. The ZOO Project allows individuals and groups to
create new and innovative web services and applications. It is very flexible in terms of
data input and output so as to process any kind of data stored locally or accessed from
databases and remote servers. Most importantly this excels in processing of data and
integrates new or existing spatial data infrastructures as it communicates with web
servers and can integrate web mapping clients.
Speaking about MapMint, it allows various tasks related to the implementation of SDI
from a modular and user friendly administration interface. Thus users can -
- Import/Store and raster the GIS data
- Compose and save maps in the form of projects
- Configure and run a cartographic portal

## Changes throughout the Project

- MapMint Installation with Ansible Scripts:
Created [Pull Request](https://github.com/mapmint/ansible-roles/pull/10) on MapMint Ansible Roles to adapt change in the r-cran.yml file needed and which is necessary to access the MapMint instance. 

- Tested the installation on OSGeo Live 13 and Ubuntu 20.04 Operating Systems and created a documentation for the same. [Link](https://github.com/aryanxk02/3D-Visualization-Support/wiki/Set-up-MapMint-Instance) to setting up instance step by step with information on Prerequisites and commands to be followed.

- [Visualization of Models](https://github.com/aryanxk02/3D-Visualization-Support/blob/main/uploads/app.js) - CityGML, imagery, las, json, tileset.json, glb, obj, glTF can be done with Generalized Cesium API script with iON Dashboard.

- A much easier way with which MapMint instance can be accessed/setup on your machine is by pulling the official Docker Image. This [documentation](https://github.com/aryanxk02/3D-Visualization-Support/wiki/Set-up-MapMint-and-ZOO-Project-with-Docker) enables users to follow the steps needed to achieve the same, including - setting up environemnt, pulling images from Docker Hub, Cloning Repositories followed by Building them.

- Added code titled - "MapMint 3D viewer" which shows up four Featured Demos on the homepage. Locally these files don't load considering their dynamic content so a Live Server suits best for this purpose. These models are completely built on [ThreeJS](https://threejs.org/) considering its efficiency in rendering 3D models of the type - glTF, obj along with mtl format for adding mesh and texture on these models to realistic view purposes. Here's the link to the [source code](https://github.com/aryanxk02/3D-Visualization-Support/tree/main/3D-Support/website).

- The What, How, Why for all the Featured Demos present; can be accessed from this documentation I wrote as suggested by Rajat. [Related Link](https://github.com/aryanxk02/3D-Visualization-Support/wiki/Featured-Demos:-ThreeJS) to be followed where the entire setting up of ThreeJS on which the models are developed can be found right from setting up the environment, importing modules, creating scene and its different parameters, etc.

- To accommodate the above changes, volumes under the [docker-compose.yml](https://github.com/aryanxk02/3D-Visualization-Support/blob/main/Ubuntu-20.04/docker-compose.yml) files is added.


- The [Template](https://github.com/aryanxk02/3D-Visualization-Support/blob/main/3D-Support/Source/renderModels.js) which accepts the fetched data from users and loads for the visualization.
- 