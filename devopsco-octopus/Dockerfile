FROM ubuntu:24.04

RUN apt-get update && apt-get install -y lsb-release

RUN apt-get install wget -y

RUN wget -q https://packages.microsoft.com/config/ubuntu/24.04/packages-microsoft-prod.deb

RUN dpkg -i packages-microsoft-prod.deb

RUN apt-get update

RUN apt-get install powershell unzip -y

RUN curl -L https://github.com/OctopusDeploy/cli/raw/main/scripts/install.sh | bash

LABEL description="A utility docker image for circleci/github actions that contains the tools needed to deploy simple Octopus Deploy projects \
Provided as-is with no warranties implied"