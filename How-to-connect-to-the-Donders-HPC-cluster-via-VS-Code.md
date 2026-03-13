PCNtoolkit runs complex models (e.g., Hierarchical Bayesian Regression (HBR)) on large datasets, so it often needs a lot of computational power. For this reason, using an HPC cluster can be very useful.

In this tutorial, we describe all the different ways you can log in to the Donders HPC cluster. Our only requirement is that we are going to use VS Code (yes, we like VS Code a lot).

Here you can find a simple diagram that shows the steps to connect to the cluster:

![Cluster connection diagram](images/cluster_diagram.png)

*Fig. 1: steps to connect to the cluster*
<br/><br/>

Let's go through these steps one by one:

## Step 1: Connect to the **login node**

The first step is to connect to a login node. The login node is just an entry point to the cluster and for this reason it always gives you 4 GB of memory (RAM).

You can connect to the login node in two ways:

### Method 1: SSH with PuTTY and TigerVNC

You can find detailed instructions in the [HPC wiki](https://hpc.dccn.nl/docs/cluster_howto/access-internal.html).

This method uses *PuTTY*, a lightweight SSH client for Windows that allows you to securely connect to remote computers from a terminal, together with *TigerVNC*, a remote desktop application that lets you view and control a graphical session on the cluster.

### Method 2: SSH with VS Code

Follow [Part 1.1](https://github.com/AuguB/guide_to_cluster_notebooks_on_vscode?tab=readme-ov-file#11-setup-a-public-and-private-key-pair-for-ssh-access-) from Stijn's guide to set up SSH access with VS Code.

## Step 2: Start an interactive job on a compute node

Connecting to the login node might be enough for small tasks, but not for heavier operations. For example, if you run a Jupyter Notebook that loads or processes large datasets, the login node may not have enough RAM and crash.

In such cases, the usual workflow is to start a job on a **compute node**, while you are connected in the login node. Here we are going to show how to start an **interactive job** in the compute node where you can request more memory and more CPU cores (now this is real power 🚀).<sup>1</sup>

### Method 1: Native VS Code (aka Loran's method) (Recommended)

With this method, you can either run **VS Code on the cluster** inside the TigerVNC graphical session, or use **VS Code on your local computer** to connect to the cluster via a tunnel. Since TigerVNC can be slow over long distances, the second option is recommended when working from another institute (for example in the USA) far away from the Donders and accessing the Donders HPC cluster.

#### VS Code on the cluster 

1. Go to https://code.visualstudio.com/Download. Download the *x64 .tar.gz* archive.
2. Unpack the archive and place the *VSCode-linux-x64* folder in a convenient location.
3. Request more RAM and/or cores with an interactive job through `sbash`: e.g., `sbash --mem=32GB --cpus-per-task=2`.
4. Once you are inside your interactive job, navigate to the *VSCode-linux-x64* folder and run `./code` to start VS Code. After VS Code starts, you should be able to navigate to any folder you want, and run both Jupyter notebooks and python code in your interactive job.

#### VS Code on your local computer

1. Go to https://code.visualstudio.com/Download. Download the *x64 CLI* archive.
2. Unpack the archive and place the `code` binary in a convenient location.
3. Request more RAM and/or with an interactive job through `sbash`: e.g., `sbash --mem=32GB --cpus-per-task=2`.
4. Once you are inside your interactive job, navigate to where you saved `code` and run `./code tunnel` to start the VS Code server.
5. The server will ask you to authenticate with a GitHub or Microsoft account. Select one and follow the instructions. After authentication, the server will give you a URL (`https://vscode.dev/...`). You can either:

    - Copy and paste it into a browser on your local machine to access the server from your browser.
    - Ignore it and install the **Remote - Tunnels** extension in your local VS Code instance.

    The second option will also ask you to log in with GitHub or Microsoft. After that, you can select the VS Code server and connect to it.

### Method 2: VS Code in Apptainer (aka TG's method)

See the steps in the [HPC wiki](https://hpc.dccn.nl/docs/cluster_howto/ide-vscode.html).

Cool tip: in step 2, when you run `sbash`, you can request more RAM, for example `sbash --mem=32gb`.

To put it simply, this method launches VS Code from inside an Apptainer container that provides the dependencies VS Code needs to run. The container includes conda (yay! 🎉), but it misses other dependencies such as the `make` command, which PCNtoolkit contributors may need to build the website or set up their virtual environment. It also misses the `g++` packages which are required by PyTensor for C/C++ compilation. This matters for the HBR models, because without them HBR runs very slowly.

### Method 3: VS Code Jupyter-only (aka Stijn's method)

**Note:** This method only allows you to run **Jupyter notebooks** on the cluster from within VS Code. It does *not* work for running python code (the files that end with .py).

Follow from Stijn's guide [Part 1.2]( https://github.com/AuguB/guide_to_cluster_notebooks_on_vscode?tab=readme-ov-file#12-create-a-job-submission-script ) to create a interactive job submission script and [Part 2](https://github.com/AuguB/guide_to_cluster_notebooks_on_vscode?tab=readme-ov-file#part-2-you-should-do-this-every-time) to obtain the URL that VS Code will use as the notebook kernel to run Jupyer in the cluster.  

---

<sup>1</sup> Another way to run computationally heavy tasks is to submit **non-interactive** jobs to compute nodes. You can run many jobs in parallel, and you only get the results after they finish. This is a **non-interactive** job, because you do not see the output while the job is running.

This tutorial focuses on **interactive** jobs instead. This means you use VS Code as if you were working on your own computer, but with the computing power of the HPC cluster. You can edit and run your Jupyter notebooks or Python scripts, see the output immediately, and use AI with GitHub Copilot.


