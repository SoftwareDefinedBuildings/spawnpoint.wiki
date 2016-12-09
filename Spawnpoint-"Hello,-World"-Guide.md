# Spawnpoint's "Hello, World"

This guide will show you how to write a simple program that uses the Bosswave Python bindings for communication and how to deploy this program so that it runs on a Spawnpoint instance.

## Installing the Python Bindings

To install the Python bindings, you will need `git` and `pip` on your system. Currently, the bindings support only Python 2.

First, clone the `bw2python` GitHub repository (located at https://github.com/SoftwareDefinedBuildings/bw2python).

From within the newly created `bw2python` directory, run
```
pip install .
```
Note that you may need to use `sudo` for this command. If you are trying to update the Python bindings to a new version, include the `--upgrade` flag in your command.

## Writing a Simple Counter Driver

An example Python driver is available [here](https://github.com/SoftwareDefinedBuildings/bw2python/blob/master/examples/counter.py). It increments a counter and publishes a Bosswave message once per second until the counter hits a user-specified limit. We'll go through the important parts of the code below.

### Imports
```python
from bw2python import ponames
from bw2python.bwtypes import PayloadObject
from bw2python.client import Client
```
These three import statements are very common in Bosswave Python programs.

1. `ponames` allows you to refer to payload object type identifiers via symbolic names rather than hard-coded constants. For example, a string payload object is identified in dotted form as type `64.0.1.0`, but this may be written as `ponames.PODFString` from Python programs. A complete reference of payload object types is available [here](https://github.com/immesys/bw2_pid).

2. When constructing a message to publish or inspecting a received message, you will be interested in that message's payload objects, which are exposed as a sequence of `PayloadObject` instances. A `PayloadObject` has two attributes to describe its type in dotted and non-dotted form: respectively `type_dotted` and `type_num`. A third attribute, `contents`, exposes the raw data contained within the payload object.

3. The bw2python `Client` connects to a Bosswave agent on behalf of your program. It provides functions to perform all of the usual Bosswave operations like publishing, querying, and subscribing.

### Parameters

We use external files to define parameters that are specific to individual instances of a given driver, such as IP addresses or polling intervals. In the counter driver, we read a JSON file to produce a dictionary of parameters specifying the URI to publish to and the message to publish upon incrementing the internal counter.
```python
with open("params.json") as f:
    try:
        params = json.loads(f.read())
    except ValueError:
        print "Invalid parameter file"
        sys.exit(1)
```
Spawnpoint makes it easy to include parameter files in your containers, as discussed below.

### Client Initialization
```python
bw_client = Client()
```
As soon as a new `Client` instance is initialized, it will attempt to connect to a Bosswave agent. Typically, this is specified by the `BW2_AGENT` environment variable, which is respected by the Python bindings unless `host_name` and `port` arguments are manually specified. If this environment variable is unset and no arguments are given, a `Client` will try to connect to an agent running on the host at port 28589.

The `BW2_AGENT` environment variable is automatically set in Spawnpoint containers, so you may safely omit any arguments when writing code to run on Spawnpoint.

```python
bw_client.setEntityFromEnviron()
```
This directs the Bosswave client to set its entity (which will be used to identify the client in all future Bosswave operations) from the `BW2_DEFAULT_ENTITY` environment. You may also direct a client to use an entity contained within a file.

In Spawnpoint, the `BW2_DEFAULT_ENTITY` variable automatically refers to the entity file you have specified in a service's configuration file (described below), so you typically want to set the client's entity from the environment as was done here.

```python
bw_client.overrideAutoChainTo(True)
```