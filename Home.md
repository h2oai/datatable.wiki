`datatable` project is still in Alpha stage, meaning that some parts of the core functionality are still missing, and the API may not be fully stabilized. Nevertheless, significant parts are already implemented and useful.
 
We invite anyone who is interested to contribute, whether through pull requests, or tests, or bug reports, or api suggestions, or generic discussion.


## Current functionality overview

* Create a Frame from a variety of sources, such as `numpy` arrays, `pandas` DataFrames, raw python objects, etc:
  ```
  df1 = dt.Frame(np.random.randn(1000000))
  df2 = dt.Frame(pd.DataFrame({"A": range(1000)}))
  df3 = dt.Frame({"n": [1, 3], "s": ["foo", "bar"]})
  ```
* Convert an existing Frame into a `numpy` array, a `pandas` DataFrame, or a pure-python object:
  ```
  nparr = df1.tonumpy()
  pddfr = df1.topandas()
  pyobj = df1.topython()
  ```
* Fast and convenient parsing of text (csv) files:
  ```
  df = dt.fread("train.csv")
  ```
  * Automatically detect separator, header, column types, quoting rule, etc;
  * Read from file, URL, shell, raw text, archives, glob;
  * Multi-threaded file reading for maximum speed;
  * Progress indicator when reading large files;
  * Read both RFC4180-compliant and non-compliant files.
* Write Frame's content into a `csv` file (also multi-threaded):
  ```
  df.to_csv("out.csv")
  ```
* Save a Frame into a binary format on disk, then open it later instantly regardless of data size:
  ```
  df.save("out.nff")
  df2 = dt.open("out.nff")
  ```
* Basic Frame properties:
  ```
  print(df.shape)   # (nrows, ncols)
  print(df.names)   # column names
  print(df.stypes)  # column types
  ```
* Compute per-column summary stats:
  ```
  df.sum()
  df.max()
  df.min()
  df.mean()
  df.sd()
  df.mode()
  df.nmodal()
  df.nunique()
  ```
* Select subsets of rows / columns
  ```
  df["A"]            # select 1 column
  df[:10, :]         # first 10 rows
  df[::-1, "A":"D"]  # reverse rows order, columns from A to D
  df[27, 3]          # single element in row 27, column 3 (0-based)
  ```
* Delete rows / columns
  ```
  del df["D"]        # delete column D
  del df[f.A < 0, :] # delete rows where column A has negative values
  ```
* Filter rows via an expression (here `mean`, `sd`, `f` are all symbols imported from `datatable`)
  ```
  df[(f.x > mean(f.y) + 2.5 * sd(f.y)) | (f.x < -mean(f.y) - sd(f.y)), :]
  ```
* Compute columnar expressions:
  ```
  df[:, {"x": f.x, "y": f.y, "x+y": f.x + f.y, "x-y": f.x - f.y}]
  ```
* Sort columns
  ```
  df.sort("A")
  ```
* Groupby calculations
  ```
  df(select=mean(f.x), groupby="y")
  ```
* Append rows / columns to a Frame
  ```
  df1.cbind(df2, df3)
  df1.rbind(df4, force=True)
  ```