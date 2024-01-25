### AFL++

For fuzzing your project with afl++, you need a configuration file along with some sample inputs. A simple configuration file looks like this:

```yaml
pathToExecutable: path/executable
pathToMakefile: path/
pathToInput: input_file_samples/
lang: c
args: "@@"
```
The system will make your project using the `Makefile` located in `pathToMakefile`. Then it will run the executable `pathToExecutable` by passing the `args` to it. `@@` will be replaced by sample input files located in `pathToInput`. Other optional configuration filed are:

```yaml
cmake: yes # your package is built by cmake
apt: # list of dependecies
- somepackage 
binary: yes # fuzz only using the binary
shouldConfigure: yes # run ./configure before using make
pre_fuzz: ./script # this script will be run before make
```

Here is the example configuration for [WavPack](https://github.com/dbry/WavPack) project:

```yaml
pathToExecutable: cli/wavpack
pathToMakefile: ./
pathToInput: in/
args: -y @@
dictionary: wav.dict
model: wav.xml
shouldConfigure: no
lang: c++
apt:
-  libssl-dev
fuzzer: aflsmart
pre_fuzz: ./autogen.sh
```