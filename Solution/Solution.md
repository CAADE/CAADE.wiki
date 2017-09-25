# Architectural Overview

_Description_

## [Users](Actors)

 * _Actor_

## High level Use Cases

* _UseCases_

![Image](./UseCases/UseCases.png)

## Logical Architecture

_Description_

![Image](./Solution/Logical.png)

_Systems_

## Process Architecture

![Image](./Solution/Processs.png)

## Deployment model

_Description_

![Image](./Solution/Deployment.png)

## Physical Architecture

_Description_

![Image](./Solution/Physical.png)

_Systems_

## Deployment_
This is a Reference Architecture for the CAADE solution using Salt, Docker, Jenkins, and Gluster
### Salt Stack
1. Install Salt Master on Node 0
1. Install Salt Minion on Node[0-4]
1. Configure Salt states 
1. Configure Salt Pillar
1. Download Salt Formula for CAADE

### Install Gluster
1. Install Gluster on each of the nodes
1. Create Volumes for Gluster to use
1. Mount Gluster Volumes on all of the nodes.

### Docker Swarm
1. Using Salt Stack install 
1. Test Docker Swarm Installation
1. 
