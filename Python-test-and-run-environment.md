```
module load python/3.6.1
virtualenv -p `which python3` singlecellmultiomicsenv

source ./singlecellmultiomicsenv/bin/activate

git clone https://github.com/BuysDB/SingleCellMultiOmics
pip install ./SingleCellMultiOmics
```
# Run tests:

```
cd SingleCellMultiOmics
python setup.py test
```
