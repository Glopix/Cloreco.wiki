To add further benchmarks to the platform, these must also be containerised. It is also necessary to create corresponding `<benchmark>.benchmark` files in the `benchmarks` directory.  

It is currently not possible to do this process via the platform's web interface. The necessary steps are therefore explained below.
For a better understanding, the implementations from the [bechmarks repo directory](https://github.com/Glopix/Cloreco/tree/main/benchmarks) can also be referred to. Depending on the benchmark, parts of this could also be adopted for other benchmark.  

## 1. Prepare the benchmark dataset
To ensure that the benchmark meets the requirements of the Cloreco platform, the following steps are necessary:

- Create a directory that contains all files required for execution and during benchmarking. As an example, this directory is now referred to as `benchmarkDir`.
- Create a `commands` directory in the `benchmarkDir` directory. (`benchmarkDir/commands/`)
- Create the commands or programmes named `detectClones`, `importClones` and `evaluateTool` in the `commands` directory and make them executable.
These programmes should serve the same purpose as their [equivalents in BigCloneEval](https://github.com/jeffsvajlenko/BigCloneEval?tab=readme-ov-file#detectclones). 
This means:  

  - `detectClones` executes the runner script (passed as the value of the `--tool-runner` parameter), 
    which executes the clone detector tool on all parts of the benchmark. 
    The output of the runner script must be saved in a file (passed as the value of the `--output` parameter). 
    In the case of `detectClones`, at least the same parameters as for the [BigCloneEval version of `detectClones`](https://github.com/jeffsvajlenko/BigCloneEval?tab=readme-ov-file#detectclones) must be supported and the `benchmark parts` parameter must also be implemented. 
    This must be able to be set with `--benchmark-parts`. This parameter should be used to control which parts of the benchmark are to be used.
  - `importClones` should import the clone pairs from the output file of the previous step into the benchmark. 
    These clone pairs are the source code sections that were identified as clones by the clone detector tool. 
    The file path of this CSV file is passed to `importClones` within the `--clones` parameter, as well as the ID of the clone detector as the `--tool` parameter. 
    The CSV file consists of the following formatted lines:
    ```
    c1_directory, c1_filename, c1_startline, c1_endline, c2_directory, c2_filename, c2_startline, c2_endline
    ```
    (c1: Clone pair part one; c2: Clone pair part two;  
    Start and end lines refer to the lines in the source code of the benchmark)  

    If the benchmark does not contain a database or similar data structure for evaluation, `importClones` can also be realised as an `empty` program, i.e. without an actual purpose.  
    (e.g.: [importClones implementation from GPTCloneBench](../blob/main/benchmarks/gpt-clone-bench/commands/importClones))
  - `evaluateTool` determines the recall and optionally the precision of the clone detector on the basis of the previously imported clone pairs. 
    The passed parameter `--output` contains the file path of the output file, which is to be created by `evaluateTool` with at least the following content:
    ```
    -- Tool --
    Tool: 1 - <clone detector name>
    Description: NA
    #Clones: <total number of clones in the benchmark>

    ================================================================================
        All Functionalities
    ================================================================================
    -- Recall Per Clone Type (type: numDetected / numClones = recall) --
      Type-<name of the clone type>: <number of detected clones of this clone type> / <total number of clones of this clone type> = <recall>
    ```
    The <clone detector name> can be read from the value of the environment variable `CLONE_DETECTOR_TOOL_NAME`. 
    The ID of the clone detector is passed as the `--tool` parameter.  

    Other parameters can be implemented and used as required to define your own configuration options. 
    For example, a `--min-lines` parameter could be created to specify the minimum number of lines an identified clone pair must contain in the source code in order to be considered for evaluation. These configuration options are relevant again later for the creation of the `.benchmark` file. (step 3) 

    The logic for evaluating whether and which imported clone pairs from the CSV file identified by the clone detector are actually clones and which clone type they belong to must be designed according to the benchmark, the content of the benchmark or source code files and their directory structure. 
    Examples of this can again be found in the [bechmarks repo directory](https://github.com/Glopix/Cloreco/tree/main/benchmarks)

- Provide the benchmark files containing the clones in a dataset directory, e.g. `benchmarkDir/dataset`. 
  This benchmark dataset directory must have one or more subdirectories, which represent subsets of the dataset and can be selected during the execution of `detectClones` using the `--benchmark-parts` parameter. For easier selection, it is recommended that these subdirectories are numbered and named.  
  One or more subdirectories must exist in these directories, in each of which the source code files with clones are stored. An example of a possible, complete directory of a benchmark framework is illustrated in the following figure:  
  ```
  /cloneDetection/benchmark/
  ├─ commands/
  │  ├─ detectClones
  │  ├─ importClones
  │  └─ evaluateTool 
  └─ dataset/
    ├─ 1/
    │  ├─ a1/
    │  │  ├─ file1.java
    │  │  └─ file2.java
    │  ├─ a2/
    │  │  ├─ file3.java
    │  │  ├─ file4.java
    │  │  └─ file5.java
    │  └─ b1/
    │     └─file6.java
    └─ 2/
        ├─ x14/
        │  ├─ file461.java
        │  └─ file462.java
        ├─ xb2/
        │  └─ file463.java
        └─ zw1/
          ├─ file464.java
          └─ file465.java
  ```
- Optional: a benchmark framework preparation script can be created under the path `benchmarkDir/commands/benchmarkStartup.sh`.  
  This script can be used by the benchmark image creator (you) to perform benchmark specific initialisation tasks,  
  (e.g. the execution of the `init` and `registerTool` commands for BigCloneEval, like in the [benchmarkStartup.sh script for BigCloneEval](../blob/main/images/_big-clone-eval-base/commands/benchmarkStartup.sh))  
  
## 2. Image creation
After the benchmark files have been prepared and the benchmark programs (`detectClones`, `importClones`, `evaluateTool`) from the previously mentioned steps have been added, an image must be created.

To achieve the smallest possible image size, the 'busybox' image is used as the base image in the following steps. This image has a very small disk space requirement of less than 5MB. Alternatively, any other image can be chosen as the base image, as the image only serves to store the files of the benchmark.

```dockerfile
FROM busybox

WORKDIR /cloneDetection/benchmark/
ADD benchmarkDir/* /cloneDetection/benchmark/

RUN chmod +x /cloneDetection/benchmark/commands/*
# short sleep, so all benchmark files can be copied 
# to the volume and the container exits shortly after
ENTRYPOINT [ "/bin/sleep", "1" ]
```

In this Dockerfile:
- The `busybox` image is set as the base image (`FROM busybox`),
- The contents of the benchmark directory (`benchmarkDir`) are copied to the directory `/cloneDetection/benchmark/` within the image,
- The `sleep` program is set as the entry point (`ENTRYPOINT [ "/bin/sleep", "1" ]`).

This ensures that the container starts successfully and terminates successfully after a short time (one second). The copying process of the benchmark directory to the shared volume happens automatically just before the container starts and is thus unaffected by the short runtime of the container.

## 3. Add the image to the platform
As the final step, the image of the benchmark framework must be added to the platform.  

To do this, an appropriate benchmark configuration file must be created in the `benchmarks` directory.  
This directory is created as a mount point on your machine during the installation of the platform at  
`<installation directory>/data/cloneDetection/benchmarks/`.  
The `<installation directory>` corresponds to the directory where the `compose.yml` (or `docker-compose.yml`) file was created during the installation.

The benchmark framework configuration file to be created must have a `.benchmark` file suffix and the following structure:

```properties 
[general]
pretty_name = <Benchmark-Name>

[container]
image = <registry.com/user/Benchmark-Image>
benchmark_path = </cloneDetection/benchmark/>

[detectClones-defaults]
benchmark-parts = <all>

[detectClones-descriptions]
benchmark-parts = <Description for the --benchmark-parts Parameter of detectClones>

[evaluateTool-defaults]
<parameter1 = value1>
<parameter2 = value2>

[evaluateTool-descriptions]
<parameter1 = Description for the --parameter1 Parameter of evaluateTool>
<parameter2 = Description for the –parameter2 Parameter of evaluateTool>
```

The lines or values marked with '<' and '>' must be adapted according to the benchmark. The `[detectClones-…]` and `[evaluateTool-…]` sections determine the default values and descriptions of the arguments and configuration options for the `detectClones` and `evaluateTool` programs of the benchmark. 
These must match the option identifiers of the implemented `detectClones` and `evaluateTool` programs.  
(See [the `ProjectCodeNet.benchmark` file](../blob/main/web-app/data/cloneDetection/benchmarks/ProjectCodeNet.benchmark) and the matching options of its [ `evaluateTool` program](../blob/main/benchmarks/project-codenet/commands/evaluateTool) for reference) 

During the next access to the web interface, all configuration files will be read, and the new benchmark framework will be displayed on the "Run" page.