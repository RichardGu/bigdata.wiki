## Install cuda-8
Download from: https://developer.nvidia.com/cuda-80-ga2-download-archive<br>

Install accordingly and set PATH & LD_LIBRARY_PATH<br>

1. `export PATH=/usr/local/cuda-8.0/bin:$PATH`
2. `export LD_LIBRARY_PATH=/usr/local/cuda-8.0/lib64:$LD_LIBRARY_PATH`


## Install cudnn-6
https://developer.nvidia.com/rdp/cudnn-download  

(nvidia acct: richard.gu@cssinco.com/----0000)

1. `#!/bin/bash`
2. `# install CUDA Toolkit v8.0`
3. `# instructions from https://developer.nvidia.com/cuda-downloads (linux -> x86_64 -> Ubuntu -> 16.04 -> deb (network))`
4. `CUDA_REPO_PKG="cuda-repo-ubuntu1604_8.0.61-1_amd64.deb"`
5. `wget http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1604/x86_64/${CUDA_REPO_PKG}`
6. `sudo dpkg -i ${CUDA_REPO_PKG}`
7. `sudo apt-get update`
8. `sudo apt-get -y install cuda`
9. `# install cuDNN v6.0`
10. `CUDNN_TAR_FILE="cudnn-8.0-linux-x64-v6.0.tgz"`
11. `wget http://developer.download.nvidia.com/compute/redist/cudnn/v6.0/${CUDNN_TAR_FILE}`
12. `tar -xzvf ${CUDNN_TAR_FILE}`
13. `sudo cp -P cuda/include/cudnn.h /usr/local/cuda-8.0/include`
14. `sudo cp -P cuda/lib64/libcudnn* /usr/local/cuda-8.0/lib64/`
15. `sudo chmod a+r /usr/local/cuda-8.0/lib64/libcudnn*`
16. `# set environment variables`
17. `export PATH=/usr/local/cuda-8.0/bin${PATH:+:${PATH}}`
18. `export LD_LIBRARY_PATH=/usr/local/cuda-8.0/lib64\${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}`


## Install Anaconda3

Here is reference for python 2.7

1. `# This script is designed to work with ubuntu 16.04 LTS`
1. `# ensure system is updated and has basic build tools`
1. `sudo apt-get update`
1. `sudo apt-get --assume-yes upgrade`
1. `sudo apt-get --assume-yes install tmux build-essential gcc g++ make binutils`
1. `sudo apt-get --assume-yes install software-properties-common`
1. `# download and install GPU drivers`
1. `wget "http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1604/x86_64/cuda-repo-ubuntu1604_8.0.44-1_amd64.deb" -O "cuda-repo-ubuntu1604_8.0.44-1_amd64.deb"`
1. `sudo dpkg -i cuda-repo-ubuntu1604_8.0.44-1_amd64.deb`
1. `sudo apt-get update`
1. `sudo apt-get -y install cuda`
1. `sudo modprobe nvidia`
1. `nvidia-smi`

1. `# install Anaconda for current user`
1. `mkdir downloads`
1. `cd downloads`
1. `wget "https://repo.continuum.io/archive/Anaconda2-4.2.0-Linux-x86_64.sh" -O "Anaconda2-4.2.0-Linux-x86_64.sh"`
1. `bash "Anaconda2-4.2.0-Linux-x86_64.sh" -b`

1. `echo "export PATH=\"$HOME/anaconda2/bin:\$PATH\"" >> ~/.bashrc`
1. `export PATH="$HOME/anaconda2/bin:$PATH"`

1. `conda install -y bcolz`
1. `conda upgrade -y --all`

1. `# install and configure theano`
1. `pip install theano`
1. `echo "[global]`
1. `device = gpu`
1. `floatX = float32`
1. `[cuda]`
1. `root = /usr/local/cuda" > ~/.theanorc`

1. `# install and configure keras`
1. `pip install keras==1.2.2`

1. `mkdir ~/.keras`

1. `echo '{`
1.     `"image_dim_ordering": "th",`
1.     `"epsilon": 1e-07,`
1.     `"floatx": "float32",`
1.     `"backend": "theano"`
1. `}' > ~/.keras/keras.json`

1. `# install cudnn libraries`
1. `wget "http://files.fast.ai/files/cudnn.tgz" -O "cudnn.tgz"`
1. `tar -zxf cudnn.tgz`
1. `cd cuda`
1. `sudo cp lib64/* /usr/local/cuda/lib64/`
1. `sudo cp include/* /usr/local/cuda/include/`

1. `# clone the fast.ai course repo and prompt to start notebook`
1. `cd ~`

1. `git clone https://github.com/fastai/courses.git`
1. `echo "\"jupyter notebook\" will start Jupyter on port 8888"`
1. `echo "If you get an error instead, try restarting your session so your $PATH is updated"`


