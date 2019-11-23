```
# Load python 3.6 executable from which to construct our own environment
# this line is only applicable for people using the UMC Utrecht HPC.
module load python/3.6.1
# Construct the environment:
virtualenv -p `which python3` singlecellmultiomicsenv

# Activate the environment:
source ./singlecellmultiomicsenv/bin/activate
pip install pip --upgrade -U
pip install setuptools --upgrade -U

# Clone the package:
git clone https://github.com/BuysDB/SingleCellMultiOmics
# Install the package
pip install ./SingleCellMultiOmics
# Update some packages:
pip install --upgrade setuptools pytest
pip install https://github.com/BuysDB/pysamiterators/archive/master.zip
# Run tests:
cd SingleCellMultiOmics
python setup.py test
```


