Welcome to the dcml_corpus_workflow wiki!

# Planning

## Goal: Static homepages for every repo

Mechanism: 
* the new "analysis workflow" is packaged together with the existing "annotation workflow", i.e. it becomes
  part of the dcml_corpus_workflow action
* have a trigger for running the analysis and trigger it every once in a while (cron job?)

1. Pull the analysis notebooks from `data_reports`
1. Set an environment variable to the repository path so that the notebooks can use it
1. use `jupytext` to convert the notebook (.py or .md) to .ipynb
1. use `jupyter nbconvert --execute --to html <notebook>.ipynb` to convert each notebook to HTML
1. generate index page that links to the exported HTML files
1. use the deploy-pages action to update the homepage

## Docker container

* installs dimcat (includes ms3 as a dependency)
* we deploy a new docker image every time one of the components is updated:
  * dimcat
  * ms3
  * data_reports
* the image should be static, i.e. it does not have to pull things when it's being exectued
  * before compiling the new image, the action would pull the Jupytext notebooks (.py or .md) from data_reports and convert them to .ipynb using the [jupytext command](https://jupytext.readthedocs.io/en/latest/using-cli.html) before we copy them into the container.
  * every new version of the Dockerfile is fixed to a particular dimcat and ms3 version. Ideally, these are mentioned in the release of the action.

dcml_corpus_workflow contains a manually triggered action that pulls the latest versions of the required components, deploys a new Docker image and releases a new version of the action (by [calling the commands in the YML file](https://stackoverflow.com/questions/64626463/deploy-docker-image-with-github-action)).

workflow_deployment, when triggered, discovers the latest version of the dcml_corpus_workflow, pulls the YML files from `annotation_workflow_template`, overwrites the version number, and pushes them to the main branches of the repos listed in CorporaTable.csv. For testing purposes the action can be triggered on a side branch that has a shorter csv file.

