## Tips on Using Custom Containers
* Always set the `imagePullPolicy` to `IfNotPresent` to ensure there is not any clashing of image names in the internal systems of Nautilus
* Always use an explicit container tag, **never** use the `latest` tag -- there is a bug in the internal tool that Nautilus uses that will cause the Image Pull to fail.

## Automating Custom Containers

If you want to use the same YAML file for multiple jobs, running directories, container tags, etc., you can automate this process using the `envsubst` command. 

For exmaple, say on Nautilus you have data staged in multiple directories and you want to run multiple jobs with the same custom container on these three directories. 

You can put in your kube spec:
```
metadata:
    name: $KUBE_JOB_NAME
spec:
    containers:
        - workingDir: $KUBE_WORKING_DIR
```

and then for the three directories, you can run:
```
KUBE_JOB_NAME=job1 KUBE_WORKING_DIR=/path/to/dir1 ensubst < MYFILE.yml | kubectl apply -f - 
KUBE_JOB_NAME=job2 KUBE_WORKING_DIR=/path/to/dir2 ensubst < MYFILE.yml | kubectl apply -f - 
KUBE_JOB_NAME=job3 KUBE_WORKING_DIR=/path/to/dir3 ensubst < MYFILE.yml | kubectl apply -f - 
```
and three jobs will be created with each one operating on a different directory, all from the same YAML file. 