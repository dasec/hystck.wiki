# Installation of hystck

Hystck is a framework that consists of two distinct parts as we described in [the architecture section](https://github.com/dasec/hystck/wiki/Architecture). For that reason
it is mandatory to install hystck on both, the host and the guest system. In the next sections we will show how that
installation can be done.

Once you have finished the installation process, visit [the first run section](https://github.com/dasec/hystck/wiki/Installation#First-Run) for some help on getting started with hystck.

It is recommended to install the service VM before you install the guest components.

## Content

1. [Configuration of install paths and values](https://github.com/dasec/hystck/wiki/Installation#Configuration-of-install-paths-and-values)
2. [Installation Host (physical or primary virtualized machine)](https://github.com/dasec/hystck/wiki/Installation#Installation-Host)
3. [Installation Guest (virtual machine)](https://github.com/dasec/hystck/wiki/Installation#Installation-Guest)

    3.1 [Guest - Windows](https://github.com/dasec/hystck/wiki/Installation#Windows)

    3.2 [Guest - Linux](https://github.com/dasec/hystck/wiki/Installation#Linux)
4. [Service VM](https://github.com/dasec/hystck/wiki/Installation#Service-VM)






## Configuration of installation paths and values

In case you want to use the automated installation scripts for either the host or the guest machines, it is recommended
to read the [config file page](https://github.com/dasec/hystck/wiki/Installation) and make adjustments if necessary before proceeding with the installation.


## Installation Host

Here we will describe how to install the host part of hystck on a physical machine.

For this **Ubuntu 19.10** is the recommended OS. Other Ubuntu distributions will work as well, but the automatic setup
script might need some alterations depending on your distribution.

In-depth instructions can be found [here](https://github.com/dasec/hystck/wiki/Host).

## Installation Guest

### Windows

### Linux

## Service VM





## First Run

After the successful installation of the hystck framework you should test that everything works as expected.
Run *python examples/testrun2.py firefox thunderbird veracrypt*. This calls a testing script that tests all functions of
the applications provided as parameters. If this script runs without errors all applications and prerequisites are
installed correctly. The next step will be implementing your own scenarios or using the generator.

