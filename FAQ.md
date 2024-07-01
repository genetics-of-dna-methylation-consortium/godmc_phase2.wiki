[What to do if it goes wrong](What-to-do-if-it-goes-wrong)

## What to do if it goes wrong

If you encounter any unexpected behaviour when you follow the instructions within this wiki please report this to us. We would like all communication about the pipeline to go through GitHub and this repository. If you email any of the developers they will direct you back to this repository. 

There are two mechanisms for communicating with us.

1. [Issues](https://github.com/genetics-of-dna-methylation-consortium/goDMC_phase2/issues). This is the mechanism to report bugs or errors with the pipeline or documentation. Essentially anything which requires us to make edits to the content in the repository. There are more guidelines on how to submit an issue below.
2. [Discussions](https://github.com/genetics-of-dna-methylation-consortium/goDMC_phase2/discussions). This is the place to ask questions about the pipeline and analyses. 

## Submitting an issue

Thank you for helping improve our project! Before you submit an issue, please take a moment to review these guidelines to ensure your issue is addressed effectively.

### General Guidelines

**Search Existing Issues:** Before submitting a new issue, please search the existing issues (including closed issues) to see if your problem has already been reported. This helps avoid duplicates and allows us to focus on a single thread of discussion for each issue.

**Use Clear and Descriptive Titles:** Provide a concise summary of the issue in the title. This helps others understand and search for similar issues.

**Provide Detailed Information:**

For Bugs: Specify which script you were running when the error occured, the expected result, and the actual result. Provide any relevant logs or screenshots.
For Documentation: Specify the page & section where the documentation was misleading or confusing. 

Thank you for reviewing this information. We would like to thank you in advance for participating in these phase 2 analyses. You are ready to get started!

## What if I have multiple datasets to process?

The pipeline has been designed such that if you have multiple datasets, you only need to maintain one copy of the repository. This is preferable and it means it is easily to keep up to date and saves on space. 

The pipeline assumes by default that your config file in located in your scripts directory so the pipeline can find it easily. However, if you have multiple datasets you will need multiple config files, one per each dataset as well as mutiple `home_directory`. There is the option to run each script in the pipeline with a custom path to the config file. This means you canmaintain multiple config files, one for each dataset, on your system at different file paths (for example within the `home_directory`).

If you want to run a config file that is not located in the `scripts_directory` you add the flag `-c` followed by the path to the config file you want to include on that execution. You need to do this for every script in the pipeline. For example in the setup script described below you can run: 

```
./00-setup_folders.sh -c /path/to/config/file
```

By directly specifing the config file you want to use, you can easily run the same pipeline on different sets of data. 

