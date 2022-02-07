roux.stat package
*****************


Submodules
==========


roux.stat.binary module
=======================

roux.stat.binary.classify_bools(l)

roux.stat.binary.compare_bools_jaccard(x, y)

roux.stat.binary.compare_bools_jaccard_df(df)

roux.stat.binary.f_statistic(y_true, y_pred, n, p)

   source: https://github.com/saezlab/protein_attenuation/blob/6c1e81
   af37d72ef09835ee287f63b000c7c6663c/src/protein_attenuation/utils.py

roux.stat.binary.frac(x)

roux.stat.binary.get_roc_auc(true, test, outmore=False)

roux.stat.binary.get_stats_confusion_matrix(df_)

roux.stat.binary.log_likelihood(y_true, y_pred)

   source: https://github.com/saezlab/protein_attenuation/blob/6c1e81
   af37d72ef09835ee287f63b000c7c6663c/src/protein_attenuation/utils.py

roux.stat.binary.perc(x)


roux.stat.cluster module
========================

roux.stat.cluster.check_clusters(df)

roux.stat.cluster.cluster_1d(ds, n_clusters, clf_type='gmm', random_state=88, test=False, returns=['df', 'coff', 'ax', 'model'], ax=None, **kws_clf)

roux.stat.cluster.get_clusters(X, n_clusters, random_state=88, params={}, test=False)

roux.stat.cluster.get_clusters_optimum(X, n_clusters=range(2, 11), params_clustering={}, test=False)

   Parameters:
      **X** -- samples to cluster in indexed

   cluster center intertia

roux.stat.cluster.get_ddist(df, window_size_max=10, corr=False)

roux.stat.cluster.get_n_clusters_optimum(df5, test=False)

roux.stat.cluster.get_pos_umap(df1, spread=100, test=False, k='', **kws)

roux.stat.cluster.plot_silhouette(df, n_clusters_optimum=None, ax=None)


roux.stat.corr module
=====================

roux.stat.corr.check_collinearity(df3, threshold)

   TODO:
      calculate variance inflation factor (VIF).

roux.stat.corr.corr_between(df1, df2, method)

   df1 in columns df2 in rows

roux.stat.corr.corr_to_str(method, r, p, fmt='<', n=True, ci=None, ci_type=None, magnitide=True)

roux.stat.corr.corr_within(df, method='spearman')

   Returns:
      linear

roux.stat.corr.corrdf(df1, colindex, colsample, colvalue, colgroupby=None, min_samples=1, fast=False, drop_diagonal=True, drop_duplicates=True, **kws)

   linear df

roux.stat.corr.corrdfs(df1, df2, colindex, colsample, colvalue, colgroupby=None, min_samples=1, **kws)

   linear df

roux.stat.corr.get_corr(x, y, method='spearman', bootstrapped=False, ci_type='max', magnitide=True, outstr=False, **kws)

   between vectors

roux.stat.corr.get_corr_between(p, colmut, colindex, colsample, colvalue, colgroupby=None, force=False, **kws_replacemany)

roux.stat.corr.get_corr_bootstrapped(x, y, method='spearman', ci_type='max', random_state=1)

roux.stat.corr.get_corr_within(p, colmut, colindex, colsample, colvalue, colgroupby, force=False, **kws_replacemany)

roux.stat.corr.get_partial_corrs(df, xs, ys, method='spearman', splits=5)

   xs=['protein expression balance','coexpression'] ys=[
   'coexpression',
   'combined_score',['combined_score','coexpression'],]

roux.stat.corr.get_pearsonr(x, y)

roux.stat.corr.get_spearmanr(x, y)

roux.stat.corr.pairwise_chi2(df1, cols_values)


roux.stat.diff module
=====================

roux.stat.diff.apply_get_significant_changes(df1, cols_value, cols_groupby, cols_grouped, fast=False, **kws)

roux.stat.diff.balance(a, b, absolute=True)

roux.stat.diff.binby_pvalue_coffs(df1, coffs=[0.01, 0.05, 0.25], color=False, testn='MWU test, FDR corrected', colindex='genes id', colgroup='tissue', preffix='', colns=None, palette=None)

roux.stat.diff.diff(a, b, absolute=True)

roux.stat.diff.filter_regressions(df1, variable, colindex='gene id', coff_q=0.1, by_covariates=True, coff_p_covariates=0.05, test=False)

roux.stat.diff.get_col2metrics(df, colxs, coly, method='mannwhitneyu', alternative='two-sided')

   coly: two values

roux.stat.diff.get_demo_data()

roux.stat.diff.get_diff_sorted(a, b)

roux.stat.diff.get_pval(df, colvalue='value', colsubset='subset', colvalue_bool=False, colindex=None, subsets=None, test=False)

   either colsubset or subsets are needed  :param colvalue: dtype=bool
   (dtype=object not supported)

roux.stat.diff.get_q(ds1, col=None, verb=True, test_coff=0.1)

roux.stat.diff.get_ratio_sorted(a, b, increase=True)

roux.stat.diff.get_significant_changes(df1, alpha, changeby='', fdr=True, value_aggs=['mean', 'median'])

   groupby to get the comparable groups  # if both mean and median are
   high :param changeby: "" if check for change by both mean and
   median

roux.stat.diff.get_stat(df1, colsubset, colvalue, colindex, subsets=None, cols_subsets=['subset1', 'subset2'], df2=None, stats=[<function mean>, <function median>, <function var>, <built-in function len>], coff_samples_min=None, verb=False, **kws)

   Either MWU or FE :param df2: pairs of comparisons between subsets
   either colsubset or subsets are needed

roux.stat.diff.get_stats(df1, colsubset, cols_value, colindex, subsets=None, df2=None, cols_subsets=['subset1', 'subset2'], stats=[<function mean>, <function median>, <function var>, <built-in function len>], axis=0, test=False, **kws)

   Iterate over cols_value, :param axis: 1 if different tests else use
   0. :param df2: pd.DataFrame({"subset1":['test'],

      "subset2":['reference']})

   TODOS: no col prefix if len(cols_value)==1

roux.stat.diff.get_stats_groupby(df1, cols, alpha, fast=False, **kws)

   Iterate over groups

roux.stat.diff.get_stats_regression(df_, d0={}, variable=None, covariates=None, converged_only=False, out='df', verb=False, test=False, **kws)

   Params variable:
      to get params of e.g. 'C(variable)[T.True]'

   Params covariates:
      variables

   Params d0:
      model name to base equation e.g. 'y ~ x'

roux.stat.diff.get_subset2metrics(df, colvalue, colsubset, colindex, outstr=False, subset_control=None)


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

   X : 2D array of float, shape (M, N)
      The input data, with M rows (genes/features) and N columns
      (samples).

   Xn : 2D array of float, shape (M, N)
      The normalized data.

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
