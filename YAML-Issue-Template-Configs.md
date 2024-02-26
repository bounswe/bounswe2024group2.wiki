### Overview

> YAML is a data serialization language designed to be directly writable and readable by humans. [*](https://learnxinyminutes.com/docs/yaml/)

YAML files are used in this repository to configure issue templates as they allow the creation of appealing and easy-to-use templates. There are .yaml files located under _.github/ISSUE_TEMPLATES_ section for each template. The development of issue templates should done through _issue-templates_ branch. This page will document using YAML to configure possible new templates or edit the existent ones.

### Commenting In YAML
Similar to Python commenting in YAML requires a '#' symbol at the beginning of the line.
> `# This line is commented.`

### Template Root 
> Our root object (which continues for the entire document) will be a map,
> which is equivalent to a dictionary, hash or object in other languages.

For configuring our templates we need can set some of the keys of our template. Some of the important elements are 

- name `name of the template`
- description `description for template`
- title `a placeholder for issue title`
- projects: `predefined list of projects that the template is related to`
- labels `predefined list of labels attached to the template if exist`
- assignees `predefined assignee list if exist`
- body `the content of the issue`

The body part we will discuss later will describe our content. 


### Body Elements
> TODO

### Template Rules 

The repository has several rules for each template.

* Each template should include label 'template issue'. For task related issues etc one should also remember to all constant labels to template like workload and priority labels if they are constant. For example weekly meeting assignment is generally workload 2 and priority medium. 

> TODO