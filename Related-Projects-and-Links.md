# External Repository Links

The script in this repository pulls and runs an image from Docker Hub. Here are some convenience links for those who want to dig deeper, or tweak settings that are beyond the scope of the script.

* [`ajkerrigan/crashplan` image repository on Docker Hub](https://hub.docker.com/r/ajkerrigan/crashplan/)
* [Dockerfile and supporting files used to build the image](https://github.com/ajkerrigan/docker-containers/tree/master/crashplan)

# Alternative Projects

Other approaches that also use Docker:

* [Mike Tabor's How-To Blog Entry (May 2016)](https://miketabor.com/run-crashplan-docker-synology-nas/): This is a nicely written article which relies on the `jrcs/crashplan` Docker image. I haven't tried it myself, but the walkthrough is readable with plenty of screenshots.
* [Michael Shadle's How-To (December 2015)](https://michaelshadle.com/2015/12/04/crashplan-in-docker-on-synology): This also relies on the `jrcs/crashplan` image.

If Docker is not an option:

* [Crashplan Package at PC Load Letter](https://pcloadletter.co.uk/2012/01/30/crashplan-syno-package/): Crashplan is painful to run on a Synology NAS that doesn't support Docker. It requires babysitting and troubleshooting after nearly every upgrade. If you need to run it for some reason though, this package is still the best option.