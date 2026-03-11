### WMT in MPAS-Ocean

Create environment with:

```
conda env create -f ci/environment.yml
pip install -e .
python -m ipykernel install --user --name test_environment_MPASO-WMT --display-name "Python (test_environment_MPASO-WMT)"
```