# Jupyter Notebook in Nautilus

If you simply need a Jupyter compute environment on Nautilus, we recommend logging into one of the many existing JupyterHub instances running on Nautilus with CILogon.

However, if you want to mount a PVC in a personal namespace, or run a custom container with Jupyter that contains custom software, you may want to run Jupyter Notebook on Nautilus with a custom container. 

This Wiki page will guide you through that process. 

## Step 1: Create a Jupyter Container
The first step is to create a Docker container that contains all the packages you need, in addition to Jupyter Notebook and/or Jupyter Lab

## Step 2: Create the Pod on Nautilus
Once you have created the container and pushed the image to a registry, you need to create a pod on Nautilus using that container image with any/all PVC mounted that you need: 

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: jupyter-pod
spec:
  containers:
    - name: jupyter-container
      image: gitlab-registry.nrp-nautilus.io/USERNAME/IMAGE
      command: ["sleep", "infinity"]
      resources:
        limits:
          memory: 4Gi
          cpu: 2
        requests:
          memory: 4Gi
          cpu: 2
      volumeMounts:
        - mountPath: /data
          name: my-pvc
  volumes:
    - name: my-pvc
      persistentVolumeClaim:
        claimName: my-pvc
```

Once the YAML has been built:
```bash
kubectl create -f myPod.yaml
```

## Step 3: Start Jupyter in the Pod
Once the pod is running, you can attach to it:
```
kubectl exec -it jupyter-pod -- /bin/bash
```
And then start Jupyter:
```
jupyter notebook --ip 0.0.0.0 --port 8888 --allow-root
```

The output should look similar to:
```
[I 18:40:17.900 NotebookApp] Serving notebooks from local directory: /
[I 18:40:17.901 NotebookApp] Jupyter Notebook 6.4.12 is running at:
[I 18:40:17.901 NotebookApp] http://jupyter-pod:8888/?token=SOMETOKENHERE
[I 18:40:17.901 NotebookApp]  or http://127.0.0.1:8888/?token=SOMETOKENHERE
[I 18:40:17.901 NotebookApp] Use Control-C to stop this server and shut down all kernels (twice to skip confirmation).
[W 18:40:17.904 NotebookApp] No web browser found: could not locate runnable browser.
[C 18:40:17.904 NotebookApp]

    To access the notebook, open this file in a browser:
        file:///root/.local/share/jupyter/runtime/nbserver-57-open.html
    Or copy and paste one of these URLs:
        http://jupyter-pod:8888/?token=SOMETOKENHERE
     or http://127.0.0.1:8888/?token=SOMETOKENHERE
```

## Step 4: Setup Port Forwarding
In order to access the running Jupyter server on Nautilus, we need to forward the server to a local port. 

In a **separate** terminal window:
```
kubectl port-forward jupyter-pod 8888:8888
```

## Step 5: Use Jupyter Notebook

You can now navigate notebook server running on Nautilus by opening a browser and navigating to:

http://127.0.0.1:8888

The server will ask for a token, which is present in the URL in the output of `jupyter notebook` above. Simply copy everything after `?token=` and paste it into the token field.

