# EnvInject Teamcity Plugin

## Purpose

An EnvInject plugin for Teamcity. The inspiration is from https://wiki.jenkins-ci.org/display/JENKINS/EnvInject+Plugin. Basically there will be teams/companies that have their environment variables in some properties files which should be initialised on Builds. This plugin provides a runner for this purpose

## Features
* Ability to load/configure parameters on a Teamcity build from either a properties file (that is visible to the agent) or directly using a text area provided.
* Properties are specified as key value pairs
* Ability to configure system/environment/configuration parameters in Teamcity
* Ability to compose property values from existing system/environment/configuration parameters.

When this plugin is installed there will be a new "Runner" i.e, when you edit your build type/job you will see a runner named "Inject Environment Variables". You can use this to provide properties from a file or directly inlined into the text area.

## Example

If you place the following in a properties file and configure the path in the build step

