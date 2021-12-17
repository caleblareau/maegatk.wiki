# Install maegatk

**Recommended:**
First, create a `python` virtual environment in some working directory to keep things tidy:

```
python3 -m venv venv3
source venv3/bin/activate
```

Next, install `maegatk` from [PyPi](https://pypi.org/project/maegatk/):

```
pip3 install maegatk
```

This should be all that you need. To verify: 

```
maegatk --version
```

## Additional requirements for native execution

In addition the python `maegatk` package, the following `R` packages `GenomicRanges`, `data.table`, `SummarizedExperiment`, and `Matrix`. **Note:** if you specify the flag `--skip-R`, you can avoid the internal `R` execution but will have plain text enumerations of the mitochondrial genetic data. 

We utilize fgbio tools for PCR duplicate removal. Thus, `java` is by default a required dependency. While not recommended, you can avoid this dependency by throwing the `--keep-duplicates` flag, which will circumvent the `java` call (but retain likely PCR duplicates, which we've found decreases the interpretability of variants by introducing additional false positives). If you retain duplicates, then maegatk isn't doing anything for you, and you should consider running [mgatk](https://github.com/caleblareau/mgatk). 

<br><br>