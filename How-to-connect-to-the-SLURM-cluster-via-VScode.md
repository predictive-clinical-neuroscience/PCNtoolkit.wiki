When starting to work with PCNtoolkit, you should keep two things in mind:

1. It runs on macOS and Linux.
2. It works with operations on large datasets, thus requiring high computational power.

If you have a Windows PC, you need access to the SLURM cluster to use Linux. If you have a macOS or Linux PC, you may still need a cluster to handle heavy computations (eg running an HBR model or running many BLR models for every brain voxel).

Let me briefly share my experience with the cluster and I hope that will save you the hustle I had to go through. The only requirement I have is that I want to use VS Code (yes, I like VScode a lot). There are two methods to connect to the cluster via VS Code:

# Method 1: Via SSH (spoiler: I don't recommend using this method)

For this entire guide, we're going to use the `mentat005.dccn.nl` node. This is a login node that support SLURM job submission. 

We're also going to use a mock username `<username>` for the entire guide. You should replace this with your own username when you're actually running the commands. For example, if your username is `frodobaggins`, you should replace `<username>` with `frodobaggins` in all the commands.

<details>
<summary>1.1.1 Activate EduVPN</summary>

First, you need to activate EduVPN with a 'Radboud Institue' profile or a 'RU Donders Institute Trigon (Full Access)' profile. You can find the setup instructions [here](https://hpc.dccn.nl/docs/cluster_howto/access-external-eduvpn.html).

Test your connection by trying to SSH into the cluster:

```bash
ssh <username>@mentat005.dccn.nl    
```

This will prompt you to enter your password. This is the password you use to log into the cluster. Once you have entered your password, you should be able to access the cluster.

If that works, exit the cluster by running the `exit` command.
</details>

<details>
<summary>1.1.2 Generate a public and private key pair</summary>

Now we're going to generate a public and private key pair. This is a one-time setup, and you should only have to do this once. We're going to use the `ssh-keygen` command to generate a public and private key pair. You can use the following command to generate a public and private key pair:

```bash
ssh-keygen -f ~/.ssh/id_rsa
```

This will generate a public and private key pair in the `~/.ssh` directory. You can decide to encrypt the private key with a passphrase, but this is not necessary for the setup to work. If you want to learn about the implications of not setting up a passphrase, you can read [this](https://security.stackexchange.com/questions/183636/ssh-keygen-what-is-the-passphrase-for). 

After running this command, you should see a message like this:

```bash
Your identification has been saved in /Users/<username>/.ssh/id_rsa
Your public key has been saved in /Users/<username>/.ssh/id_rsa.pub
The key fingerprint is:
SHA256:<fingerprint> <username>@mentat005.dccn.nl (RSA)
```

Remember the path to the public key (the one with the `.pub` extension), as we're going to need it for the next step.
</details>

<details>
<summary>1.1.3 Add the public key to the cluster</summary>

Now we're going to add the public key to the cluster. This will allow you to access the cluster without having to enter your password every time.

We're going to use the `ssh-copy-id` command to add the public key to the cluster. You can use the following command to add the public key to the cluster:

```bash
ssh-copy-id -i ~/.ssh/id_rsa.pub <username>@mentat005.dccn.nl
```

This will add the public key to the cluster.

Running this command will prompt you to enter your password. This is the password you use to log into the cluster. Once you have entered your password, the public key will be added to the cluster.
</details>

<details>
<summary>1.1.4 Test the setup</summary>

Now we're going to test the setup. We're going to try to SSH into the cluster using the private key we just generated. You can use the following command to test the setup. First make sure that you're logged out of the cluster, either by closing the terminal or by running the `exit` command:

```bash
exit
```

Then, you can try to SSH into the cluster again, using the familiar command:

```bash
ssh <username>@mentat005.dccn.nl
```

If it all works as it should, you should no longer have to enter your password when you SSH into the cluster, but instead get access to the cluster directly. Nice!
</details>

<details>
<summary>1.1.5 Optional: Add the DCCN node to the SSH config</summary>

If you want even easier access, you can add the DCCN node to the SSH config. This will allow you to SSH into the cluster by simply running `ssh dccn`. On your local device, go to the `~/.ssh/config` file and add the following lines:

```bash
Host dccn
    HostName mentat005.dccn.nl
    User <username>
    IdentityFile ~/.ssh/id_rsa
```

Now you can test your setup by running `ssh dccn`.
</details>

The issues with this method are: 
1. You only connect to a login node that has the default 4GB RAM, which are quite low. This leads to issues when you reach the max RAM e.g., the jupyter kernel dies or pylance stops. 
2. Another issue is that the SSH connection drops also many times, i have not figured why (even though I want, I cant easily as vscode just crashes). Even if I close VS code and try again, I still cannot connect or the connection takes ages to establish. 

That is why I suggest the method I describe below, which allows you to request more than 4 GB RAM:
 
# Method 2: Via SSH tunnel

See the steps here: https://hpc.dccn.nl/docs/cluster_howto/ide-vscode.html (cool tip: in step 2 when you run ``sbash``, you can request more RAM e.g., ``sbash --mem=32gb``) 

If we can put it very simply, this method launches VS Code from inside an [Apptainer](https://apptainer.org/) container that provides the right dependencies for VS Code to run. The container includes conda (yay!). But to be able to take the full power of PCNtoolkit, you will still need to install some things yourself in your virtual environment.

1. Install make in your venv:

```bash
conda install make
```

2. When running examples in pcntoolkit, you will soon realize that HBR runs VERY slow. This is related to a warning that appears when you import packages:

```bash
WARNING (pytensor.configdefaults): g++ not detected! PyTensor will be unable to compile C-implementations and will default to Python. Performance may be severely degraded. To remove this warning, set PyTensor flags cxx to an empty string.
```

Basically, we are missing the g++ packages inside the container. These are required by PyTensor to perform C/C++ compilation.

Install g++ via:

```bash
conda install -c conda-forge gxx_linux-64
```

For some reason I have not figured out yet (and maybe I do not want to), the container does not detect g++ even after installation. So you need to explicitly tell it where to find it when you activate your virtual environment. Do this by running:

```bash
mkdir -p <path-to-your-venv-in-anaconda3>/etc/conda/activate.d
cat > <path-to-your-venv-in-anaconda3>/etc/conda/activate.d/pytensor_cxx.sh << 'EOF'
export PYTENSOR_FLAGS="cxx=$(find $CONDA_PREFIX -name 'x86_64-conda-linux-gnu-g++' 2>/dev/null | head -1)"
EOF
```

Cool tip: your jupyter notebook kernels also run in the compute node (in which you have requested enough RAM, at least I expect more than the 4 GB that the login node has)

# Method 3: Via SSH tunnel (downloading vs code in the cluster)
Running a full VSCode instance on the cluster
1. Open a browser within TigerVNC and go to https://code.visualstudio.com/Download and download the x64 .tar.gz archive.
2. Unpack the archive and place the VSCode-linux-x64 folder it contains in a convenient location.
3. If you’d like to run VSCode with more than one core and/or more than 4GB of RAM, start an interactive job through sbash.
4. Once inside your interactive job, navigate to the VSCode-linux-x64 folder and run ./code to start VSCode.
5. After VSCode has started, you should be able to navigate to any desired folder, install extensions (e.g. for Python and Jupyter), select which Python kernel you’d like to execute code with, et cetera.

Running a VSCode server on the cluster and connecting to it from your local machine
1. Open a browser within TigerVNC and go to https://code.visualstudio.com/Download and download the x64 CLI (command line interface) archive.
2. Unpack the archive and place the code binary it contains in a convenient location.
3. If you’d like to run the binary with more than one core and/or more than 4GB of RAM, start an interactive job through sbash.
4. Once inside your interactive job, navigate to where you saved code and run ./code tunnel to start the VSCode server.
5. The server will ask you to authenticate via a GitHub or Microsoft account. Select one and follow the instructions.
6. After authentication, the server will spit out a URL ([https://vscode.dev/…](https://vscode.dev/%E2%80%A6)). You can either 1) copy and paste it into a browser on your local machine to access the server from your browser, or 2) ignore it and install the “Remote - Tunnels” extension in your local VSCode instance. This second option will also ask you to log in via GitHub or Microsoft. After that, you can select the VSCode server and connect to it.
# TODO for VS code lovers: How to connect via tunnel without using [VNC for graphic desktop](https://hpc.dccn.nl/docs/cluster_howto/access-internal.html) but VS Code