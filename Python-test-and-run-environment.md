```
virtualenv -p `which python3` singlecellmultiomicsenv

source ./singlecellmultiomicsenv/bin/activate

git clone https://github.com/BuysDB/HandleLimiter
git clone https://github.com/BuysDB/pysamiterators
git clone https://github.com/BuysDB/SingleCellMultiOmics

pip install -e ./HandleLimiter  -e ./pysamiterators  -e ./SingleCellMultiOmics
```
# Run tests:
```
pip install --install-option test
```
Or
run tests:
```
python setup.py test
```
