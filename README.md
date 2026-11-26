# analysis-statistical

A small Python cheatsheet of descriptive statistics, implemented by hand so the formulas stay visible. Function and output names are in Indonesian.

## What it covers

All of it lives in `main.py`:

- Mean, median and mode (`mean`, `median`, `modus`; the mode returns "Tidak ada modus" when no value repeats)
- Sample variance and sample standard deviation (`variansi`, `simpangan_baku`, using n - 1)
- Lower and upper quartile (`kuartil_bawah`, `kuartil_atas`, using the (n + 1) position rule)
- Percentiles and deciles (`percentil_ke_n`, `desil_ke_n`, via `numpy.percentile`)

## Tech stack

- Python 3
- NumPy
- Standard library `math`

## Run it

```bash
pip install numpy
python main.py
```

Running the script prints every statistic for the sample data `[1, 2, ..., 10]`. To use your own data, import the functions from `main.py` or edit the example list at the bottom of the file.

## Structure

```
main.py       statistics functions and a small demo under __main__
.gitignore
```

## Note

`median`, `modus` and the quartile functions sort the list they receive in place, so pass a copy if you need to keep the original order.
