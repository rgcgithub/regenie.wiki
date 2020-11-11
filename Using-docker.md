# Installing docker

First, you need to install docker on your computing system. Here are some guides to install it:
* Ubuntu: https://www.hostinger.com/tutorials/install-docker-on-ubuntu/
* Mac OSX: https://docs.docker.com/docker-for-mac/install/

# Create Regenie image

Once you have docker installed and running, you can use the following command to build the Regenie docker image

```
git clone https://github.com/rgcgithub/regenie
cd regenie
make docker-build ## Add 'HAS_BOOST_IOSTREAM=1' and 'MKL_EIGEN=root/' to compile with Boost Iostream and Intel MKL
```

This will build the Regenie docker image and you can check the list of available images using
```
docker image ls
```

# Running example commands

Sample regenie commands are included in the script 'test/test_docker.sh' in the Regenie source directory. To run these, you can use
```
make docker-test
```

If no issues are encountered, you should see a template command for running Regenie with docker at the end
```
docker run -v $(MOUNT_DIR):/docker/ regenie:v1.0.6.7 regenie ...
```