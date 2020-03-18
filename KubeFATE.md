# FAQs

## Docker Compose

### 1. When launching a cluster using docker-compose, the Python container initialization restarts several times.

Because the python container needs to connect to the MySQL container, the python container will fail to start and restart automatically before MySQL completes its initialization.

### 2. How to clean up data of FATE cluster created using docker-compose？

Login to the machine where the cluster is located, and run:

```bash

$ cd ~/confs-<id>/              # <id> is the party ID, like 10000, 9999 or exchange.

$ docker-compose down           # Stop and remove containers, networks, images, and volumes

$ rm -rf ../confs-<id>/         # delete docker-compose deployment file

```

## Kubernetes

### 1. Failed when helm installing for each namespace.

When running helm install:

```bash

helm install --name=fate-10000 --namespace=fate-10000 ./fate-10000/

Error: release fate-10000 failed: namespaces "fate-10000" is forbidden: User "system:serviceaccount:kube-system:default" cannot get resource "namespaces" in API group "" in the namespace "fate-10000"

```

That's because  Tiller does not have permission, please refer to this [issues](https://github.com/helm/helm/issues/3130#issuecomment-372931407)

### 2. How to clean up data of the FATE cluster created using Kubernetes?

Use helm command to delete cluster:

```bash

helm del --purge fate-9999 

```

## Usage

### 1. Running toy example failed.

When fail to run run_toy_example, maybe get logs like this:

> 2019-11-14 07:27:48,165 - task_executor.py[line:127] - ERROR: <_Rendezvous of RPC that terminated with:

status = StatusCode.INTERNAL

details = "172.18.0.8:8011: java.lang.RuntimeException: java.lang.reflect.InvocationTargetException

- First check if all containers are running normally, especially `egg`, `roll`, `mate-service` containers.

- It may be that computer resources are insufficient, such as memory, check the kernel log to verify if the OMM killer was invoked.

- The `storage-service` of `egg` service requires CPU instruction set like `avx2` etc. Please make sure your CPU supports these instructions otherwise the `storage-service` will fail to start with the following error:
    ```Illegal instruction (core dumped)```

   use the following commands to check the log of "storage-service":
   ```
   $ docker exec -it confs-xxxx_egg_1 bash
   $ cat storage-service-cxx/logs/error.log
   ```
- Decrease the `processor_count` of the egg service, if the job is able to start but can not finished.
  
  For `Docker-Compose` deployment:
  1. Check the number(s) of processor with
  ```
  $ cat /proc/cpuinfo | grep processor | wc -l
  ```

  2. Log in to the egg container and update config
  ```
  $ docker exec -it confs-xxx_egg_1 bash
  $ vi egg/conf/egg.properties

  set `eggroll.computing.processor.session.max.count` to the output of step 1
  ```

  3. Restart the egg container
  ```
  $ docker restart confs-xxx_egg_1
  ```