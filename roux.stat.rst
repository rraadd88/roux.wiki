roux.stat package
*****************


Submodules
==========


roux.stat.binary module
=======================

roux.stat.binary.classify_bools(l: list) -> str

   Classify bools.

   Parameters:
      **l** (*list*) -- list of bools

   Returns:
      classification.

   Return type:
      str

roux.stat.binary.compare_bools_jaccard(x, y)

   Compare bools in terms of the jaccard index.

   Parameters:
      * **x** (*list*) -- list of bools.

      * **y** (*list*) -- list of bools.

   Returns:
      jaccard index.

   Return type:
      float

roux.stat.binary.compare_bools_jaccard_df(df: pandas.core.frame.DataFrame) -> pandas.core.frame.DataFrame

   Pairwise compare bools in terms of the jaccard index.

   Parameters:
      **df** (*DataFrame*) -- dataframe with boolean columns.

   Returns:
      matrix with comparisons between the columns.

   Return type:
      DataFrame

roux.stat.binary.f_statistic(y_true, y_pred, n, p)

   F-statistic.

   Parameters:
      * **y_true** (*list*) -- True

      * **y_pred** (*list*) -- Predicted.

   Returns:
      F-statistic

   Return type:
      float

   Reference:
      1. https://github.com/saezlab/protein_attenuation/blob/6c1e81af
         37d72ef09835ee287f63b000c7c6663c/src/protein_attenuation/uti
         ls.py

roux.stat.binary.frac(x: list) -> float

   Fraction.

   Parameters:
      **x** (*list*) -- list of bools.

   Returns:
      fraction of True values.

   Return type:
      float

roux.stat.binary.get_stats_confusion_matrix(df_: pandas.core.frame.DataFrame) -> pandas.core.frame.DataFrame

   Get stats confusion matrix.

   Parameters:
      **df** (*DataFrame*) -- Confusion matrix.

   Returns:
      stats.

   Return type:
      DataFrame

roux.stat.binary.log_likelihood(y_true: list, y_pred: list) -> float

   Log likelihood.

   Parameters:
      * **y_true** (*list*) -- True

      * **y_pred** (*list*) -- Predicted.

   Returns:
      log likelihood

   Return type:
      float

   Reference:
      1. https://github.com/saezlab/protein_attenuation/blob/6c1e81af
         37d72ef09835ee287f63b000c7c6663c/src/protein_attenuation/uti
         ls.py

roux.stat.binary.perc(x: list) -> float

   Percentage.

   Parameters:
      **x** (*list*) -- list of bools.

   Returns:
      Percentage of the True values

   Return type:
      float


roux.stat.cluster module
========================

roux.stat.cluster.check_clusters(df: pandas.core.frame.DataFrame)

   Check clusters.

   Parameters:
      **df** (*DataFrame*) -- dataframe.

roux.stat.cluster.cluster_1d(ds: pandas.core.series.Series, n_clusters: int, clf_type='gmm', random_state=88, test=False, returns=['df', 'coff', 'ax', 'model'], ax=None, bins=50, **kws_clf) -> dict

   Cluster 1D data.

   Parameters:
      * **ds** (*Series*) -- series.

      * **n_clusters** (*int*) -- number of clusters.

      * **clf_type** (*str**, **optional*) -- type of classification.
        Defaults to 'gmm'.

      * **random_state** (*int**, **optional*) -- random state.
        Defaults to 88.

      * **test** (*bool**, **optional*) -- test. Defaults to False.

      * **returns** (*list**, **optional*) -- return format. Defaults
        to ['df','coff','ax','model'].

      * **ax** (*axes**, **optional*) -- axes object. Defaults to
        None.

      * **bins** (*int**, **optional*) -- number of bins. Defaults to
        50.

   Raises:
      **ValueError** -- clf_type

   Returns:
      _description_

   Return type:
      dict

roux.stat.cluster.get_clusters(X: numpy.array, n_clusters: int, random_state=88, params={}, test=False) -> dict

   Get clusters.

   Parameters:
      * **X** (*np.array*) -- vector

      * **n_clusters** (*int*) -- int

      * **random_state** (*int**, **optional*) -- random state.
        Defaults to 88.

      * **params** (*dict**, **optional*) -- parameters for the
        *MiniBatchKMeans* function. Defaults to {}.

      * **test** (*bool**, **optional*) -- test. Defaults to False.

   Returns:
   Return type:
      dict

roux.stat.cluster.get_clusters_optimum(X: numpy.array, n_clusters=range(2, 11), params_clustering={}, test=False) -> dict

   Get optimum clusters.

   Parameters:
      * **X** (*np.array*) -- samples to cluster in indexed format.

      * **n_clusters** (*int**, **optional*) -- _description_.
        Defaults to range(2,11).

      * **params_clustering** (*dict**, **optional*) -- parameters
        provided to *get_clusters*. Defaults to {}.

      * **test** (*bool**, **optional*) -- test. Defaults to False.

   Returns:
      _description_

   Return type:
      dict

roux.stat.cluster.get_n_clusters_optimum(df5: pandas.core.frame.DataFrame, test=False) -> int

   Get n clusters optimum.

   Parameters:
      * **df5** (*DataFrame*) -- input dataframe

      * **test** (*bool**, **optional*) -- test. Defaults to False.

   Returns:
      knee point.

   Return type:
      int

roux.stat.cluster.get_pos_umap(df1, spread=100, test=False, k='', **kws)

   Get positions of the umap points.

   Parameters:
      * **df1** (*DataFrame*) -- input dataframe

      * **spread** (*int**, **optional*) -- spead extent. Defaults to
        100.

      * **test** (*bool**, **optional*) -- test. Defaults to False.

      * **k** (*str**, **optional*) -- number of clusters. Defaults to
        ''.

   Returns:
      output dataframe.

   Return type:
      DataFrame

roux.stat.cluster.plot_silhouette(df: pandas.core.frame.DataFrame, n_clusters_optimum=None, ax=None)

   Plot silhouette

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **n_clusters_optimum** (*int**, **optional*) -- number of
        clusters. Defaults to None:int.

      * **ax** (*axes**, **optional*) -- axes object. Defaults to
        None:axes.

   Returns:
      axes object. Defaults to None:axes.

   Return type:
      ax (axes, optional)


roux.stat.corr module
=====================

roux.stat.corr.check_collinearity(df3: pandas.core.frame.DataFrame, threshold: float) -> pandas.core.frame.DataFrame

   Check collinearity.

   Parameters:
      * **df3** (*DataFrame*) -- input dataframe.

      * **threshold** (*float*) -- minimum threshold for the
        colinearity.

   Returns:
      output dataframe.

   Return type:
      DataFrame

   TODOs:
      1. Calculate variance inflation factor (VIF).

roux.stat.corr.corr_between(df1: pandas.core.frame.DataFrame, df2: pandas.core.frame.DataFrame, method: str) -> pandas.core.frame.DataFrame

   Correlate between dataframes.

   Parameters:
      * **df1** (*DataFrame*) -- pd.DataFrame #1. Its columns are
        mapped to the columns of the output matrix.

      * **df2** (*DataFrame*) -- pd.DataFrame #2. Its columns are
        mapped to the rows of the output matrix.

      * **method** (*methodname*) -- method name

   Returns:
      correlation matrix.

   Return type:
      DataFrame

roux.stat.corr.corr_to_str(method: str, r: float, p: float, fmt='<', n=True, ci=None, ci_type=None, magnitide=True) -> str

   Correlation to string

   Parameters:
      * **method** (*str*) -- method name.

      * **r** (*float*) -- correlation coefficient.

      * **p** (*float*) -- p-value

      * **fmt** (*str**, **optional*) -- format of the p-value.
        Defaults to '<'.

      * **n** (*bool**, **optional*) -- sample size. Defaults to True.

      * **ci** (*_type_**, **optional*) -- confidence interval.
        Defaults to None.

      * **ci_type** (*_type_**, **optional*) -- confidence interval
        type. Defaults to None.

      * **magnitide** (*bool**, **optional*) -- show magnitude of the
        sample size. Defaults to True.

   Returns:
      string with the correation stats.

   Return type:
      str

roux.stat.corr.corr_within(df: pandas.core.frame.DataFrame, method='spearman') -> pandas.core.frame.DataFrame

   Correlation within a dataframe.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **method** (*str**, **optional*) -- method name. Defaults to
        'spearman'.

   Returns:
      output dataframe.

   Return type:
      DataFrame

roux.stat.corr.corrdf(df1: pandas.core.frame.DataFrame, colindex: str, colsample: str, colvalue: str, colgroupby=None, min_samples=1, fast=False, drop_diagonal=True, drop_duplicates=True, **kws) -> pandas.core.frame.DataFrame

   Correlate within a dataframe.

   Parameters:
      * **df1** (*DataFrame*) -- input dataframe.

      * **colindex** (*str*) -- index column.

      * **colsample** (*str*) -- column with samples.

      * **colvalue** (*str*) -- column with the values.

      * **colgroupby** (*str**, **optional*) -- column with the
        groups. Defaults to None.

      * **min_samples** (*int**, **optional*) -- minimum allowed
        sample size. Defaults to 1.

      * **fast** (*bool**, **optional*) -- use parallel processing.
        Defaults to False.

      * **drop_diagonal** (*bool**, **optional*) -- drop values at the
        diagonal of the output. Defaults to True.

      * **drop_duplicates** (*bool**, **optional*) -- drop duplicate
        values. Defaults to True.

   Keyword Arguments:
      **kws** -- parameters provided to *corr_within* function.

   Returns:
      output dataframe.

   Return type:
      DataFrame

roux.stat.corr.corrdfs(df1: pandas.core.frame.DataFrame, df2: pandas.core.frame.DataFrame, colindex: str, colsample: str, colvalue: str, colgroupby=None, min_samples=1, **kws)

   Correlate between dataframes.

   Parameters:
      * **df1** (*DataFrame*) -- input dataframe.

      * **colindex** (*str*) -- index column.

      * **colsample** (*str*) -- column with samples.

      * **colvalue** (*str*) -- column with the values.

      * **colgroupby** (*str**, **optional*) -- column with the
        groups. Defaults to None.

      * **min_samples** (*int**, **optional*) -- minimum allowed
        sample size. Defaults to 1.

   Keyword Arguments:
      **kws** -- parameters provided to *corr_between* function.

   Returns:
      output dataframe.

   Return type:
      DataFrame

roux.stat.corr.get_corr(x: numpy.array, y: numpy.array, method='spearman', bootstrapped=False, ci_type='max', magnitide=True, outstr=False, **kws)

   Correlation between vectors (wrapper).

   Parameters:
      * **x** (*np.array*) --

      * **y** (*np.array*) --

      * **method** (*str**, **optional*) -- method name. Defaults to
        'spearman'.

      * **bootstrapped** (*bool**, **optional*) -- bootstraping.
        Defaults to False.

      * **ci_type** (*str**, **optional*) -- confidence interval type.
        Defaults to 'max'.

      * **magnitide** (*bool**, **optional*) -- show magnitude.
        Defaults to True.

      * **outstr** (*bool**, **optional*) -- output as string.
        Defaults to False.

   Keyword Arguments:
      **kws** -- parameters provided to *get_corr_bootstrapped*
      function.

roux.stat.corr.get_corr_bootstrapped(x: numpy.array, y: numpy.array, method='spearman', ci_type='max', random_state=1) -> tuple

   Get correlations after bootstraping.

   Parameters:
      * **x** (*np.array*) -- x vector.

      * **y** (*np.array*) -- y vector.

      * **method** (*str**, **optional*) -- method name. Defaults to
        'spearman'.

      * **ci_type** (*str**, **optional*) -- confidence interval type.
        Defaults to 'max'.

      * **random_state** (*int**, **optional*) -- random state.
        Defaults to 1.

   Returns:
      mean correlation coefficient, confidence interval

   Return type:
      tuple

roux.stat.corr.get_partial_corrs(df: pandas.core.frame.DataFrame, xs: list, ys: list, method='spearman', splits=5) -> pandas.core.frame.DataFrame

   Get partial correlations.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **xs** (*list*) -- columns used as x variables.

      * **ys** (*list*) -- columns used as y variables.

      * **method** (*str**, **optional*) -- method name. Defaults to
        'spearman'.

      * **splits** (*int**, **optional*) -- number of splits. Defaults
        to 5.

   Returns:
      output dataframe.

   Return type:
      DataFrame

roux.stat.corr.get_pearsonr(x: numpy.array, y: numpy.array) -> tuple

   Get Pearson correlation coefficient.

   Parameters:
      * **x** (*np.array*) -- x vector.

      * **y** (*np.array*) -- y vector.

   Returns:
      rs, p-value

   Return type:
      tuple

roux.stat.corr.get_spearmanr(x: numpy.array, y: numpy.array) -> tuple

   Get Spearman correlation coefficient.

   Parameters:
      * **x** (*np.array*) -- x vector.

      * **y** (*np.array*) -- y vector.

   Returns:
      rs, p-value

   Return type:
      tuple

roux.stat.corr.pairwise_chi2(df1: pandas.core.frame.DataFrame, cols_values: list) -> pandas.core.frame.DataFrame

   Pairwise chi2 test.

   Parameters:
      * **df1** (*DataFrame*) -- pd.DataFrame

      * **cols_values** (*list*) -- list of columns.

   Returns:
      output dataframe.

   Return type:
      DataFrame


roux.stat.diff module
=====================

roux.stat.diff.apply_get_significant_changes(df1: pandas.core.frame.DataFrame, cols_value: list, cols_groupby: list, cols_grouped: list, fast=False, **kws) -> pandas.core.frame.DataFrame

   Apply on dataframe to get significant changes.

   Parameters:
      * **df1** (*DataFrame*) -- input dataframe.

      * **cols_value** (*list*) -- columns with values.

      * **cols_groupby** (*list*) -- columns with groups.

   Returns:
      output dataframe.

   Return type:
      DataFrame

roux.stat.diff.balance(a: float, b: float, absolute=True) -> float

   Balance.

   Parameters:
      * **a** (*float*) -- value #1.

      * **b** (*float*) -- value #2.

      * **absolute** (*bool**, **optional*) -- absolute difference.
        Defaults to True.

   Returns:
      output.

   Return type:
      float

roux.stat.diff.binby_pvalue_coffs(df1: pandas.core.frame.DataFrame, coffs=[0.01, 0.05, 0.25], color=False, testn='MWU test, FDR corrected', colindex='genes id', colgroup='tissue', preffix='', colns=None, palette=None) -> tuple

   Bin data by pvalue cutoffs.

   Parameters:
      * **df1** (*DataFrame*) -- input dataframe.

      * **coffs** (*list**, **optional*) -- cut-offs. Defaults to
        [0.01,0.05,0.25].

      * **color** (*bool**, **optional*) -- color asignment. Defaults
        to False.

      * **testn** (*str**, **optional*) -- test number. Defaults to
        'MWU test, FDR corrected'.

      * **colindex** (*str**, **optional*) -- column with index.
        Defaults to 'genes id'.

      * **colgroup** (*str**, **optional*) -- column with the groups.
        Defaults to 'tissue'.

      * **preffix** (*str**, **optional*) -- prefix. Defaults to ''.

      * **colns** (*_type_**, **optional*) -- columns number. Defaults
        to None.

      * **notcountedpalette** (*_type_**, **optional*) --
        _description_. Defaults to None.

   Returns:
      output.

   Return type:
      tuple

   -[ Notes ]-

   1. To be deprecated in the favor of the functions used for
      enrichment analysis for example.

roux.stat.diff.diff(a: float, b: float, absolute=True) -> float

   Get difference

   Parameters:
      * **a** (*float*) -- value #1.

      * **b** (*float*) -- value #2.

      * **absolute** (*bool**, **optional*) -- get absolute
        difference. Defaults to True.

   Returns:
      output.

   Return type:
      float

roux.stat.diff.filter_regressions(df1: pandas.core.frame.DataFrame, variable: str, colindex: str, coff_q=0.1, by_covariates=True, coff_p_covariates=0.05, test=False) -> pandas.core.frame.DataFrame

   Filter regression statistics.

   Parameters:
      * **df1** (*DataFrame*) -- input dataframe.

      * **variable** (*str*) -- variable name to filter by.

      * **colindex** (*str*) -- columns with index.

      * **coff_q** (*float**, **optional*) -- cut-off on the q-value.
        Defaults to 0.1.

      * **by_covariates** (*bool**, **optional*) -- filter by these
        covaliates. Defaults to True.

      * **coff_p_covariates** (*float**, **optional*) -- cut-off on
        the p-value for the covariates. Defaults to 0.05.

      * **test** (*bool**, **optional*) -- test. Defaults to False.

   Raises:
      **ValueError** -- pval.

   Returns:
      output.

   Return type:
      DataFrame

roux.stat.diff.get_col2metrics(df, colxs: list, coly: str, method='mannwhitneyu', alternative='two-sided') -> dict

   Get column-wise metrics.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **colxs** (*list*) -- columns.

      * **coly** (*str*) -- y column, contains 2 values.

      * **method** (*str**, **optional*) -- method name. Defaults to
        'mannwhitneyu'.

      * **alternative** (*str**, **optional*) -- alternative for the
        statistical test. Defaults to 'two-sided'.

   Returns:
      output.

   Return type:
      dict

roux.stat.diff.get_demo_data()

   Demo data to test the differences.

roux.stat.diff.get_diff_sorted(a: float, b: float) -> float

   Difference sorted/absolute.

   Parameters:
      * **a** (*float*) -- value #1.

      * **b** (*float*) -- value #2.

   Returns:
      output.

   Return type:
      float

roux.stat.diff.get_pval(df: pandas.core.frame.DataFrame, colvalue='value', colsubset='subset', colvalue_bool=False, colindex=None, subsets=None, test=False, fun=None) -> tuple

   Get p-value.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **colvalue** (*str**, **optional*) -- column with values.
        Defaults to 'value'.

      * **colsubset** (*str**, **optional*) -- column with subsets.
        Defaults to 'subset'.

      * **colvalue_bool** (*bool**, **optional*) -- column with
        boolean values. Defaults to False.

      * **colindex** (*str**, **optional*) -- column with the index.
        Defaults to None.

      * **subsets** (*list**, **optional*) -- subset types. Defaults
        to None.

      * **test** (*bool**, **optional*) -- test. Defaults to False.

      * **fun** (*function**, **optional*) -- function. Defaults to
        None.

   Raises:
      * **ArgumentError** -- colvalue or colsubset not found in df.

      * **ValueError** -- need only 2 subsets.

   Returns:
      stat,p-value

   Return type:
      tuple

roux.stat.diff.get_q(ds1, col=None, verb=True, test_coff=0.1)

roux.stat.diff.get_ratio_sorted(a: float, b: float, increase=True) -> float

   Get ratio sorted.

   Parameters:
      * **a** (*float*) -- value #1.

      * **b** (*float*) -- value #2.

      * **increase** (*bool**, **optional*) -- check for increase.
        Defaults to True.

   Returns:
      output.

   Return type:
      float

roux.stat.diff.get_significant_changes(df1: pandas.core.frame.DataFrame, coff_p=0.025, coff_q=0.1, alpha=None, changeby='', value_aggs=['mean', 'median']) -> pandas.core.frame.DataFrame

   Get significant changes.

   Parameters:
      * **df1** (*DataFrame*) -- input dataframe.

      * **coff_p** (*float**, **optional*) -- cutoff on p-value.
        Defaults to 0.025.

      * **coff_q** (*float**, **optional*) -- cutoff on q-value.
        Defaults to 0.1.

      * **alpha** (*float**, **optional*) -- alias for *coff_p*.
        Defaults to None.

      * **changeby** (*str**, **optional*) -- "" if check for change
        by both mean and median. Defaults to "".

      * **value_aggs** (*list**, **optional*) -- values to aggregate.
        Defaults to ['mean','median'].

   Returns:
      output dataframe.

   Return type:
      DataFrame

roux.stat.diff.get_stat(df1: pandas.core.frame.DataFrame, colsubset: str, colvalue: str, colindex: str, subsets=None, cols_subsets=['subset1', 'subset2'], df2=None, stats=[<function mean>, <function median>, <function var>, <built-in function len>], coff_samples_min=None, verb=False, **kws) -> pandas.core.frame.DataFrame

   Get statistics.

   Parameters:
      * **df1** (*DataFrame*) -- input dataframe.

      * **colvalue** (*str**, **optional*) -- column with values.
        Defaults to 'value'.

      * **colsubset** (*str**, **optional*) -- column with subsets.
        Defaults to 'subset'.

      * **colindex** (*str**, **optional*) -- column with the index.
        Defaults to None.

      * **subsets** (*list**, **optional*) -- subset types. Defaults
        to None.

      * **cols_subsets** (*list**, **optional*) -- columns with
        subsets. Defaults to ['subset1', 'subset2'].

      * **df2** (*DataFrame**, **optional*) -- second dataframe.
        Defaults to None.

      * **stats** (*list**, **optional*) -- summary statistics.
        Defaults to [np.mean,np.median,np.var]+[len].

      * **coff_samples_min** (*int**, **optional*) -- minimum sample
        size required. Defaults to None.

      * **verb** (*bool**, **optional*) -- verbose. Defaults to False.

   Keyword Arguments:
      **kws** -- parameters provided to *get_pval* function.

   Raises:
      * **ArgumentError** -- colvalue or colsubset not found in df.

      * **ValueError** -- len(subsets)<2

   Returns:
      output dataframe.

   Return type:
      DataFrame

roux.stat.diff.get_stats(df1: pandas.core.frame.DataFrame, colsubset: str, cols_value: list, colindex: str, subsets=None, df2=None, cols_subsets=['subset1', 'subset2'], stats=[<function mean>, <function median>, <function var>, <built-in function len>], axis=0, test=False, **kws) -> pandas.core.frame.DataFrame

   Get statistics by iterating over columns wuth values.

   Parameters:
      * **df1** (*DataFrame*) -- input dataframe.

      * **colsubset** (*str**, **optional*) -- column with subsets.

      * **cols_value** (*list*) -- list of columns with values.

      * **colindex** (*str**, **optional*) -- column with the index.

      * **subsets** (*list**, **optional*) -- subset types. Defaults
        to None.

      * **df2** (*DataFrame**, **optional*) -- second dataframe, e.g.
        *pd.DataFrame({"subset1":['test'],"subset2":['reference']})*.
        Defaults to None.

      * **cols_subsets** (*list**, **optional*) -- columns with
        subsets. Defaults to ['subset1', 'subset2'].

      * **stats** (*list**, **optional*) -- summary statistics.
        Defaults to [np.mean,np.median,np.var]+[len].

      * **axis** (*int**, **optional*) -- 1 if different tests else
        use 0. Defaults to 0.

   Keyword Arguments:
      **kws** -- parameters provided to *get_pval* function.

   Raises:
      * **ArgumentError** -- colvalue or colsubset not found in df.

      * **ValueError** -- len(subsets)<2

   Returns:
      output dataframe.

   Return type:
      DataFrame

   TODOs:
      1. No column prefix if *len(cols_value)==1*.

roux.stat.diff.get_stats_groupby(df1: pandas.core.frame.DataFrame, cols: list, coff_p: float, coff_q: float, alpha=None, fast=False, **kws) -> pandas.core.frame.DataFrame

   Iterate over groups, to get the differences.

   Parameters:
      * **df1** (*DataFrame*) -- input dataframe.

      * **cols** (*list*) -- columns to interate over.

      * **coff_p** (*float**, **optional*) -- cutoff on p-value.
        Defaults to 0.025.

      * **coff_q** (*float**, **optional*) -- cutoff on q-value.
        Defaults to 0.1.

      * **alpha** (*float**, **optional*) -- alias for *coff_p*.
        Defaults to None.

      * **fast** (*bool**, **optional*) -- parallel processing.
        Defaults to False.

   Returns:
      output dataframe.

   Return type:
      DataFrame

roux.stat.diff.get_stats_regression(df_: pandas.core.frame.DataFrame, d0={}, variable=None, covariates=None, converged_only=False, out='df', verb=False, test=False, **kws) -> pandas.core.frame.DataFrame

   Get stats from regression models.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **d0** (*dict**, **optional*) -- model name to base equation
        e.g. 'y ~ x'. Defaults to {}.

      * **variable** (*_type_**, **optional*) -- to get params of e.g.
        'C(variable)[T.True]'. Defaults to None.

      * **covariates** (*_type_**, **optional*) -- variables. Defaults
        to None.

      * **converged_only** (*bool**, **optional*) -- get the stats
        from the converged models only. Defaults to False.

      * **out** (*str**, **optional*) -- output format. Defaults to
        'df'.

      * **verb** (*bool**, **optional*) -- verbose. Defaults to False.

      * **test** (*bool**, **optional*) -- test. Defaults to False.

   Returns:
      output.

   Return type:
      DataFrame

roux.stat.diff.get_subset2metrics(df: pandas.core.frame.DataFrame, colvalue: str, colsubset: str, colindex: str, outstr=False, subset_control=None) -> dict

   Get subset-wise metrics.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe

      * **colvalue** (*str*) -- column with values.

      * **colsubset** (*str*) -- column with subsets.

      * **colindex** (*str*) -- column with index.

      * **outstr** (*bool**, **optional*) -- if output string.
        Defaults to False.

      * **subset_control** (*str**, **optional*) -- control/reference
        subset. Defaults to None.

   Returns:
      subset-wise metrics

   Return type:
      dict


roux.stat.fit module
====================

roux.stat.fit.fit_2d_distribution_kde(x, y, bandwidth, xmin=None, xmax=None, xbins=100j, ymin=None, ymax=None, ybins=100j, test=False, **kwargs)

   Build 2D kernel density estimate (KDE).

   ## cut off outliers quantile_coff=0.01 params_grid=merge_dicts([ d
   f01.loc[:,var2col.values()].quantile(quantile_coff).rename(index=f
   lip_dict({f"{k}min":var2col[k] for k in var2col})).to_dict(), df01
   .loc[:,var2col.values()].quantile(1-quantile_coff).rename(index=fl
   ip_dict({f"{k}max":var2col[k] for k in var2col})).to_dict(),

      ])

roux.stat.fit.fit_curve_fit(func, xdata=None, ydata=None, bounds=(- inf, inf), test=False, plot=False)

roux.stat.fit.fit_gauss_bimodal(data, bins=50, expected=(1, 0.2, 250, 2, 0.2, 125), test=False)

roux.stat.fit.fit_gaussian2d(x, y, z, grid=True, grids=20, method='linear', off=0, rescalez=True, test=False)

roux.stat.fit.fit_power_law(xdata, ydata, yerr=None, pinit=[1.5, - 1.5], axes=None)

roux.stat.fit.get_grid(x, y, z=None, off=0, grids=100, method='linear', test=False, **kws)


roux.stat.network module
========================

roux.stat.network.get_subgraphs(df1, source='gene1 id', target='gene2 id')


roux.stat.norm module
=====================

roux.stat.norm.get_zscore_robust(x, median, mad)

roux.stat.norm.norm_by_gaussian_kde(values)

   source: https://github.com/saezlab/protein_attenuation/blob/6c1e81
   af37d72ef09835ee287f63b000c7c6663c/src/protein_attenuation/utils.py

roux.stat.norm.norm_by_quantile(X)

   Normalize the columns of X to each have the same distribution.

   Given an expression matrix (microarray data, read counts, etc) of M
   genes by N samples, quantile normalization ensures all samples have
   the same spread of data (by construction).

   The data across each row are averaged to obtain an average column.
   Each column quantile is replaced with the corresponding quantile of
   the average column.

   Parameters:
      **X** (*2D array of float**, **shape** (**M**, **N**)*) -- The
      input data, with M rows (genes/features) and N columns
      (samples).

   Returns:
      **Xn** -- The normalized data.

   Return type:
      2D array of float, shape (M, N)

roux.stat.norm.quantile_norm(X)

   alias

roux.stat.norm.zscore(ds)

roux.stat.norm.zscore_cols(df, cols=None)

roux.stat.norm.zscore_robust(a)

   Example: t = sc.stats.norm.rvs(size=100, scale=1,
   random_state=123456) plt.hist(t,bins=40)
   plt.hist(apply_zscore_robust(t),bins=40)
   print(np.median(t),np.median(apply_zscore_robust(t)))


roux.stat.paired module
=======================

roux.stat.paired.get_stats_paired(df1, cols, input_logscale, prefix=None, drop_cols=False, unidirectional_stats=['min', 'max'], fast=False)


roux.stat.set module
====================

roux.stat.set.get_enrichment(df1, df2, background, colid='gene id', colref='gene set id', colrefname='gene set name', colreftype='gene set type', colrank='rank', outd=None, name=None, cutoff=0.05, permutation_num=1000, verbose=False, no_plot=True, **kws_prerank)

   Return leading edge gene ids:
      high rank first

roux.stat.set.get_enrichments(df1, df2, background, coltest='subset', colid='gene id', colref='gene set id', colreftype='gene set type', fast=False, **kws)

   Parameters:
      * **df1** -- test sets

      * **df2** -- reference sets

roux.stat.set.get_intersection_stats(df, coltest, colset, background_size=None)

roux.stat.set.get_paired_sets_stats(l1, l2)

   overlap, intersection, union, ratio

roux.stat.set.get_set_enrichment_stats(test, sets, background, fdr_correct=True)

   test:
      get_set_enrichment_stats(background=range(120),
         test=range(100), sets={f"set
         {i}":list(np.unique(np.random.randint(low=100,size=i+1))) for
         i in range(100)})

      # background is int get_set_enrichment_stats(background=110,

         test=unique(range(100)), sets={f"set
         {i}":unique(np.random.randint(low=140,size=i+1)) for i in
         range(0,140,10)})

roux.stat.set.test_set_enrichment(tests_set2elements, test2_set2elements, background_size)


roux.stat.solve module
======================

roux.stat.solve.get_intersection_locations(y1, y2, test=False, x=None)

   get x co-ords of the intersections x[idx]


roux.stat.transform module
==========================

roux.stat.transform.anti_plog(x, p, base)

roux.stat.transform.get_bins(ds, bins, value='mid', ignore=False)

roux.stat.transform.get_qbins(ds, bins, value='mid', error='raise')

roux.stat.transform.glog(x, l=2)

   Generalised logarithm

   Parameters:
      * **x** -- number

      * **p** -- number added befor logarithm

roux.stat.transform.log_pval(x)

roux.stat.transform.plog(x, p, base)

   psudo-log

   Parameters:
      * **x** -- number

      * **p** -- number added befor logarithm

roux.stat.transform.rescale(a, range1=None, range2=[0, 1])

roux.stat.transform.rescale_divergent(df1, col)


roux.stat.variance module
=========================

roux.stat.variance.confidence_interval_95(x)

roux.stat.variance.get_ci(rs, ci_type, outstr=False)


Module contents
===============
