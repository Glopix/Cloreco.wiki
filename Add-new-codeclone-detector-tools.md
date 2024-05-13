You can add already containerised codeclone detector tools to the platform or clone detector tools that are in a publicly accessible git repository.

# Variant A: Add an already containerised codeclone detector tool
### 1. image build:  

Example: [Dockerfile for NiCad](https://github.com/Glopix/abcd/blob/main/images/nicad/Dockerfile)  
- Create a image with the provided base image as basis (e.g. `FROM detector-tool-base:ubuntu22.04-jdk17`)
- Install the clone detector tool in this image
- Create a runner script and copy it into the image  
  [more about runner.sh here](#runner-script-runnersh)
- Set the `RUNNER_SCRIPT_PATH` environment variable  
  (```ENV RUNNER_SCRIPT_PATH=/path/to/runner.sh```)
- optional:  
  create `startup.sh` script and set the `STARTUP_SCRIPT_PATH` environment variable  
  (```ENV STARTUP_SCRIPT_PATH=/path/to/startup.sh```)  
  [more about startup.sh here](#startup-script-startupsh)
- Set the `CLONE_DETECTOR_TOOL_NAME` environment variable  
  (```ENV CLONE_DETECTOR_TOOL_NAME=My Tool```)


# Variant B: Add code clone detector tool via git repository
Your git repository needs to be **publicly** accessible!

### 1. Deploy code clone detector tool to a publicly accessible git repository.
- Add all files needed to compile and run the clone detector tool
- Create an installation script and store it in the main directory of the repository as `install.sh`.
  This bash script is executed once when installing the tool and should include the installation of all dependencies and the tool itself.
- Create a runner script and store it in the main directory of the repository as `runner.sh`.
  [more about runner.sh here](#runner-script-runnersh)
- optional:
  Create a `startup.sh` script and store it in the main directory of the repository as `startup.sh`.
  [more about startup.sh here](#startup-script-startupsh)

### 2. Setting via the website
Fill out the form under 'Run' -> 'add new tool' -> "Git Repo".

<br><br><br><br><br>

# Additional information
## Runner Script (runner.sh)
Example: [Runner script for NiCad](https://github.com/Glopix/abcd/blob/main/images/nicad/nicadRunner.sh)  
- The first argument that is passed to the script is the directory in which the clone benchmark files are located. This argument must be read accordingly and the clone detector needs to be executed on this directory/files in this directory. 
- In this script, the codeclone detector tool is to be executed. Only the clones found should be output to stdout, as specified by BigCloneEval, i.e. in the format: `directory_A,file_A,start_line_A,end_line_A,directory_B,file_B,start_line_B,end_line_B`.
- It should be checked whether the environment variable `$LOGGING_VERBOSE` is set. If so, all stderr output should be redirected to `$LOGGING_VERBOSE` (`command >> $LOGGING_VERBOSE`).
- If the tool does not read its options directly from a configuration file, but expects them as options/parameters when the tool is called, these options/shell parameters must be read from the configuration file and appended to the tool call.

## Startup script (startup.sh)
This bash script is optional and not essential, but may be useful for preliminary steps. 
It is executed once before the codeclone detector tool and benchmark are executed for the first time.   
A possible use case would be, for example, if the clone detector tool expects the configuration in a different file/data format. In this case, the `startup.sh` script can be used to convert the shell parameters from the configuration file into a different data format, e.g. JSON.

