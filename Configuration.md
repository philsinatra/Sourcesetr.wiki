You can run Sourcesetr with a configuration flag to generate a custom configuration file for each instance/project you need to run the utility for. If you run Sourcesetr without a configuration file, a default file will be generated for you, but you can setup a custom file prior to running the script.

To use the configuration flag, run `Sourcesetr.sh` with the optional `-c` parameter.

Example:

```shell
Sourcesetr.sh -c

# **********************************************
# * Creating SourceSetr config file...
# * Enter the 'width' values you want to include
# * in the config file.
# * Seperate each value with a space.

# * Example:
1200 600 300
# **********************************************
SourceSetr Width Values:
```

Enter the _width_ values for the output images, separated by spaces:

```bash
SourceSetr Width Values: 900 600 300
sourcesetr.config established:
sizes=(900 600 300)
```

There is now a sourcesetr.config file in the current directory with the values that were specced. Now you can run the full script in the current location and Sourcesetr will use the custom configuration file instead of the default.

