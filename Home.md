About Vector

Vector is a repo of notebooks examining claimed importance of particular predictors for some targets. 


How does it work

Whenever a new examination is added, it should (usually) be structured in the following way:

* A dedicated notebook should be added to the notebooks folder with a link to a page from this wiki
* A page from this wiki should explain the concept, (optionally) provide references to authors of such hypothesis / statement, provide links to respective predictors from the predictors' wiki, and the notebook from the repo

If a pipeline is required to construct the dataset, the pipeline should be placed in the vector module in /vector/preprocessors/ with data sources coming from /data/data_raw/ and the outputs produced into /data/. If specific tools are needed to run some code, they should be implemented in /vector/utils/ and imported into the notebook.

In the Vector repo a new notebook should be created in the respective section, and a dataset should be placed in the data folder.

As each of such notebooks presents a standalone piece of analysis itself, it might come with a link to a dedicated board tracking its status.
