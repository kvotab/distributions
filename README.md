# Probability Distributions

Define, draw and compare probability distributions in the browser: 38
parametric families in several parameterisations each, empirical distributions
from data, mixtures, truncation, summary statistics, fits by maximum likelihood
and the method of moments ranked by AIC, BIC and goodness-of-fit tests, with a
parametric bootstrap for how sure a fit is, fits to percentiles, and
calculations from probabilities to Monte Carlo sums, whose draws can have rank
correlations. Data come from CSV files, Excel workbooks or the clipboard, and
values known only as limits ("<0.5") count as what they are. A set of
distributions has a title and notes; it can be saved as a file, sent as a link,
printed or saved as a report, taken to Excel and written as a Python script.

**On the web:** <https://kvotab.se/distributions.html>

This repository holds Probability Distributions on its own: the page
`distributions.html` and its folder `distributions/`, with the files of the
site that they use, at the same paths as in
[kvotab/kvotab.github.io](https://github.com/kvotab/kvotab.github.io), the
site's own repository. It is made from there by a script, so changes and issues
go there; each commit here names the commit it was made from.

## Running it

```sh
python3 resources/tests/serve.py 8000
```

and open <http://127.0.0.1:8000/distributions.html>.
[distributions/README.md](distributions/README.md) says more: what is in the
folder, and how to run the tests.

## Licence

Kvot AB's code is under the MIT licence ([LICENSE](LICENSE)); the libraries,
fonts and data it uses keep their own, listed in
[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
