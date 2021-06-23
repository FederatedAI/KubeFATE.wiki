## Overview

The [FATE](https://github.com/FederatedAI/FATE) project, an open-source federated learning framework, has released the v1.5 version recently. As a long-term support version (LTS), it highly improved performance and stability from previous versions. It is recommended that users update FATE to this version.

FATE v1.5 includes two important changes: one is support for Spark as the underlying computing engine; the other is to provide development tool, ["fate\_client"](https://github.com/FederatedAI/FATE/tree/master/python/fate_client), which simplifies the interactions between users and FATE clusters . This document will focus on the use of "fate\_client" within Juypter Notebook. Users who are interested in using Spark as the underlying computing engine can follow this series of documents, where we will introduce its architecture and usage in the future.

## Preparing the Jupyter Notebook Environment

For users who use [KubeFATE](https://github.com/FederatedAI/KubeFATE) to deploy a cluster, they will find a container named "client" when listing containers through the `docker` or `kubectl` commands. The container is a Jupyter Notebook service **and has an integrated "fate\_client"**, so users can, after opening Notebook, directly use the corresponding package to interact with the FATE cluster.

The way to access Notebook service varies depending on the deployment mode, with details as follows:

- Docker-compose deployment: access port 20000 of deployment node, such as 192.168.0.1:20000.

- Kubernetes deployment: access by domain name, such as accessing the Notebook of party 9999 by "9999.notebook.kubefate.net". For detailed domain name settings, refer to ["optional-add-kubefatenet-to-host-file"](https://github.com/FederatedAI/KubeFATE/blob/master/docs/tutorials/Build_Two_Parties_FATE_Cluster_in_One_Linux_Machine_with_MiniKube.md#optional-add-kubefatenet-to-host-file).

For users who have not used KubeFATE to deploy the cluster, they also need to enable the Juypter Notebook service and install "fate\_client" through pip. Assuming that a user already has a `python 3.7` environment, the steps are as follows:

```bash
$ pip install notebook fate-client
$ jupyter notebook --ip=0.0.0.0 --port=20000 --allow-root --debug --no-browser --NotebookApp.token='' --NotebookApp.password=''
```

The second command above will start the Juypter Notebook service and listen port **20000**. After the service is enabled, the user can access Notebook by "IP: Port". The figure below shows how to access Notebook service via a browser.

![notebook](https://raw.githubusercontent.com/FederatedAI/KubeFATE/master/docs/images/Notebook%20Screenshot.png)

**Jupyter Notebook deployed by KubeFATE comes with some examples, which are used to interact with the FATE cluster through [fml\_manager](https://kubefate.readthedocs.io/py-modindex.html). As fml\_manager will soon be integrated into fate\_client, we will not discuss this further in this document.**

## Introduction to FATE Client

At present, [fate\_client](https://github.com/FederatedAI/FATE/tree/master/python/fate_client) has been packaged and uploaded to [PyPI](https://pypi.org/project/fate-client/), so it can be installed directly through `pip install`.

In terms of code, it is mainly divided into the following three parts:

#### flow\_sdk

This is an encapsulation of [HTTP API](https://github.com/FederatedAI/FATE/blob/v1.5.0/python/fate_flow/doc/fate_flow_http_api.rst) provided by fate\_flow, so it supports corresponding operations for the data structures commonly used in FATE such as job, component, etc. A user can import it into code to interact with the FATE cluster. Here is an example of submitting a training job through flow\_sdk:

```py
from flow_sdk.client import FlowClient
client = FlowClient('127.0.0.1', 9380, 'v1')
client.job.submit(conf_path, dsl_path)
```

In the above Python code, the connection to fate\_flow is initialized through `FlowClient('127.0.0.1', 9380, 'v1')`.

`job.submit` is then called to submit the job, and the job's configuration and DSL files are specified by `conf_path` and `dsl_path` respectively. For more operations supported by flow\_sdk, refer to ["flow\_sdk/README.rst"](https://github.com/FederatedAI/FATE/tree/v1.5.0/python/fate_client/flow_sdk).

#### flow\_client

This module is an encapsulation based on fate\_sdk, enabling interaction with FATE clusters directly through the command line.

flow\_client needs to be initialized during its first execution, and the address of fate\_flow needs to be specified using the following command:

```bash
$ flow init  --ip 127.0.0.1 --port 9380
```

It only needs to be initialized once. After initialization, jobs can be submitted as the following example:

```bash
$ flow job submit -c fate_flow/examples/test_hetero_lr_job_conf.json -d fate_flow/examples/test_hetero_lr_job_dsl.json
```

For more commands supported by flow\_client, refer to ["flow\_client/README.rst"](https://github.com/FederatedAI/FATE/tree/v1.5.0/python/fate_client/flow_client).

#### pipeline

This module is also an encapsulation based on fate\_sdk, and its core function is to package all [algorithms](https://github.com/FederatedAI/FATE/tree/v1.5.0/python/federatedml) supported by FATE into Python classes. Previously, job processes can only be defined by json files, but now with the pipeline module, they can be defined through code in a more concise and convenient manner.

pipeline will eventually submit the job to the FATE cluster for execution through flow\_sdk, so it also needs to be initialized in order to pass the address of fate\_flow to flow\_sdk. An example of initialization is given below:

```bash
$ flow init  --ip 127.0.0.1 --port 9380 -d ./log
```

In which, `-d` specifies the path to the output log.

For specific examples of using Pipeline to build jobs, refer to the next section. For more details about pipeline, refer to ["pipeline/README.rst](https://github.com/FederatedAI/FATE/tree/v1.5.0/python/fate_client/pipeline)".

## Define and Submit Jobs in Notebook

Next, we will use an example to elaborate how to define and execute jobs through "Pipeline". Users can download the ["usage\_of\_fate\_client.ipynb](https://raw.githubusercontent.com/jiahaoc1993/KubeFATE/append-pipeline-example/fml_manager/Examples/Pipeline/usage_of_fate_client.ipynb)" and try by themselves.

Notebook is modified from ["pipeline-mini-demo.py"](https://github.com/FederatedAI/FATE/blob/v1.5.0/examples/pipeline/demo/pipeline-mini-demo.py) of FATE.

In this example, the original dataset ["breast\_cancer](https://www.kaggle.com/yuqing01/breast-cancer)" is split by column into two parts: "breast\_hetero\_guest" and "breast\_hetero\_host". The host involved in training holds an unlabeled "breast\_hetero\_host", and the guest holds a labeled "breast\_hetero\_guest". Then the guest and host will work together to make [heterogeneous logistic regression training ](https://github.com/FederatedAI/FATE/tree/master/python/federatedml/linear_model/logistic_regression#heterogeneous-lr)of the dataset, and finally, when completing the training, they will use a model to execute the inference job offline.

**For simplicity, only one FATE cluster appears in the Notebook example and takes on the roles of both guest and host concurrently, but in real applications, these two roles should be taken up by different FATE clusters.**

For users who do not use KubeFATE to deploy the cluster, they need to follow the previous section to initialize "Pipeline", while those who use KubeFATE can access Notebook directly. For convenience, the Notebook service accessed below is deployed by KubeFATE, with a party\_id of 10000.

The logs of each subsequent execution will be output to the `Pipeline/logs` directory for users to easily view them through Notebook.

#### Upload Data

To execute a training job in FATE, a user needs to upload the original dataset to the cluster and specify ("namespace", "name") as its unique identifier in the system. In the following code, two datasets `guest_train_data` and `host_train_data` are defined, and the original data "breast\_hetero\_guest.csv" and "breast\_hetero\_host.csv" are respectively uploaded to the corresponding datasets.

![upload\_data](https://raw.githubusercontent.com/FederatedAI/KubeFATE/master/docs/images/Upload%20Data.png)

#### Define Training Components

In the following code, `guest_train_data`, `host_train_data`, `guest_eval_data`, and `host_eval_data` are used to specify the data to be used by the job. After the job pipeline is initialized through `PipeLine()`, `set_initiator` and `set_roles` are used to set the information related to the guest and the host. Finally, Reader, DataIO, Intersection and HeteroLR are defined, in which reader\_0 and reader\_1 are used to read the training and verification data respectively; dataio\_0 and dataio\_1 are used to convert the read data into the format that can be used by subsequent components; intersection\_0 and intersection\_1 are used to find intersections between the training dataset and verification dataset respectively; hetero\_lr\_0 is used to define the specific parameters of the heterogeneous logistic regression algorithm.

![define\_training\_components](https://raw.githubusercontent.com/FederatedAI/KubeFATE/master/docs/images/Define%20Training%20Components.png)

#### Build and Execute Training Process

The code segment first adds the components defined in the previous step to the pipeline of the job by calling `add_component()`, with the calling sequence consistent with the execution sequence of the components. Then it uses `compile()` to verify and compile the pipeline, and uses `job_parameters` to specify the job's computing engine, working mode and other parameters, and finally calls `fit` to submit and run the job.

![compose\_and\_execute\_training](https://raw.githubusercontent.com/FederatedAI/KubeFATE/master/docs/images/Compose%20Pipeline%20and%20Execute.png)

#### Define and Execute Prediction

The prediction job is completed by a new pipeline instance `predict_pipeline`. Before prediction, essential components need to be deployed through `pipeline.deploy_component()`, and then used in `predict_pipeline`.

![compose\_and\_execute\_prediction](https://raw.githubusercontent.com/FederatedAI/KubeFATE/master/docs/images/Compose%20Pipeline%20of%20Prediction.png)

The prediction results can be viewed through FATEBoard, as shown below: ![fateboard\_result](https://raw.githubusercontent.com//FederatedAI/KubeFATE/master/docs/images/FATE%20Board%20Result.png)

Currently, FATE comes with many examples of using "Pipeline": [examples/pipeline](https://github.com/FederatedAI/FATE/tree/master/examples/pipeline). Interested readers may convert and use them in Notebook.

## Conclusion

Compared with previous versions, FATE v1.5 has improved significantly in all aspects, especially in terms of user-friendliness. This document only introduces some of the updates. For more details, refer to FATE's [github](https://github.com/FederatedAI/FATE/tree/v1.5.0) codebase and [its official website](https://fate.fedai.org/).