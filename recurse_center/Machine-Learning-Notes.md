# Notes: Introduction to Machine Learning
I'm using my time at the RC to go through [the fastAI course in machine learning](http://course18.fast.ai/ml). Here are my notes

## Table of Contents
- [General Setup](#general-setup)
  - [Using Docker](#using-docker)
  - [Using the RC Cluster](#using-the-rc-cluster)
- [L1 - Introduction to Random Forests](#L1---introduction-to-random-forests)
  - [bash tips](#bash-tips)
  - [Python tips](#python-tips)
  - [Machine learning concepts](#machine-learning-concepts)
  - [Jupyter notebook tips](#jupyter-notebook-tips)

## General Setup

### Using Docker
Here are the steps I took to set up a docker container for my Jupyter notebook that I needed for the course. I didn't feel like installing anaconda on my own machine, so I made a docker image for it instead

Clone the repository for the course
``` bash
git clone https://github.com/fastai/fastai.git
```

Make sure to set the permissions so that you can use it in your docker container. It's a bit hacky, but I recursively set read/write/execute permissions for everyone
``` bash
chmod -R 777 fastai
```

Make a Dockerfile with the following contents
``` bash
FROM jupyter/scipy-notebook:2c80cf3537ca
WORKDIR /app
ADD . /app
EXPOSE 80
ENV NAME World
```

Build the docker image and run it
``` bash
docker build -t fastai_course .

docker run -p 8888:8888 fastai_course
```

Your terminal should prompt you with the container's prompt. Use conda to install the fastai stuff
```bash
conda install -c pytorch -c fastai fastai
```

After this, you can stop and start the container whenever you want
- press `ctrl-c` to shut down the notebook server. Leaves container on disk so that you can restart it later
- to restart:
``` bash
docker ps -a # to get the container ID
docker start -a ###CONTAINER_ID###
```
- to remove forever
``` bash
docker ps -a # to get the container ID
docker rm ###CONTAINER_ID###
```

#### How to get data files from your machine to your container?
If you're like me, you're having a hard time getting the cURL command to download the zip files from Kaggle. Just download the zip to your machine, and use the `docker cp` command to get it to your container
``` bash
docker ps -a # to get the container ID
docker cp bluebook-for-bulldozers/. __CONTAINER_ID__:/app/bluebook-for-bulldozers
```

#### You may need to install fastai 0.7 in order for the notebooks to load properly
``` bash
## ssh into the container
docker container ps
docker exec -it __CONTAINER_ID__ /bin/bash

## install the stuff
pip install fastai==0.7.0
pip install torchtext==0.2.3
```
#### Sources:
- [Jupyter's stacks](https://github.com/jupyter/docker-stacks/)
- [Fastai v0.7 installation thread](https://forums.fast.ai/t/fastai-v0-7-install-issues-thread/24652)
- [Jupyter notebook and Docker](https://jupyter-docker-stacks.readthedocs.io/en/latest/)

### Using the RC Cluster
This isn't needed for the machine learning class, but if you're taking the deep learning course, you'll need a GPU
- [setting up fastAI on the RC's cluster:](https://marrri.com/posts/setting-up-fast-ai-cluster/)
- [installing conda on linux](https://conda.io/projects/conda/en/latest/user-guide/install/linux.html)
- [alpine linux docker image](https://hub.docker.com/_/alpine)

ssh into RC cluster:
`ssh nwogwugwu@mercer.cluster.recurse.com`

activate fastai: `source activate fastai`

set up port forwarding (on local machine): `ssh -N -f -L localhost:8888:localhost:6565 nwogwugwu@mercer.cluster.recurse.com`

run the jupyter notebook: `jupyter notebook --no-browser --port 6565`


## L1 - Introduction to Random Forests

### bash tips
* When using a Jupyter notebook, use `!` in front of bash script. This tells the notebook that you're not trying to use python

To display the first few lines of a file:
``` bash
head /path/to/file.csv
```
_copy as cURL_ sounds like a game changer
- make sure to use `-o` to output it into a file instead of displaying it in your terminal

You can use the [wc command](https://linuxconfig.org/wc-1-manual-page) to print out the number of lines in a CSV:
``` bash
wc -l Train.csv
```

### Python tips
[python 3.6 format strings](https://docs.python.org/3/whatsnew/3.6.html#whatsnew36-pep498) are a nifty way to format strings

### Machine learning concepts
- **Structured Data**: This is not an agreed upon term. In some cases, it refers to information where the data is in columns and is the same type. For the purposes of this course, the information doesn't have to be the same type
- **pandas**: important datascience library. So common that it's the standard to abbreviate it to pd
  - includes the concept of dataframes
- **[NumPy](http://www.numpy.org/)**: python scientific computing library. Lets us treat dataframes as python variables
- **Regressors**: Predict _continuous_ variables
- **Classifiers**: Predict _classifiable variables_
- **Ordinal Classifiable Variables**: categories that are ordered
- **Random Forest**: universal machine learning technique for prediction. It's a method for regression and classification. [wiki page](https://en.wikipedia.org/wiki/Random_forest)
  - generally doesn't overfit things
  - generally doesn't make assumptions
  - trivially parallelizable

- **[Curse of dimensionality](https://en.wikipedia.org/wiki/Curse_of_dimensionality)**: Apparently _not quite true_. It's the idea that the more columns/dimentions you add, the more likely you have a point that is on the edge of at least one dimention, so the distance between points becomes less meaningful. This isn't quite true because _k-nearest neighbors works well, regardless of dimentions_
- **[No free lunch theorem](https://en.wikipedia.org/wiki/No_free_lunch_theorem)**: Apparently _not quite true_. Mathematical folklore theorem that says that no mathematical model fits perfectly for any dataset. _Real world datasets generally aren't random_, so you can have useful models for things

### Jupyter notebook tips
If you include these in a Jupyter notebook, the stuff will auto-reload
``` python
%load_ext autoreload
%autoreload 2
```

include this if you want to make plots inside of a notebook
``` python
%matplotlib inline
```
- If you want to figure out where a command comes from, just type it into a code box. If you want a man page, add a question mark. Two question marks, and it displays the function source code.

`shift+tab` on a function displays more information. You can hit those keys once, twice or three times, depending on the amount of information you want

If you're missing a library in the Jupyter Notebook, feel free to `pip install the_library` in the terminal. You may need to restart your kernel.


