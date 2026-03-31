This page provides expert guidance for developing, testing, debugging, and publishing Galaxy tool wrappers. It covers the Galaxy tool XML schema (tool root, description, inputs, outputs, command, requirements, tests, help, citations), writing robust Planemo tests, generating .shed.yml metadata for Tool Shed submission, and best practices for dependency management (Conda and container support). <br>

Uploading tools to the [Galaxy Tool Shed](https://toolshed.g2.bx.psu.edu/) is best handled using [Planemo](https://planemo.readthedocs.io/en/master/index.html), a command-line utility designed for Galaxy tool development. Following the standards set by the [Intergalactic Utilities Commission (IUC)](https://galaxy-iuc-standards.readthedocs.io/en/latest/) ensures your tool is reproducible, testable, and maintainable. 

# Preparations 
When creating new Galaxy tool wrappers from scratch or converting command-line tools to Galaxy wrappers, please follow the steps outlined below to avoid any duplication of effort.

## Check for Existence
Before creating a new tool wrapper, search the Galaxy [Main Tool Shed](http://toolshed.g2.bx.psu.edu/) and [Test Tool Shed](http://testtoolshed.g2.bx.psu.edu/) to ensure a wrapper for that software doesn't already exist.

## Handling Tool Dependencies
The first step to getting your software tool deployed into any Galaxy instance is to develop a Conda package for it. Conda is the de facto standard in many different communities to deploy software easily and reproducibly. If your software tool is from the Biomedical domain, we recommend the Bioconda channel. Otherwise, create a Conda package for conda-forge. 

# Galaxy Wrapper 

A Galaxy wrapper is a formal description of all inputs, outputs and parameters of your tool, so that Galaxy can generate a GUI out of it. [Planemo](https://planemo.readthedocs.io/en/master/writing_standalone.html) automates the process and is the standard for modern Galaxy development.

## Initialize with Planemo
Use `planemo tool_init` to generate a skeleton XML file. Ensure you fill in a clear description, help text (in reStructuredText), and a citation (preferably a DOI). <br>
A Galaxy tool wrapper consists of: <br>

- `<tool>` root element with id, name, and version
- `<description>` brief tool description
- `<requirements>` for dependencies (conda packages, containers)
- `<command>` the actual command-line execution
- `<inputs>` parameter definitions
- `<outputs>` output file specifications
- `<tests>` automated tests
- `<help>` documentation in reStructuredText
- `<citations>` DOI references

### ​`<command​> Block​`: 

- Use Cheetah templating: `$variable_name` or `${variable_name}`
- Conditional logic: `#if $param then... #end if`
- Loop constructs: `#for $item in $collection... #end for`
- CDATA sections for complex commands

## Lint
Please ensure you check the syntax of the wrapper using the `planemo lint` command. This will verify if there are any XML errors and ensure compliance with the [IUC standards](https://galaxy-iuc-standards.readthedocs.io/en/latest/best_practices.html).

## Semantic Versioning
Use the format `[SoftwareVersion]+galaxy[WrapperVersion]` (e.g., `1.2.3+galaxy0`) to distinguish between the underlying tool and the wrapper itself.

# Testing & Validation
Please ensure that every tool wrapper includes a `<tests>` section with sample input and expected output files. You should use Planemo to run these functional tests locally.

## Test Tool Locally 

`planemo test` ​command runs the functional tests defined in your tool's XML​. 

## Serve

You can view your new tool in a local Galaxy instance by running the command `planemo serve`. Once the command is executed, open http://127.0.0.1:9090/ in your web browser to view the tool.

# Publishing to the Tool Shed
To add tools to the Galaxy Tool Shed using Planemo, you must first configure your credentials, initialize a repository metadata file, and then use Planemo's "shed" commands to create and update the repository on the target Tool Shed.

## Configure Your Tool Shed Account

You need to provide Planemo with your Tool Shed API key so it can authenticate your uploads. Use the command `planemo config_init` to create a global configuration file.

##  Initialize the Repository Metadata

A single GitHub repository or locally managed directory of tools may correspond to any number of Tool Shed repositories. <br>
Planemo maps files to Tool Shed repositories using a special file called `.shed.yml`. <br>
```
$ planemo shed_init --name="my_tools" 
                    --owner="my-self" 
                    --description="best_tool_in_town"
                    [--remote_repository_url=<URL to .shed.yml on github>]
                    [--homepage_url=<Homepage for tool.>]
                    [--long_description=<long description>]
                    [--category=<category name>]
```

## Create a Repository

Planemo can be used to used to publish “repositories” to the Tool Shed.<br>
```
planemo shed_create --shed_target your_toolshed_label
```

## Update a Repository

Modified artifacts can be uploaded using the following command. <br>
```
$ planemo shed_update --check_diff --shed_target your_toolshed_label
```
The `–check_diff` option here will ensure there are significant differences before uploading new contents to the tool shed.

# Continuous Integration & Sharing
## GitHub Integration
Maintain your wrappers in a Galaxy-CH Git repository. We can use GitHub Actions to automate linting and testing with Planemo.

## Submit to IUC 
For tools of broad interest, consider submitting a pull request to the [IUC tools repository](https://github.com/galaxyproject/tools-iuc) to benefit from expert review and automated updates.