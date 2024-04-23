# JupyterHub in Nautilus

## Prerequisites

You must have namespace administrator on the cluster

## Step 1: Register CILogon Application

1. Choose a name for your instance. The URL will be [name].nrp-nautilus.io
1. Go to: https://cilogon.org/oauth2/register
1. Fill out the form with the following fields:

   - **Client Name:** The name of your OIDC client, such as University of Missouri System
   - **Contact Email:** Your organizational email address
   - **Home URL:** The URL that will host your jupyter instance, this will be `https://[name].nrp-nautilus.io`. Example: https://mizzou.nrp-nautilus.io
   - **Callback URLs:** Your home URL's oauth callback. The format will be `https://[name].nrp-nautilus.io/hub/oauth_callback`. Example: https://mizzou.nrp-nautilus.io/hub/oauth_callback
   - **Client Type:** Confidential
   - **Scopes:**
     - `org.cilogon.userinfo`
     - `openid`
     - `profile`
     - `email`
   - **Refresh Tokens:** No

1. Submit the form
1. You will be given a Client ID and Client Secret. Write these down or save them to a file. You will need them for the deployment later
1. Check your email for confirmation that your application has been approved. This can take up to 1 business day. You will not be able to run JupyterHub until your application has been approved.

## Step 2: Create Kubernetes Namespace

Create a namespace in the cluster for your JupyterHub instance. This namespace will host the Hub, its proxy, and all pods and PVCs for JupyterHub users. Write down the name of the namespace you have created, as you will need it for deployment.

Namespace Creation: https://portal.nrp-nautilus.io

## Step 3: Install Helm

Install helm to the location where you would like to deploy your application. This can be a remote server or your personal computer.

Helm Installation Documentation: https://helm.sh/docs/intro/install/

## Step 4: Build Configuration YAML

#### Template Configuration Files
In order to deploy your JupyterHub instance, you will need to configure it using a YAML file.

A template YAML file is provided [here](https://ucsd-prp.gitlab.io/userdocs/jupyter/values.yaml).

You will need to change:

- `secret_token` to the output of `openssl rand -hex 32`
- `client_id` and `client_secret` to the values you were given from Step 1 (CiLogon)
- `admin_users` should be set to the list of email addresses for users you'd like to have administrative access to your JupyterHub instance
- `oauth_callback_url` should be set to the same value from Step 1 (CiLogn): `https://[name].nrp-nautilus.io/hub/oauth_callback`
- `ingress.hosts` and `ingress.tls.hosts` should be updated to your home URL: `https://[name].nrp-nautilus.io/`

#### Setting up Authentication
Additionally, you will need to setup the correct set of identity providers (IDP) that are allowed. The values you provide in this section will set which CILogon authentication methods will allow users to enter your JuypterHub instance. Any CILogon authentication type not listed here will not be allowed into your JupyterHub instance. 

Note that you should not allow GitHub or Google, as it would allow virtually anyone to utilize NRP resources through your instance. You then can set the allowed domains to filter through multiple domains in your IDP, for example you may want to allow `myuni.edu` as well as `mail.myuni.edu`. 

#### Setting up the Container Spawner
The final set of changes you will need are the set of containers that users can spawn, which is set in the `profileList`. Each entry should consist of three keys:

```
- display_name: Stack Minimal
  kubespawner_override:
    image_spec: gitlab-registry.nrp-nautilus.io/name/repo:latest
```

The `display_name` is what the user will see upon login, and the `image_spec` is the URL to a a publicly hosted docker container with Jupyter installed.

## Step 5: Deploy JupyterHub

1. Add the JupyterHub repository:

```
helm repo add jupyterhub https://jupyterhub.github.io/helm-chart/ &&
  helm repo update
```

2. Deploy the application

```
helm upgrade
    --cleanup-on-fail
    --install jhub jupyterhub/jupyterhub
    --namespace <NAMESPACE>
    --version=2.0.0
    --values <YAML FILE>
```

where `<NAMESPACE>` is the namespace you created in Step 2 and `<YAML FILE>` is the path to the YAML file from Step 4

## Updating the JupyterHub Instance

### Updating Container Options

To change the containers available: Add/edit/remove entries from the `profileList` in the configuration YAML and then rerun the `helm upgrade` command with the new YAML file

### Adding More Storage

To increase the amount of storage available to a user:

1. `kubectl -n <NAMESPACE> get pvc` to find the PVC the user's PVC
1. `kubectl -n <NAMESPACE> edit pvc <PVC NAME>` to update the storage available
