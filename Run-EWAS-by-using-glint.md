cd [[DEEP_scripts_directory]]/DEEP_mqtls

mamba env create --file ./resources/bin/hase/environment.yml
```
mamba activate hase_py2
cd ./resources/bin
wget https://github.com/cozygene/glint/archive/refs/tags/1.0.4.tar.gz
tar -xzf 1.0.4.tar.gz
```
cd [[glint_directory]] # wherever you want to store glint


# if you are not installing glint in your home directory you need to change the path from $HOME to wherever it is
export PYTHONPATH=$HOME/glint-1.0.4:$PYTHONPATH
python $HOME/glint-1.0.4/glint.py --help

# you may have to install some dependencies - make sure they are compatible with python 2.7.
