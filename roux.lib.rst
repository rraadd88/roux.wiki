roux.lib package
****************


Submodules
==========


roux.lib.df module
==================

For processing individual pandas DataFrames/Series

roux.lib.df.agg_bools(df1, cols)

   Bools to columns. Reverse of one-hot encoder (*get_dummies*).

   Parameters:
      * **df1** (*DataFrame*) -- input dataframe.

      * **cols** (*list*) -- columns.

   Returns:
      output series.

   Return type:
      ds (Series)

roux.lib.df.agg_by_order(x, order)

   Get first item in the order.

   Parameters:
      * **x** (*list*) -- list.

      * **order** (*list*) -- desired order of the items.

   Returns:
      first item.

   Return type:
      k

   -[ Notes ]-

   Used for sorting strings. e.g. *damaging > other non-conserving >
   other conserving*

roux.lib.df.agg_by_order_counts(x, order)

   Get the aggregated counts by order*.

   Parameters:
      * **x** (*list*) -- list.

      * **order** (*list*) -- desired order of the items.

   Returns:
      output dataframe.

   Return type:
      df (DataFrame)

   -[ Examples ]-

   df=pd.DataFrame({'a1':['a','b','c','a','b','c','d'],
   'b1':['a1','a1','a1','b1','b1','b1','b1'],})
   df.groupby('b1').apply(lambda df : agg_by_order_counts(x=df['a1'],

      order=['b','c','a'], ))

roux.lib.df.assert_dense(df01, subset=None, duplicates=True, na=True, message=None)

   Alias of *validate_dense*.

   -[ Notes ]-

   to be deprecated in future releases.

roux.lib.df.assert_no_dups(df, subset=None)

   Assert that no duplicates

roux.lib.df.assert_no_na(df, subset=None)

   Assert that no missing values in columns.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **subset** (*list*) -- list of columns.

      * **perc** (*bool*) -- output percentages.

   Returns:
      output stats.

   Return type:
      ds (Series)

roux.lib.df.check_duplicated(df, subset=None, perc=False)

   Check duplicates (alias of *check_dups*)

roux.lib.df.check_dups(df, subset=None, perc=False)

   Check duplicates.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **subset** (*list*) -- list of columns.

      * **perc** (*bool*) -- output percentages.

   Returns:
      output stats.

   Return type:
      ds (Series)

roux.lib.df.check_inflation(df1, subset=None)

   Occurances of values in columns.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **subset** (*list*) -- list of columns.

   Returns:
      output stats.

   Return type:
      ds (Series)

roux.lib.df.check_intersections(df, colindex=None, colgroupby=None, plot=False, **kws_plot)

   Check intersections. Linear dataframe to is converted to a binary
   map and then to a series using *groupby*.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **colindex** (*str*) -- name of the index column.

      * **colgroupby** (*str*) -- name of the groupby column.

      * **plot** (*bool*) -- plot or not.

   Returns:
      output Series.

   Return type:
      ds1 (Series)

   Keyword Arguments:
      **kws_plot** (*dict*) -- parameters provided to the plotting
      function.

roux.lib.df.check_mappings(df, subset=None, out='full')

   Mapping between items in two columns.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **subset** (*list*) -- list of columns.

      * **out** (*str*) -- format of the output.

   Returns:
      output stats.

   Return type:
      ds (Series)

roux.lib.df.check_na(df, subset=None, perc=False)

   Number/percentage of missing values in columns.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **subset** (*list*) -- list of columns.

      * **perc** (*bool*) -- output percentages.

   Returns:
      output stats.

   Return type:
      ds (Series)

roux.lib.df.check_nunique(df, subset=None, perc=False)

   Number/percentage of unique values in columns.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **subset** (*list*) -- list of columns.

      * **perc** (*bool*) -- output percentages.

   Returns:
      output stats.

   Return type:
      ds (Series)

roux.lib.df.classify_mappings(df1: pandas.core.frame.DataFrame, col1: str, col2: str, clean: bool = False) -> pandas.core.frame.DataFrame

   Classify mappings between items in two columns.

   Parameters:
      * **df1** (*DataFrame*) -- input dataframe.

      * **col1** (*str*) -- column #1.

      * **col2** (*str*) -- column #2.

      * **clean** (*str*) -- drop columns with the counts.

   Returns:
      output.

   Return type:
      (pd.DataFrame)

roux.lib.df.clean(df, cols=[], drop_constants=False, drop_unnamed=True, verb=True)

   Deletes potentially temporary columns.

   Steps:
      1. Strip flanking white-spaces.

      2. Lower-case letters.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **drop_constants** (*bool*) -- whether to delete the columns
        with a single unique value.

      * **drop_unnamed** (*bool*) -- whether to delete the columns
        with 'Unnamed' prefix.

      * **verb** (*bool*) -- verbose.

   Returns:
      output dataframe.

   Return type:
      df (DataFrame)

roux.lib.df.clean_columns(df)

   Standardise columns.

   Steps:
      1. Strip flanking white-spaces.

      2. Lower-case letters.

   Parameters:
      **df** (*DataFrame*) -- input dataframe.

   Returns:
      output dataframe.

   Return type:
      df (DataFrame)

roux.lib.df.clean_compress(df, kws_compress={}, **kws_clean)

   *clean* and *compress* the dataframe.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **kws_compress** (*int*) -- keyword arguments for the
        *compress* function.

      * **test** (*bool*) -- verbose.

   Keyword Arguments:
      **kws_clean** (*dict*) -- parameters provided to *clean*
      function.

   Returns:
      output dataframe.

   Return type:
      df1 (DataFrame)

   See also: *clean* *compress*

roux.lib.df.coltuples2str(cols, sep=' ')

   Convert list of tuples (e.g. MultiIndex) to list of strings

   Parameters:
      * **cols** (*list*) -- list of tuples.

      * **sep** (*str*) -- separator within the joined tuples (' ').

   Returns:
      list of strings.

   Return type:
      cols_str (list)

roux.lib.df.compress(df1, coff_categories=20, test=False)

   Compress the dataframe by converting columns containing
   strings/objects to categorical.

   Parameters:
      * **df1** (*DataFrame*) -- input dataframe.

      * **coff_categories** (*int*) -- if the number of unique values
        are less than cutoff the it will be converted to categories.

      * **test** (*bool*) -- verbose.

   Returns:
      output dataframe.

   Return type:
      df1 (DataFrame)

roux.lib.df.delunnamedcol(df)

   Deletes the columns with "Unnamed" prefix.

   Parameters:
      **df** (*DataFrame*) -- input dataframe.

   Returns:
      output dataframe.

   Return type:
      df (DataFrame)

roux.lib.df.dict2df(d, colkey='key', colvalue='value')

   Dictionary to DataFrame.

   Parameters:
      * **d** (*dict*) -- dictionary.

      * **colkey** (*str*) -- name of column containing the keys.

      * **colvalue** (*str*) -- name of column containing the values.

   Returns:
      output dataframe.

   Return type:
      df (DataFrame)

roux.lib.df.drop_constants(df)

   Deletes columns with a single unique value.

   Parameters:
      **df** (*DataFrame*) -- input dataframe.

   Returns:
      output dataframe.

   Return type:
      df (DataFrame)

roux.lib.df.drop_inflates(df1, col, cols_index, test=False)

   Deletes columns with high number of duplicates.

   Parameters:
      * **df1** (*DataFrame*) -- input dataframe.

      * **col** (*str*) -- column with values.

      * **cols_index** (*list*) -- index columns.

      * **test** (*bool*) -- verbose.

   Returns:
      output dataframe.

   Return type:
      df1 (DataFrame)

   -[ Notes ]-

   Under development.

roux.lib.df.drop_levelcol(df)

   Deletes the potentially temporary columns names with "level"
   prefix.

   Parameters:
      **df** (*DataFrame*) -- input dataframe.

   Returns:
      output dataframe.

   Return type:
      df (DataFrame)

roux.lib.df.drop_unnamedcol(df)

   Deletes the columns with "Unnamed" prefix.

   Parameters:
      **df** (*DataFrame*) -- input dataframe.

   Returns:
      output dataframe.

   Return type:
      df (DataFrame)

roux.lib.df.dropby_patterns(df1, l1, test=False)

   Deletes columns containing substrings i.e. patterns.

   Parameters:
      * **df1** (*DataFrame*) -- input dataframe.

      * **l1** (*list*) -- list of substrings.

      * **test** (*bool*) -- verbose.

   Returns:
      output dataframe.

   Return type:
      df1 (DataFrame)

roux.lib.df.filter_rows(df, d, sign='==', logic='and', drop_constants=False, test=False, verb=True)

   Filter rows using a dictionary.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **d** (*dict*) -- dictionary.

      * **sign** (*str*) -- condition within mappings ('==').

      * **logic** (*str*) -- condition between mappings ('and').

      * **drop_constants** (*bool*) -- to drop the columns with single
        unique value (False).

      * **test** (*bool*) -- testing (False).

      * **verb** (*bool*) -- more verbose (True).

   Returns:
      output dataframe.

   Return type:
      df (DataFrame)

roux.lib.df.flatten_columns(df, **kws)

   Multi-index columns to single-level.

   Parameters:
      **df** (*DataFrame*) -- input dataframe.

   Returns:
      output dataframe.

   Return type:
      df (DataFrame)

   Keyword Arguments:
      **kws** (*dict*) -- parameters provided to *coltuples2str*
      function.

roux.lib.df.get_alt_id(s1='A--B', s2='A', sep='--')

   Get alternate/partner id from a paired id.

   Parameters:
      * **s1** (*str*) -- joined id.

      * **s2** (*str*) -- query id.

   Returns:
      partner id.

   Return type:
      s (str)

roux.lib.df.get_bools(df, cols, drop=False)

   Columns to bools. One-hot-encoder (*get_dummies*).

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **cols** (*list*) -- columns to encode.

      * **drop** (*bool*) -- drop the *cols* (False).

   Returns:
      output dataframe.

   Return type:
      df (DataFrame)

roux.lib.df.get_chunks(df1, colindex, colvalue, bins=None, value='right')

   Get chunks of a dataframe.

   Parameters:
      * **df1** (*DataFrame*) -- input dataframe.

      * **colindex** (*str*) -- name of the index column.

      * **colvalue** (*str*) -- name of the column containing values
        [0-100]

      * **bins** (*int*) -- number of bins.

      * **value** (*str*) -- value to use as the name of the chunk
        ('right').

   Returns:
      output series.

   Return type:
      ds (Series)

roux.lib.df.get_constants(df1)

   Get the columns with a single unique value.

   Parameters:
      **df1** (*DataFrame*) -- input dataframe.

   Returns:
      list of columns.

   Return type:
      columns (list)

roux.lib.df.get_group(groups, i=None, verbose=True)

   Get a dataframe for a group out of the *groupby* object.

   Parameters:
      * **groups** (*object*) -- groupby object.

      * **i** (*int*) -- index of the group (None).

      * **verbose** (*bool*) -- verbose (True).

   Returns:
      output dataframe.

   Return type:
      df (DataFrame)

   -[ Notes ]-

   Useful for testing *groupby*.

roux.lib.df.get_groupby_columns(df_)

   Get the columns supplied to *groupby*.

   Parameters:
      **df** (*DataFrame*) -- input dataframe.

   Returns:
      list of columns.

   Return type:
      columns (list)

roux.lib.df.get_mappings(df1, subset=None, keep='1:1', clean=False, cols=None)

   Classify the mapapping between items in two columns.

   Parameters:
      * **df1** (*DataFrame*) -- input dataframe.

      * **subset** (*list*) -- list of columns.

      * **keep** (*str*) -- type of mapping (1:1|1:m|m:1).

      * **clean** (*bool*) -- whether remove temporary columns.

      * **cols** (*list*) -- alias of *subset*.

   Returns:
      output dataframe.

   Return type:
      df (DataFrame)

roux.lib.df.get_name(df1, cols=None, coff=2, out=None)

   Gets the name of the dataframe.

   Especially useful within *groupby`+`pandarellel* context.

   Parameters:
      * **df1** (*DataFrame*) -- input dataframe.

      * **cols** (*list*) -- list groupby columns.

      * **coff** (*int*) -- cutoff of unique values to infer the name.

      * **out** (*str*) -- format of the output (list|not).

   Returns:
      name of the dataframe.

   Return type:
      name (tuple|str|list)

roux.lib.df.get_totals(ds1)

   Get totals from the output of *check_intersections*.

   Parameters:
      **ds1** (*Series*) -- input Series.

   Returns:
      output dictionary.

   Return type:
      d (dict)

roux.lib.df.groupby_filter_fast(df1, col, fun, how, coff)

   Groupby and filter fast.

   Parameters:
      * **df1** (*DataFrame*) -- input dataframe.

      * **col** (*str*) -- column name.

      * **fun** (*object*) -- function to filter with.

      * **how** (*str*) -- greater or less than *coff* (>|<).

      * **coff** (*float*) -- cut-off.

   Returns:
      output dataframe.

   Return type:
      df1 (DataFrame)

roux.lib.df.groupby_sort_values(df, col_groupby, col_sortby, subset=None, col_subset=None, func='mean', ascending=True)

   Sort groups.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **col_groupby** (*str**|**list*) -- column/s to groupby with.

      * **col_sortby** (*str**|**list*) -- column/s to sort values
        with.

      * **subset** (*list*) -- columns (None).

      * **col_subset** (*str*) -- column containing the subset (None).

      * **func** (*str*) -- aggregate function, provided to numpy
        ('mean').

      * **ascending** (*bool*) -- sort values ascending (True).

   Returns:
      output dataframe.

   Return type:
      df (DataFrame)

class roux.lib.df.log(pandas_obj)

   Bases: "object"

   Report (log) the changes in the shapes of the dataframe before and
   after an operation/s.

   clean(**kws)

   drop(**kws)

   drop_duplicates(**kws)

   dropna(**kws)

   explode(**kws)

   filter_(**kws)

   filter_rows(**kws)

   groupby(**kws)

   join(**kws)

   melt(**kws)

   melt_paired(**kws)

   merge(**kws)

   pivot(**kws)

   pivot_table(**kws)

   stack(**kws)

   unstack(**kws)

roux.lib.df.log_apply(df, fun, validate_equal_length=False, validate_equal_width=False, validate_equal_shape=False, validate_no_decrease_length=False, validate_no_decrease_width=False, validate_no_increase_length=False, validate_no_increase_width=False, *args, **kwargs)

   Report (log) the changes in the shapes of the dataframe before and
   after an operation/s.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **fun** (*object*) -- function to apply on the dataframe.

      * **validate_equal_length** (*bool*) -- Validate that the number
        of rows i.e. length of the dataframe remains the same before
        and after the operation.

      * **validate_equal_width** (*bool*) -- Validate that the number
        of columns i.e. width of the dataframe remains the same before
        and after the operation.

      * **validate_equal_shape** (*bool*) -- Validate that the number
        of rows and columns i.e. shape of the dataframe remains the
        same before and after the operation.

   Keyword parameters:
      args (tuple): provided to *fun*. kwargs (dict): provided to
      *fun*.

   Returns:
      output dataframe.

   Return type:
      df (DataFrame)

roux.lib.df.log_shape_change(d1, fun='')

   Report the changes in the shapes of a DataFrame.

   Parameters:
      * **d1** (*dic*) -- dictionary containing the shapes.

      * **fun** (*str*) -- name of the function.

roux.lib.df.lower_columns(df)

   Column names of the dataframe to lower-case letters.

   Parameters:
      **df** (*DataFrame*) -- input dataframe.

   Returns:
      output dataframe.

   Return type:
      df (DataFrame)

roux.lib.df.make_ids(df, cols, ids_have_equal_length, sep='--', sort=False)

   Make ids by joining string ids in more than one columns.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **cols** (*list*) -- columns.

      * **ids_have_equal_length** (*bool*) -- ids have equal length,
        if True faster processing.

      * **sep** (*str*) -- separator between the ids ('--').

      * **sort** (*bool*) -- sort the ids before joining (False).

   Returns:
      output series.

   Return type:
      ds (Series)

roux.lib.df.make_ids_sorted(df, cols, ids_have_equal_length, sep='--')

   Make sorted ids by joining string ids in more than one columns.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **cols** (*list*) -- columns.

      * **ids_have_equal_length** (*bool*) -- ids have equal length,
        if True faster processing.

      * **sep** (*str*) -- separator between the ids ('--').

   Returns:
      output series.

   Return type:
      ds (Series)

roux.lib.df.melt_paired(df, cols_index=None, suffixes=None, cols_value=None)

   Melt a paired dataframe.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **cols_index** (*list*) -- paired index columns (None).

      * **suffixes** (*list*) -- paired suffixes (None).

      * **cols_value** (*list*) -- names of the columns containing the
        values (None).

   -[ Notes ]-

   Partial melt melts selected columns *cols_value*.

   -[ Examples ]-

   Paired parameters:
      cols_value=['value1','value2'], suffixes=['gene1','gene2'],

roux.lib.df.renameby_replace(df, replaces, ignore=True, **kws)

   Rename columns by replacing sub-strings.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **replaces** (*dict**|**list*) -- from->to format or list
        containing substrings to remove.

      * **ignore** (*bool*) -- if True, not validate the successful
        replacements.

   Returns:
      output dataframe.

   Return type:
      df (DataFrame)

   Keyword Arguments:
      **kws** (*dict*) -- parameters provided to *replacemany*
      function.

roux.lib.df.sort_columns_by_values(df, cols_sortby=['mutation gene1', 'mutation gene2'], suffixes=['gene1', 'gene2'], clean=False)

   Sort the values in columns in ascending order.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **cols_sortby** (*list*) -- (['mutation gene1','mutation
        gene2'])

      * **suffixes** (*list*) -- suffixes, without no spaces.
        (['gene1','gene2'])

   Returns:
      output dataframe.

   Return type:
      df (DataFrame)

   -[ Notes ]-

   In the output dataframe, *sorted* means values are sorted because
   gene1>gene2.

roux.lib.df.sort_values_groupby(df, col_groupby, col_sortby, subset=None, col_subset=None, func='mean', ascending=True)

   Sort groups.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **col_groupby** (*str**|**list*) -- column/s to groupby with.

      * **col_sortby** (*str**|**list*) -- column/s to sort values
        with.

      * **subset** (*list*) -- columns (None).

      * **col_subset** (*str*) -- column containing the subset (None).

      * **func** (*str*) -- aggregate function, provided to numpy
        ('mean').

      * **ascending** (*bool*) -- sort values ascending (True).

   Returns:
      output dataframe.

   Return type:
      df (DataFrame)

roux.lib.df.sort_valuesby_list(df1, by, cats, **kws)

   Sort dataframe by custom order of items in a column.

   Parameters:
      * **df1** (*DataFrame*) -- input dataframe.

      * **by** (*str*) -- column.

      * **cats** (*list*) -- ordered list of items.

   Keyword parameters:
      kws (dict): parameters provided to *sort_values*.

   Returns:
      output dataframe.

   Return type:
      df (DataFrame)

roux.lib.df.split_ids(df1, col, sep='--', prefix=None)

   Split joined ids to individual ones.

   Parameters:
      * **df1** (*DataFrame*) -- input dataframe.

      * **col** (*str*) -- column containing the joined ids.

      * **sep** (*str*) -- separator within the joined ids ('--').

      * **prefix** (*str*) -- prefix of the individual ids (None).

   Returns:
      output dataframe.

   Return type:
      df1 (DataFrame)

roux.lib.df.swap_paired_cols(df_, suffixes=['gene1', 'gene2'])

   Swap suffixes of paired columns.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **suffixes** (*list*) -- suffixes.

   Returns:
      output dataframe.

   Return type:
      df (DataFrame)

roux.lib.df.to_boolean(df1)

   Boolean from ranges.

   Parameters:
      **df1** (*DataFrame*) -- input dataframe.

   Returns:
      output series.

   Return type:
      ds (Series)

roux.lib.df.to_cat(ds1, cats, ordered=True)

   To series containing categories.

   Parameters:
      * **ds1** (*Series*) -- input series.

      * **cats** (*list*) -- categories.

      * **ordered** (*bool*) -- if the categories are ordered (True).

   Returns:
      output series.

   Return type:
      ds1 (Series)

roux.lib.df.to_map_binary(df, colgroupby=None, colvalue=None)

   Convert linear mappings to a binary map

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **colgroupby** (*str*) -- name of the column for groupby.

      * **colvalue** (*str*) -- name of the column containing values.

   Returns:
      output dataframe.

   Return type:
      df1 (DataFrame)

roux.lib.df.to_multiindex_columns(df, suffixes, test=False)

   Single level columns to multiindex.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **suffixes** (*list*) -- list of suffixes.

      * **test** (*bool*) -- verbose (False).

   Returns:
      output dataframe.

   Return type:
      df (DataFrame)

roux.lib.df.to_ranges(df1, colindex, colbool, sort=True)

   Ranges from boolean columns.

   Parameters:
      * **df1** (*DataFrame*) -- input dataframe.

      * **colindex** (*str*) -- column containing index items.

      * **colbool** (*str*) -- column containing boolean values.

      * **sort** (*bool*) -- sort the dataframe (True).

   Returns:
      output dataframe.

   Return type:
      df1 (DataFrame)

roux.lib.df.validate_1_1_mappings(df, subset=None)

   Validate that the papping between items in two columns is 1:1.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **subset** (*list*) -- list of columns.

      * **out** (*str*) -- format of the output.

roux.lib.df.validate_dense(df01, subset=None, duplicates=True, na=True, message=None)

   Validate no missing values and no duplicates in the dataframe.

   Parameters:
      * **df01** (*DataFrame*) -- input dataframe.

      * **subset** (*list*) -- list of columns.

      * **duplicates** (*bool*) -- whether to check duplicates.

      * **na** (*bool*) -- whether to check na.

      * **message** (*str*) -- error message

roux.lib.df.validate_no_duplicates(df, subset=None)

   Validate that no duplicates (alias of *validate_no_dups*)

roux.lib.df.validate_no_dups(df, subset=None)

   Validate that no duplicates.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **subset** (*list*) -- list of columns.

roux.lib.df.validate_no_na(df, subset=None)

   Validate no missing values in columns.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **subset** (*list*) -- list of columns.

      * **perc** (*bool*) -- output percentages.

   Returns:
      output stats.

   Return type:
      ds (Series)


roux.lib.dfs module
===================

For processing multiple pandas DataFrames/Series

roux.lib.dfs.compare_rows(df1, df2, test=False, **kws)

roux.lib.dfs.filter_dfs(dfs, cols, how='inner')

   Filter dataframes based items in the common columns.

   Parameters:
      * **dfs** (*list*) -- list of dataframes.

      * **cols** (*list*) -- list of columns.

      * **how** (*str*) -- how to filter ('inner')

   Returns
      dfs (list): list of dataframes.

roux.lib.dfs.merge_dfs(dfs, **kws)

   Merge dataframes from left to right.

   Parameters:
      **dfs** (*list*) -- list of dataframes.

   Keyword Parameters:
      kws (dict): parameters provided to *merge*.

   Returns:
      output dataframe.

   Return type:
      df (DataFrame)

   -[ Notes ]-

   For example, reduce(lambda x, y: x.merge(y), [1, 2, 3, 4, 5])
   merges ((((1.merge(2)).merge(3)).merge(4)).merge(5)).

roux.lib.dfs.merge_paired(df1, df2, left_ons, right_on, common=[], right_ons_common=[], how='inner', validates=['1:1', '1:1'], suffixes=None, test=False, verb=True, **kws)

   Merge uppaired dataframes to a paired dataframe.

   Parameters:
      * **df1** (*DataFrame*) -- paired dataframe.

      * **df2** (*DataFrame*) -- unpaired dataframe.

      * **left_ons** (*list*) -- columns of the *df1* (suffixed).

      * **right_on** (*str**|**list*) -- column/s of the *df2* (to be
        suffixed).

      * **common** (*str**|**list*) -- common column/s between *df1*
        and *df2* (not suffixed).

      * **right_ons_common** (*str**|**list*) -- common column/s
        between *df2* to be used for merging (not to be suffixed).

      * **how** (*str*) -- method of merging ('inner').

      * **validates** (*list*) -- validate mappings for the 1st
        mapping between *df1* and *df2* and 2nd one between *df1+df2*
        and *df2* (['1:1','1:1']).

      * **suffixes** (*list*) -- suffixes to be used (None).

      * **test** (*bool*) -- testing (False).

      * **verb** (*bool*) -- verbose (True).

   Keyword Parameters:
      kws (dict): parameters provided to *merge*.

   Returns:
      output dataframe.

   Return type:
      df (DataFrame)

   -[ Examples ]-

   Parameters:
      how='inner', left_ons=['gene id gene1','gene id gene2'], #
      suffixed common='sample id', # not suffixed right_on='gene id',
      # to be suffixed right_ons_common=[], # not to be suffixed


roux.lib.dict module
====================

Dictionary processing

roux.lib.dict.flip_dict(d)

   switch values with keys and vice versa.

   Parameters:
      **d** (*dict*) -- input dictionary.

   Returns:
      output dictionary.

   Return type:
      d (dict)

roux.lib.dict.head_dict(d, lines=5)

roux.lib.dict.is_dict(p)

roux.lib.dict.merge_dict_values(l, test=False)

   Merge dictionary values.

   Parameters:
      * **l** (*list*) -- list containing the dictionaries.

      * **test** (*bool*) -- verbose.

   Returns:
      output dictionary.

   Return type:
      d (dict)

roux.lib.dict.merge_dicts(l)

   Merge dictionaries.

   Parameters:
      **l** (*list*) -- list containing the dictionaries.

   Returns:
      output dictionary.

   Return type:
      d (dict)

roux.lib.dict.read_dict(p, fmt='', **kws)

   Read dictionary file.

   Parameters:
      * **p** (*str*) -- path.

      * **fmt** (*str*) -- format of the file.

   Keyword Arguments:
      **kws** (*d*) -- parameters provided to reader function.

   Returns:
      output dictionary.

   Return type:
      d (dict)

roux.lib.dict.read_json(path_to_file, encoding=None)

   Read *.json* file.

   Parameters:
      **p** (*str*) -- path.

   Returns:
      output dictionary.

   Return type:
      d (dict)

roux.lib.dict.read_pickle(p)

   Read *.pickle* file.

   Parameters:
      **p** (*str*) -- path.

   Returns:
      output dictionary.

   Return type:
      d (dict)

roux.lib.dict.read_yaml(p)

   Read *.yaml* file.

   Parameters:
      **p** (*str*) -- path.

   Returns:
      output dictionary.

   Return type:
      d (dict)

roux.lib.dict.sort_dict(d1, by=1, ascending=True)

   Sort dictionary by values.

   Parameters:
      * **d1** (*dict*) -- input dictionary.

      * **by** (*int*) -- index of the value among the values.

      * **ascending** (*bool*) -- ascending order.

   Returns:
      output dictionary.

   Return type:
      d1 (dict)

roux.lib.dict.to_dict(d, p, **kws)

   Save dictionary file.

   Parameters:
      * **d** (*dict*) -- input dictionary.

      * **p** (*str*) -- path.

   Keyword Arguments:
      **kws** (*d*) -- parameters provided to export function.

   Returns:
      path.

   Return type:
      p (str)

roux.lib.dict.to_json(data, p)

   Save *.json* file.

   Parameters:
      * **d** (*dict*) -- input dictionary.

      * **p** (*str*) -- path.

   Returns:
      path.

   Return type:
      p (str)

roux.lib.dict.to_yaml(d, p, **kws)

   Save *.yaml* file.

   Parameters:
      * **d** (*dict*) -- input dictionary.

      * **p** (*str*) -- path.

   Keyword Arguments:
      **kws** (*d*) -- parameters provided to *yaml.safe_dump*.

   Returns:
      path.

   Return type:
      p (str)


roux.lib.google module
======================

roux.lib.google.download_drawings(folderid, outd, service=None, test=False)

   Download specific files: drawings

   TODOs: 1. use download_file

roux.lib.google.download_file(p=None, file_id=None, service=None, outd=None, outp=None, convert=False, force=False, test=False)

   Downloads a specified file.

   Parameters:
      * **service** -- google service object

      * **file_id** -- file id as on google drive

      * **filetypes** -- specify file type

      * **outp** -- path to the ouput file

      * **test** -- True if verbose else False

   Ref: https://developers.google.com/drive/api/v3/ref-export-formats

roux.lib.google.get_comments(fileid, fields='comments/quotedFileContent/value,comments/content,comments/id', service=None)

   Get comments.

      fields: comments/
         kind: id: createdTime: modifiedTime: author:

            kind: displayName: photoLink: me:

               True

         htmlContent: content: deleted: quotedFileContent:

            mimeType: value:

         anchor: replies:

            []

roux.lib.google.get_file_id(p)

roux.lib.google.get_metadata_of_paper(file_id, service_drive, service_search, metadata=None, force=False, test=False)

   Get the metadata of a pdf document.

roux.lib.google.get_search_strings(text, num=5, test=False)

   Google search.

   Parameters:
      * **text** -- string

      * **num** -- number of results

      * **test** -- True if verbose else False

   ... :return lines: list

roux.lib.google.get_service(service_name='drive', access_limit=True, client_config=None)

   Creates a google service object.

   Parameters:
      * **service_name** -- name of the service e.g. drive

      * **access_limit** -- True is access limited else False

      * **client_config** -- custom client config

   ... :return: google service object

   Ref: https://developers.google.com/drive/api/v3/about-auth

roux.lib.google.get_service_drive(service_name='drive', access_limit=True, client_config=None)

   Creates a google service object.

   Parameters:
      * **service_name** -- name of the service e.g. drive

      * **access_limit** -- True is access limited else False

      * **client_config** -- custom client config

   ... :return: google service object

   Ref: https://developers.google.com/drive/api/v3/about-auth

roux.lib.google.list_files_in_folder(service, folderid, filetype=None, fileext=None, test=False)

   Lists files in a google drive folder.

   Parameters:
      * **service** -- service object e.g. drive

      * **folderid** -- folder id from google drive

      * **filetype** -- specify file type

      * **fileext** -- specify file extension

      * **test** -- True if verbose else False

   ... :return: list of files in the folder

roux.lib.google.search(query, results=1, service=None, **kws_search)

   Google search.

   Parameters:
      **query** -- exact terms

   ... :return: dict

roux.lib.google.share(drive_service, content_id, share=False, unshare=False, user_permission=None, permissionId='anyoneWithLink')

   Params user_permission:
   user_permission = {
      'type': 'anyone', 'role': 'reader', 'email':'@'

   } Ref: https://developers.google.com/drive/api/v3/manage-sharing

class roux.lib.google.slides

   Bases: "object"

   create_image(presentation_id, page_id, image_id)

      image less than 1.5 Mb

   get_page_ids(presentation_id)

roux.lib.google.upload_file(service, filep, folder_id, test=False)

   Uploads a local file onto google drive.

   Parameters:
      * **service** -- google service object

      * **filep** -- path of the file

      * **folder_id** -- id of the folder on google drive where the
        file will be uploaded

      * **test** -- True is verbose else False

   ... :return: id of the uploaded file

roux.lib.google.upload_files(service, ps, folder_id, **kws)


roux.lib.io module
==================

io_df -> io_dfs -> io_files

roux.lib.io.apply_on_paths(ps, func, replaces_outp=None, replaces_index=None, drop_index=True, colindex='path', filter_rows=None, fast=False, progress_bar=True, params={}, dbug=False, test1=False, verbose=True, kws_read_table={}, **kws)

   Apply a function on list of files.

   Parameters:
      * **ps** (*str**|**list*) -- paths or string to infer paths
        using *read_ps*.

      * **func** (*function*) -- function to be applied on each of the
        paths.

      * **replaces_outp** (*dict**|**function*) -- infer the output
        path (*outp*) by replacing substrings in the input paths
        (*p*).

      * **filter_rows** (*dict*) -- filter the rows based on dict,
        using *rd.filter_rows*.

      * **fast** (*bool*) -- parallel processing (default:False).

      * **progress_bar** (*bool*) -- show progress bar(default:True).

      * **params** (*dict*) -- parameters provided to the
        *pd.read_csv* function.

      * **dbug** (*bool*) -- debug mode on (default:False).

      * **test1** (*bool*) -- test on one path (default:False).

      * **kws_read_table** (*dict*) -- parameters provided to the
        *read_table* function (default:{}).

      * **replaces_index** (*object**|**dict**|**list**|**str*) -- for
        example, 'basenamenoext' if path to basename.

      * **drop_index** (*bool*) -- whether to drop the index column
        e.g. *path* (default: True).

      * **colindex** (*str*) -- the name of the column containing the
        paths (default: 'path')

   Keyword parameters:
      kws (dict): parameters provided to the function.

   -[ Example ]-

   1. Function:
         def apply_(p,outd='data/data_analysed',force=False):
            outp=f"{outd}/{basenamenoext(p)}.pqt' if exists(outp) and
            not force:

               return

            df01=read_table(p)

         apply_on_paths( ps=glob("data/data_analysed/>>*<<"),
         func=apply_, outd="data/data_analysed/", force=True,
         fast=False, read_path=True, )

roux.lib.io.backup(p, outd, versioned=False, suffix='', zipped=False, test=True, no_test=False)

   Backup a directory

   Steps:
      * create version dir in outd

      * move ps to version (time) dir with common parents till the
        level of the version dir

      * zip or not

   Parameters:
      * **p** (*str*) -- input path.

      * **outd** (*str*) -- output directory path.

      * **versioned** (*bool*) -- custom version for the backup
        (False).

      * **suffix** (*str*) -- custom suffix for the backup ('').

      * **zipped** (*bool*) -- whether to zip the backup (False).

      * **test** (*bool*) -- testing (True).

      * **no_test** (*bool*) -- no testing (False).

roux.lib.io.check_chunks(outd, col, plot=True)

   Create chunks of the tables.

   Parameters:
      * **outd** (*str*) -- output directory.

      * **col** (*str*) -- the column with values that are used for
        getting the chunks.

      * **plot** (*bool*) -- plot the chunk sizes (default:True).

   Returns:
      output dataframe.

   Return type:
      df3 (DataFrame)

roux.lib.io.download(url, path=None, outd='data/database', force=False, verbose=True)

   Download a file.

   Parameters:
      * **url** (*str*) -- URL.

      * **path** (*str*) -- custom output path (None)

      * **outd** (*str*) -- output directory ('data/database').

      * **force** (*bool*) -- overwrite output (False).

      * **verbose** (*bool*) -- verbose (True).

   Returns:
      output path (None)

   Return type:
      path (str)

roux.lib.io.get_encoding(p)

   Get encoding of a file.

   Parameters:
      **p** (*str*) -- file path

   Returns:
      encoding.

   Return type:
      s (string)

roux.lib.io.get_logp(ps)

   Infer the path of the log file.

   Parameters:
      **ps** (*list*) -- list of paths.

   Returns:
      path of the output file.

   Return type:
      p (str)

roux.lib.io.get_path(p)

   Preprocess the path.

   Parameters:
      **p** (*str*) -- path.

   Returns:
      processed path.

   Return type:
      p (str)

roux.lib.io.get_version(suffix='')

   Get the time-based version string.

   Parameters:
      **suffix** (*string*) -- suffix.

   Returns:
      version.

   Return type:
      version (string)

roux.lib.io.post_read_table(df1, clean, tables, verbose=True, **kws_clean)

   Post-reading a table.

   Parameters:
      * **df1** (*DataFrame*) -- input dataframe.

      * **clean** (*bool*) -- whether to apply *clean* function.

      * **(****)** (*tables*) --

      * **verbose** (*bool*) -- verbose.

   Keyword parameters:
      kws_clean (dict): paramters provided to the *clean* function.

   Returns:
      output dataframe.

   Return type:
      df (DataFrame)

roux.lib.io.pqt2tsv(p)

   Convert Apache parquet file to tab-separated.

   Parameters:
      **p** (*str*) -- path of the input.

   Returns:
      path of the output.

   Return type:
      p (str)

roux.lib.io.read_excel(p, sheet_name=None, to_dict=False, kws_cloud={}, **kws)

   Read excel file

   Parameters:
      * **p** (*str*) -- path of the file.

      * **sheet_name** (*str**|**None*) -- read 1st sheet if None
        (default:None)

      * **to_dict** (*bool*) -- return *dict* (default:False)

      * **kws_cloud** (*dict*) -- parameters provided to read the file
        from the google drive (default:{})

   Keyword parameters:
      kws: parameters provided to the excel reader.

roux.lib.io.read_ps(ps, test=True)

   Read a list of paths.

   Parameters:
      * **ps** (*list**|**str*) -- list of paths or a string with
        wildcard/s.

      * **test** (*bool*) -- testing.

   Returns:
      list of paths.

   Return type:
      ps (list)

roux.lib.io.read_table(p, ext=None, clean=True, filterby_time=None, check_paths=True, test=False, params={}, kws_clean={}, kws_cloud={}, tables=1, verbose=True, **kws_read_tables)

      Table/s reader.

      Parameters:
         p (str): path of the file. It could be an input for
         *read_ps*, which would include strings with wildcards, list
         etc. ext (str): extension of the file (default: None meaning
         infered from the path). clean=(default:True).
         filterby_time=None). check_paths (bool): read files in the
         path column (default:True). test (bool): testing
         (default:False). params: parameters provided to the
         'pd.read_csv' (default:{}). For example

            params['columns']: columns to read.

         kws_clean: parameters provided to 'rd.clean' (default:{}).
         kws_cloud: parameters for reading files from google-drive
         (default:{}). tables: how many tables to be read (default:1).
         verbose: verbose (default:True).

      Keyword parameters:
         kws_read_tables (dict): parameters provided to *read_tables*
         function. For example:
            replaces_index (object|dict|list|str): for example,
            'basenamenoext' if path to basename. drop_index (bool):
            whether to drop the index column e.g. *path* (default:
            True). colindex (str): the name of the column containing
            the paths (default: 'path')

      Returns:
         df (DataFrame): output dataframe.

      Examples:
         1. For reading specific columns only set
            *params=dict(columns=list)*.

         2. Reading a vcf file.
               p='>>*<<.vcf|vcf.gz' read_table(p,

                  params_read_csv=dict( #compression='gzip', sep='
                  ',comment='#',header=None, names=replacemany(get_he
                  ader(path,comment='#',lineno=-1),['#','

   '],'').split('  '))
      )

roux.lib.io.read_tables(ps, fast=False, filterby_time=None, drop_index=True, to_dict=False, params={}, tables=None, **kws_apply_on_paths)

   Read multiple tables.

   Parameters:
      * **ps** (*list*) -- list of paths.

      * **fast** (*bool*) -- parallel processing (default:False)

      * **filterby_time** (*str*) -- filter by time (default:None)

      * **drop_index** (*bool*) -- drop index (default:True)

      * **to_dict** (*bool*) -- output dictionary (default:False)

      * **params** (*dict*) -- parameters provided to the
        *pd.read_csv* function (default:{})

      * **tables** -- number of tables (default:None).

   Keyword parameters:
      kws_apply_on_paths (dict): parameters provided to
      *apply_on_paths*.

   Returns:
      output dataframe.

   Return type:
      df (DataFrame)

   TODOs:
      Parameter to report the creation dates of the newest and the
      oldest files.

roux.lib.io.read_url(url)

   Read text from an URL.

   Parameters:
      **url** (*str*) -- URL link.

   Returns:
      text content of the URL.

   Return type:
      s (string)

roux.lib.io.read_zip(p, file_open=None, fun_read=None)

   Read the contents of a zip file.

   Parameters:
      * **p** (*str*) -- path of the file.

      * **file_open** (*str*) -- path of file within the zip file to
        open.

      * **fun_read** (*object*) -- function to read the file.

roux.lib.io.to_excel(sheetname2df, outp, append=False, **kws)

   Save excel file.

   Parameters:
      * **sheetname2df** (*dict*) -- dictionary mapping the sheetname
        to the dataframe.

      * **outp** (*str*) -- output path.

      * **append** (*bool*) -- append the dataframes (default:False).

   Keyword parameters:
      kws: parameters provided to the excel writer.

roux.lib.io.to_excel_commented(p: str, d1: dict, outp: Optional[str] = None, author: str = 'Author')

   Add comments to the columns of excel file and save.

   Parameters:
      * **p** (*str*) -- input path of excel file.

      * **d1** (*dict*) -- map between column names and comment e.g.
        description of the column.

      * **outp** (*str*) -- output path of excel file. Defaults to
        None.

      * **author** (*str*) -- author of the comments. Defaults to
        'Author'.

   TODOs:
      1. Increase the limit on comments can be added to number of
         columns. Currently it is 26 i.e. upto Z1.

roux.lib.io.to_manytables(df, p, colgroupby, fmt='', ignore=False, **kws_get_chunks)

   Save many table.

   Parameters:
      * **df** (*DataFrame*) -- the input dataframe.

      * **p** (*str*) -- output path.

      * **colgroupby** (*str**|**list*) -- columns to groupby with to
        save the subsets of the data as separate files.

      * **fmt** (*str*) -- if '=' column names in the folder name e.g.
        col1=True.

      * **ignore** (*bool*) -- ignore the warnings (default:False).

   Keyword parameters:
      kws_get_chunks (dict): parameters provided to the *get_chunks*
      function.

   Returns:
      path of the output.

   Return type:
      p (str)

   TODOs:
      1. Change in default parameter: *fmt='='*.

roux.lib.io.to_outp(ps, outd=None, outp=None, suffix='')

   Infer output path based on the list of paths.

   Parameters:
      * **ps** (*list*) -- list of paths.

      * **outd** (*str*) -- path of the output directory.

      * **outp** (*str*) -- path of the output file.

      * **suffix** (*str*) -- suffix of the filename.

   Returns:
      path of the output file.

   Return type:
      outp (str)

roux.lib.io.to_table(df, p, colgroupby=None, test=False, **kws)

   Save table.

   Parameters:
      * **df** (*DataFrame*) -- the input dataframe.

      * **p** (*str*) -- output path.

      * **colgroupby** (*str**|**list*) -- columns to groupby with to
        save the subsets of the data as separate files.

      * **test** (*bool*) -- testing on (default:False).

   Keyword parameters:
      kws (dict): parameters provided to the *to_manytables* function.

   Returns:
      path of the output.

   Return type:
      p (str)

roux.lib.io.to_table_pqt(df, p, engine='fastparquet', compression='gzip', **kws_pqt)

roux.lib.io.to_zip(p, outp=None, fmt='zip')

   Compress a file/directory.

   Parameters:
      * **p** (*str*) -- path to the file/directory.

      * **outp** (*str*) -- path to the output compressed file.

      * **fmt** (*str*) -- format of the compressed file.

   Returns:
      path of the compressed file.

   Return type:
      outp (str)

roux.lib.io.tsv2pqt(p)

   Convert tab-separated file to Apache parquet.

   Parameters:
      **p** (*str*) -- path of the input.

   Returns:
      path of the output.

   Return type:
      p (str)

roux.lib.io.version(p, outd=None, **kws)

   Get the version of the file/directory.

   Parameters:
      * **p** (*str*) -- path.

      * **outd** (*str*) -- output directory.

   Keyword parameters:
      kws (dict): provided to *get_version*.

   Returns:
      version.

   Return type:
      version (string)


roux.lib.seq module
===================

roux.lib.seq.dedup_fasta(fap: str, faoutp=None) -> str

   Deduplicate fasta file.

   Parameters:
      * **fap** (*str*) -- path

      * **faoutp** (*_type_**, **optional*) -- output path. Defaults
        to None.

   Returns:
      output path.

   Return type:
      str

roux.lib.seq.fa2df(alignedfastap: str, ids2cols=False) -> pandas.core.frame.DataFrame

   _summary_

   Parameters:
      * **alignedfastap** (*str*) -- path.

      * **ids2cols** (*bool**, **optional*) -- ids of the sequences to
        columns. Defaults to False.

   Returns:
      output dataframe.

   Return type:
      DataFrame

roux.lib.seq.read_fasta(fap: str, key_type='id', duplicates=False) -> dict

   Read fasta

   Parameters:
      * **fap** (*str*) -- path

      * **key_type** (*str**, **optional*) -- key type. Defaults to
        'id'.

      * **duplicates** (*bool**, **optional*) -- duplicates present.
        Defaults to False.

   Returns:
      data.

   Return type:
      dict

   TODOs:
      1. Check for duplicate keys.

roux.lib.seq.reverse_complement(s)

   Reverse complement.

   Parameters:
      **s** (*str*) -- sequence

   Returns:
      reverse complemented sequence

   Return type:
      s (str)

roux.lib.seq.to_bed(df, col_genomeocoord)

   Genome co-ordinates to bed.

   Parameters:
      * **df** (*DataFrame*) -- input dataframe.

      * **col_genomeocoord** (*str*) -- column with the genome
        coordinates.

   Returns:
      output dataframe.

   Return type:
      DataFrame

roux.lib.seq.to_fasta(ids2seqs: dict, fastap: str) -> str

   Save fasta file.

   Parameters:
      * **ids2seqs** (*dict*) -- dictionary mapping the sequence name
        to the sequence.

      * **fastap** (*str*) -- path of the fasta file

   Returns:
      path of the fasta file

   Return type:
      fastap (str)

roux.lib.seq.to_genomeocoords(genomecoord: str) -> tuple

   String-formated genome co-ordinates to separated values.

   Parameters:
      **genomecoord** (*str*) --

   Raises:
      **ValueError** -- format of the genome co-ordinates.

   Returns:
      separated values i.e. chrom,start,end,strand

   Return type:
      tuple

roux.lib.seq.to_seq(s: str, prt=False) -> <module 'Bio.Seq' from '/home/rohan/anaconda3/lib/python3.8/site-packages/Bio/Seq.py'>

   String to Seq object.

   Parameters:
      * **s** (*str*) -- input string.

      * **prt** (*bool**, **optional*) -- format. Defaults to False.

   Returns:
      Seq object.

   Return type:
      Seq

roux.lib.seq.translate(dnaseq: str, fmtout=<class 'str'>, tax_id=None) -> str

   Translates a DNA sequence :param dnaseq: DNA sequence :type dnaseq:
   str :param fmtout: format of output sequence. Defaults to str.
   :type fmtout: _type_, optional :param tax_id: _description_.
   Defaults to None. :type tax_id: _type_, optional

   Returns:
      protein sequence.

   Return type:
      str


roux.lib.set module
===================

Sets.

roux.lib.set.bools2intervals(v)

   Convert bools to intervals.

   Parameters:
      **v** (*list*) -- list of bools.

   Returns:
      intervals.

   Return type:
      l (list)

roux.lib.set.dropna(x)

   Drop *np.nan* items from a list.

   Parameters:
      **x** (*list*) -- list.

   Returns:
      list.

   Return type:
      x (list)

roux.lib.set.flatten(l)

   List of lists to list.

   Parameters:
      **l** (*list*) -- input list.

   Returns:
      output list.

   Return type:
      l (list)

roux.lib.set.get_alt(l1, s)

   Get alternate item between two.

   Parameters:
      * **l1** (*list*) -- list.

      * **s** (*str*) -- item.

   Returns:
      alternate item.

   Return type:
      s (str)

roux.lib.set.get_windows(a, size=None, overlap=None, windows=None, overlap_fraction=None, stretch_last=False, out_ranges=True)

   Windows/segments from a range.

   Parameters:
      * **a** (*list*) -- range.

      * **size** (*int*) -- size of the windows.

      * **windows** (*int*) -- number of windows.

      * **overlap_fraction** (*float*) -- overlap fraction.

      * **overlap** (*int*) -- overlap length.

      * **stretch_last** (*bool*) -- stretch last window.

      * **out_ranges** (*bool*) -- whether to output ranges.

   Returns:
      output dataframe.

   Return type:
      df1 (DataFrame)

   -[ Notes ]-

   1. For development, use of *int* provides *np.floor*.

roux.lib.set.intersection(l)

   Intersections of lists.

   Parameters:
      **l** (*list*) -- list of lists.

   Returns:
      list.

   Return type:
      l (list)

roux.lib.set.intersections(dn2list, jaccard=False, count=True, fast=False, test=False)

   Get intersections between lists.

   Parameters:
      * **dn2list** (*dist*) -- dictionary mapping to lists.

      * **jaccard** (*bool*) -- return jaccard indices.

      * **count** (*bool*) -- return counts.

      * **fast** (*bool*) -- fast.

      * **test** (*bool*) -- verbose.

   Returns:
      output dataframe.

   Return type:
      df (DataFrame)

   TODOs:
      1. feed as an estimator to *df.corr()*.

      2. faster processing by filling up the symetric half of the
         adjacency matrix.

roux.lib.set.jaccard_index(l1, l2)

roux.lib.set.list2intersection(l)

   Intersections of lists.

   Parameters:
      **l** (*list*) -- list of lists.

   Returns:
      list.

   Return type:
      l (list)

roux.lib.set.list2ranges(l)

roux.lib.set.list2str(x, ignore=False)

   Returns string if single item in a list.

   Parameters:
      **x** (*list*) -- list

   Returns:
      string.

   Return type:
      s (str)

roux.lib.set.list2union(l)

   Union of lists.

   Parameters:
      **l** (*list*) -- list of lists.

   Returns:
      list.

   Return type:
      l (list)

roux.lib.set.nintersection(l)

   Count the items in intersetion.

   Parameters:
      **l** (*list*) -- list of lists.

   Returns:
      count.

   Return type:
      i (int)

roux.lib.set.nunion(l)

   Count the items in union.

   Parameters:
      **l** (*list*) -- list of lists.

   Returns:
      count.

   Return type:
      i (int)

roux.lib.set.nunique(l, **kws)

   Count unique items in a list

   Parameters:
      **l** (*list*) -- list

   Returns:
      count.

   Return type:
      i (int)

roux.lib.set.range_overlap(l1, l2)

   Overlap between ranges.

   Parameters:
      * **l1** (*list*) -- start and end integers of one range.

      * **l2** (*list*) -- start and end integers of other range.

   Returns:
      overlapped range.

   Return type:
      l (list)

roux.lib.set.read_lines(p)

   Read the lines in the file.

   Parameters:
      **p** (*str*) -- path.

   Returns:
      list.

   Return type:
      l (list)

roux.lib.set.read_list(p)

   Read the lines in the file.

   Parameters:
      **p** (*str*) -- path.

   Returns:
      list.

   Return type:
      l (list)

roux.lib.set.to_list(l1, p)

   Save list.

   Parameters:
      * **l1** (*list*) -- input list.

      * **p** (*str*) -- path.

   Returns:
      path.

   Return type:
      p (str)

roux.lib.set.union(l)

   Union of lists.

   Parameters:
      **l** (*list*) -- list of lists.

   Returns:
      list.

   Return type:
      l (list)

roux.lib.set.unique(l)

   Unique items in a list.

   Parameters:
      **l** (*list*) -- input list.

   Returns:
      list.

   Return type:
      l (list)

roux.lib.set.unique_str(l, **kws)

   Unique single item from a list.

   Parameters:
      **l** (*list*) -- input list.

   Returns:
      list.

   Return type:
      l (list)


roux.lib.str module
===================

Strings.

roux.lib.str.align(s1, s2, prefix=False, suffix=False, common=True)

   Align strings.

   Parameters:
      * **s1** (*str*) -- string #1.

      * **s2** (*str*) -- string #2.

      * **prefix** (*str*) -- prefix.

      * **suffix** (*str*) -- suffix.

      * **common** (*str*) -- common substring.

   Returns:
      output list.

   Return type:
      l (list)

   -[ Notes ]-

   1. Code to test:
         [ get_prefix(source,target,common=False),
         get_prefix(source,target,common=True),
         get_suffix(source,target,common=False),
         get_suffix(source,target,common=True),]

roux.lib.str.decode(s, out=None, **kws)

   Decode data from a string.

   Parameters:
      * **s** (*string*) -- encoded string.

      * **out** (*str*) -- output format (dict|df).

   Keyword parameters:
      kws: parameters provided to *dict2df*.

   Returns:
      output data.

   Return type:
      d (dict|DataFrame)

roux.lib.str.dict2str(d1, sep=';', sep_equal='=')

   Dictionary to string.

   Parameters:
      * **d** (*dict*) -- dictionary.

      * **sep** (*str*) -- separator between entries (default:';').

      * **sep_equal** (*str*) -- separator between the keys and the
        values (default:'=').

   Returns:
      string.

   Return type:
      s (str)

roux.lib.str.encode(data, **kws)

   Encode the data as a string.

   Parameters:
      **data** (*dict**|**Series*) -- input data.

   Keyword parameters:
      kws: parameters provided to *encode*.

   Returns:
      output string.

   Return type:
      s (string)

roux.lib.str.findall(s, ss, outends=False, outstrs=False, suffixlen=0)

   Find the substrings or their locations in a string.

   Parameters:
      * **s** (*string*) -- input string.

      * **ss** (*string*) -- substring.

      * **outends** (*bool*) -- output end positions.

      * **outstrs** (*bool*) -- output strings.

      * **suffixlen** (*int*) -- length of the suffix.

   Returns:
      output list.

   Return type:
      l (list)

roux.lib.str.get_bracket(s, leftmarker='(', righttmarker=')')

   Get bracketed substrings.

   Parameters:
      * **s** (*string*) -- string.

      * **leftmarker** (*str*) -- marker on the left.

      * **rightmarker** (*str*) -- marker on the right.

   Returns:
      string.

   Return type:
      s (str)

   TODOs:
      1. Use *get_marked_substrings*.

roux.lib.str.get_fix(s1, s2, **kws)

   Infer common prefix or suffix.

   Parameters:
      * **s1** (*str*) -- 1st string.

      * **s2** (*str*) -- 2nd string.

   Keyword parameters:
      kws: parameters provided to the *get_prefix* and *get_suffix*
      functions.

   Returns:
      prefix or suffix.

   Return type:
      s (str)

roux.lib.str.get_marked_substrings(s, leftmarker='{', rightmarker='}', leftoff=0, rightoff=0)

   Get the substrings flanked with markers from a string.

   Parameters:
      * **s** (*str*) -- input string.

      * **leftmarker** (*str*) -- marker on the left.

      * **rightmarker** (*str*) -- marker on the right.

      * **leftoff** (*int*) -- offset on the left.

      * **rightoff** (*int*) -- offset on the right.

   Returns:
      list of substrings.

   Return type:
      l (list)

roux.lib.str.get_prefix(s1, s2, common=True, clean=True)

   Get the prefix of the strings

   Parameters:
      * **s1** (*str*) -- 1st string.

      * **s2** (*str*) -- 2nd string.

      * **common** (*bool*) -- get the common prefix (default:True).

      * **clean** (*bool*) -- clean the leading and trailing
        whitespaces (default:True).

   Returns:
      prefix.

   Return type:
      s (str)

roux.lib.str.get_suffix(s1, s2, common=True, clean=True)

   Get the suffix of the strings

   Parameters:
      * **s1** (*str*) -- 1st string.

      * **s2** (*str*) -- 2nd string.

      * **common** (*bool*) -- get the common prefix (default:True).

      * **clean** (*bool*) -- clean the leading and trailing
        whitespaces (default:True).

   Returns:
      suffix.

   Return type:
      s (str)

roux.lib.str.getall_fillers(s, leftmarker='{', rightmarker='}', leftoff=0, rightoff=0)

   Get the substrings flanked with markers from a string.

   Parameters:
      * **s** (*str*) -- input string.

      * **leftmarker** (*str*) -- marker on the left.

      * **rightmarker** (*str*) -- marker on the right.

      * **leftoff** (*int*) -- offset on the left.

      * **rightoff** (*int*) -- offset on the right.

   Returns:
      list of substrings.

   Return type:
      l (list)

roux.lib.str.linebreaker(i, break_pt=16, sep=' ')

   Insert >>`<<newline`s within a string.

   Parameters:
      * **i** (*str*) -- string.

      * **break_pt** (*int*) -- insert *newline* at this interval.

      * **sep** (*string*) -- separator to split the string with.

   Returns:
      output string.

   Return type:
      s (string)

roux.lib.str.make_pathable_string(s, replacewith='_')

   Normalise a string to be used as a path of file.

   Parameters:
      * **s** (*string*) -- input string.

      * **replacewith** (*str*) -- replace the whitespaces or
        incompatible characters with.

   Returns:
      output string.

   Return type:
      s (string)

roux.lib.str.mark_substrings(s, ss, leftmarker='(', rightmarker=')')

   Mark sub-string/s in a string.

   Parameters:
      * **s** (*str*) -- input string.

      * **ss** (*str*) -- substring.

      * **leftmarker** (*str*) -- marker on the left.

      * **rightmarker** (*str*) -- marker on the right.

   Returns:
      string.

   Return type:
      s (str)

roux.lib.str.normalisestr(s)

   Normalise string.

   Parameters:
      **s** (*string*) -- input string.

   Returns:
      output string.

   Return type:
      s (string)

roux.lib.str.num2str(num, magnitude=False, coff=10000, decimals=0)

   Number to string.

   Parameters:
      * **num** (*int*) -- number.

      * **magnitude** (*bool*) -- use magnitudes (default:False).

      * **coff** (*int*) -- cutoff (default:10000).

      * **decimals** (*int*) -- decimal points (default:0).

   Returns:
      string.

   Return type:
      s (str)

   TODOs
      1. ~ if magnitude else not

roux.lib.str.removesuffix(s1, suffix)

   Remove suffix.

   Paramters:
      s1 (str): input string. suffix (str): suffix.

   Returns:
      string without the suffix.

   Return type:
      s1 (str)

   TODOs:
      1. Deprecate in py>39 use .removesuffix() instead.

roux.lib.str.replace_many(s, replaces, replacewith='', ignore=False)

   Rename by replacing sub-strings.

   Parameters:
      * **s** (*str*) -- input string.

      * **replaces** (*dict**|**list*) -- from->to format or list
        containing substrings to remove.

      * **replacewith** (*str*) -- replace to in case *replaces* is a
        list.

      * **ignore** (*bool*) -- if True, not validate the successful
        replacements.

   Returns:
      output dataframe.

   Return type:
      s (DataFrame)

roux.lib.str.replacebyposition(s, i, replaceby)

   Substitute character in a string.

   Parameters:
      * **s** (*string*) -- string.

      * **i** (*int*) -- location.

      * **replaceby** (*string*) -- character to substitute with.

   Returns:
      output string.

   Return type:
      s (string)

roux.lib.str.replacemany(s, replaces, replacewith='', ignore=False)

   Rename by replacing sub-strings.

   Parameters:
      * **s** (*str*) -- input string.

      * **replaces** (*dict**|**list*) -- from->to format or list
        containing substrings to remove.

      * **replacewith** (*str*) -- replace to in case *replaces* is a
        list.

      * **ignore** (*bool*) -- if True, not validate the successful
        replacements.

   Returns:
      output dataframe.

   Return type:
      s (DataFrame)

roux.lib.str.str2dict(s, sep=';', sep_equal='=')

   String to dictionary.

   Parameters:
      * **s** (*str*) -- string.

      * **sep** (*str*) -- separator between entries (default:';').

      * **sep_equal** (*str*) -- separator between the keys and the
        values (default:'=').

   Returns:
      dictionary.

   Return type:
      d (dict)

   -[ References ]-

   1. https://stackoverflow.com/a/186873/3521099

roux.lib.str.str2num(s)

   String to number.

   Parameters:
      **s** (*str*) -- string.

   Returns:
      number.

   Return type:
      i (int)

roux.lib.str.substitution(s, i, replaceby)

   Substitute character in a string.

   Parameters:
      * **s** (*string*) -- string.

      * **i** (*int*) -- location.

      * **replaceby** (*string*) -- character to substitute with.

   Returns:
      output string.

   Return type:
      s (string)

roux.lib.str.to_path(s, replacewith='_')

   Normalise a string to be used as a path of file.

   Parameters:
      * **s** (*string*) -- input string.

      * **replacewith** (*str*) -- replace the whitespaces or
        incompatible characters with.

   Returns:
      output string.

   Return type:
      s (string)

roux.lib.str.tuple2str(tup, sep=' ')

   Join tuple items.

   Parameters:
      * **tup** (*tuple**|**list*) -- input tuple/list.

      * **sep** (*str*) -- separator between the items.

   Returns:
      output string.

   Return type:
      s (str)


roux.lib.sys module
===================

io_sys -> io_files

roux.lib.sys.basenamenoext(p)

   Basename without the extension.

   Parameters:
      **p** (*str*) -- path.

   Returns:
      output.

   Return type:
      s (str)

roux.lib.sys.create_symlink(p: str, outp: str, test=False)

   Create symbolic links.

   Parameters:
      * **p** (*str*) -- input path.

      * **outp** (*str*) -- output path.

      * **test** (*bool**, **optional*) -- test. Defaults to False.

   Returns:
      output path.

   Return type:
      outp (str)

roux.lib.sys.get_all_subpaths(d='.', include_directories=False)

   Get all the subpaths.

   Parameters:
      * **d** (*str**, **optional*) -- _description_. Defaults to '.'.

      * **include_directories** (*bool**, **optional*) -- to include
        the directories. Defaults to False.

   Returns:
      sub-paths.

   Return type:
      paths (list)

roux.lib.sys.get_datetime(outstr=True)

   Get the date and time.

   Parameters:
      **outstr** (*bool**, **optional*) -- string output. Defaults to
      True.

   Returns:
      date and time.

   Return type:
      s

roux.lib.sys.get_env(env_name: str)

   Get the virtual environment as a dictionary.

   Parameters:
      **env_name** (*str*) -- name of the environment.

   Returns:
      parameters of the virtual environment.

   Return type:
      d (dict)

roux.lib.sys.get_excecution_location(depth=1)

   Get the location of the function being executed.

   Parameters:
      **depth** (*int**, **optional*) -- Depth of the location.
      Defaults to 1.

   Returns:
      filename and line number.

   Return type:
      tuple (tuple)

roux.lib.sys.get_logger(program='program', argv=None, level=None, dp=None)

   Get the logging object.

   Parameters:
      * **program** (*str**, **optional*) -- name of the program.
        Defaults to 'program'.

      * **argv** (*_type_**, **optional*) -- arguments. Defaults to
        None.

      * **level** (*_type_**, **optional*) -- level of logging.
        Defaults to None.

      * **dp** (*_type_**, **optional*) -- _description_. Defaults to
        None.

roux.lib.sys.get_time()

   Gets current time in a form of a formated string. Used in logger
   function.

roux.lib.sys.input_binary(q: str)

   Get input in binary format.

   Parameters:
      **q** (*str*) -- question.

   Returns:
      response.

   Return type:
      b (bool)

roux.lib.sys.is_interactive()

   Check if the UI is interactive e.g. jupyter or command line.

roux.lib.sys.is_interactive_notebook()

   Check if the UI is interactive e.g. jupyter or command line.

      Notes:
         1. Difference in sys.module of notebook and shell
               'IPython.core.completerlib',
               'IPython.core.payloadpage', 'IPython.utils.tokenutil',
               '_sysconfigdata_m_linux_x86_64-linux-gnu',
               'faulthandler', 'imp', 'ipykernel.codeutil',
               'ipykernel.datapub', 'ipykernel.displayhook',
               'ipykernel.heartbeat', 'ipykernel.iostream',
               'ipykernel.ipkernel', 'ipykernel.kernelapp',
               'ipykernel.parentpoller', 'ipykernel.pickleutil',
               'ipykernel.pylab', 'ipykernel.pylab.backend_inline',
               'ipykernel.pylab.config', 'ipykernel.serialize',
               'ipykernel.zmqshell', 'storemagic'

         Code to find the difference:
            from roux.global_imports import * import sys with
            open('notebook.txt','w') as f:

               f.write('

   '.join(sys.modules))

      from roux.global_imports import * import sys with
      open('shell.txt','w') as f:

         f.write('

   '.join(sys.modules))
      set(open('notebook.txt','r').read().split('

   ')).difference(open('shell.txt','r').read().split(' '))

      Reference:
         1. https://stackoverflow.com/a/22424821

roux.lib.sys.makedirs(p: str, exist_ok=True, **kws)

   Make directories recursively.

   Parameters:
      * **p** (*str*) -- path.

      * **exist_ok** (*bool**, **optional*) -- no error if the
        directory exists. Defaults to True.

   Returns:
      the path of the directory.

   Return type:
      >>p_<< (str)

roux.lib.sys.p2time(filename: str, time_type='m')

   Get the creation/modification dates of files.

   Parameters:
      * **filename** (*str*) -- filename.

      * **time_type** (*str**, **optional*) -- _description_. Defaults
        to 'm'.

   Returns:
      time.

   Return type:
      time (str)

roux.lib.sys.ps2time(ps: list, **kws_p2time)

   Get the times for a list of files.

   Parameters:
      **ps** (*list*) -- list of paths.

   Returns:
      paths mapped to corresponding times.

   Return type:
      ds (Series)

roux.lib.sys.remove_extension(p: str, exts: tuple)

   Filename without the extension.

   Parameters:
      * **p** (*str*) -- path.

      * **exts** (*tuple*) -- extensions.

   Returns:
      output.

   Return type:
      s (str)

roux.lib.sys.runbash(s1, env, test=False, **kws)

   Run a bash command.

   Parameters:
      * **s1** (*str*) -- command.

      * **env** (*str*) -- environment name.

      * **test** (*bool**, **optional*) -- testing. Defaults to False.

   Returns:
      output of the *subprocess.call* function.

   Return type:
      output

   TODOs:
      1. logp

      2. error ignoring

roux.lib.sys.runbash_tmp(s1: str, env: str, df1=None, inp='INPUT', input_type='df', output_type='path', tmp_infn='in.txt', tmp_outfn='out.txt', outp=None, force=False, test=False, **kws)

   Run a bash command in */tmp* directory.

   Parameters:
      * **s1** (*str*) -- command.

      * **env** (*str*) -- environment name.

      * **df1** (*DataFrame**, **optional*) -- input dataframe.
        Defaults to None.

      * **inp** (*str**, **optional*) -- input path. Defaults to
        'INPUT'.

      * **input_type** (*str**, **optional*) -- input type. Defaults
        to 'df'.

      * **output_type** (*str**, **optional*) -- output type. Defaults
        to 'path'.

      * **tmp_infn** (*str**, **optional*) -- temporary input file.
        Defaults to 'in.txt'.

      * **tmp_outfn** (*str**, **optional*) -- temporary output file..
        Defaults to 'out.txt'.

      * **outp** (*_type_**, **optional*) -- output path. Defaults to
        None.

      * **force** (*bool**, **optional*) -- force. Defaults to False.

      * **test** (*bool**, **optional*) -- test. Defaults to False.

   Returns:
      output of the *subprocess.call* function.

   Return type:
      output


roux.lib.text module
====================

roux.lib.text.cat(ps, outp)

   Concatenate text files.

   Parameters:
      * **ps** (*list*) -- list of paths.

      * **outp** (*str*) -- output path.

   Returns:
      output path.

   Return type:
      outp (str)

roux.lib.text.get_header(path: str, comment='#', lineno=None)

   Get the header of a file.

   Parameters:
      * **path** (*str*) -- path.

      * **comment** (*str*) -- comment identifier.

      * **lineno** (*int*) -- line numbers upto.

   Returns:
      header.

   Return type:
      lines (list)

roux.lib.text.read(p)

   Read a file.

   Parameters:
      **p** (*str*) -- path.

   Returns:
      contents.

   Return type:
      s (str)


Module contents
===============

class roux.lib.rd(pandas_obj)

   Bases: "object"

   *roux-dataframe* (*.rd*) extension.

   agg_bools(cols)

      Bools to columns. Reverse of one-hot encoder (*get_dummies*).

      Parameters:
         * **df1** (*DataFrame*) -- input dataframe.

         * **cols** (*list*) -- columns.

      Returns:
         output series.

      Return type:
         ds (Series)

   assert_dense(subset=None, duplicates=True, na=True, message=None)

      Alias of *validate_dense*.

      -[ Notes ]-

      to be deprecated in future releases.

   assert_no_dups(subset=None)

      Assert that no duplicates

   assert_no_na(subset=None)

      Assert that no missing values in columns.

      Parameters:
         * **df** (*DataFrame*) -- input dataframe.

         * **subset** (*list*) -- list of columns.

         * **perc** (*bool*) -- output percentages.

      Returns:
         output stats.

      Return type:
         ds (Series)

   check_duplicated(subset=None, perc=False)

      Check duplicates (alias of *check_dups*)

   check_dups(subset=None, perc=False)

      Check duplicates.

      Parameters:
         * **df** (*DataFrame*) -- input dataframe.

         * **subset** (*list*) -- list of columns.

         * **perc** (*bool*) -- output percentages.

      Returns:
         output stats.

      Return type:
         ds (Series)

   check_inflation(subset=None)

      Occurances of values in columns.

      Parameters:
         * **df** (*DataFrame*) -- input dataframe.

         * **subset** (*list*) -- list of columns.

      Returns:
         output stats.

      Return type:
         ds (Series)

   check_intersections(colindex=None, colgroupby=None, plot=False, **kws_plot)

      Check intersections. Linear dataframe to is converted to a
      binary map and then to a series using *groupby*.

      Parameters:
         * **df** (*DataFrame*) -- input dataframe.

         * **colindex** (*str*) -- name of the index column.

         * **colgroupby** (*str*) -- name of the groupby column.

         * **plot** (*bool*) -- plot or not.

      Returns:
         output Series.

      Return type:
         ds1 (Series)

      Keyword Arguments:
         **kws_plot** (*dict*) -- parameters provided to the plotting
         function.

   check_mappings(subset=None, out='full')

      Mapping between items in two columns.

      Parameters:
         * **df** (*DataFrame*) -- input dataframe.

         * **subset** (*list*) -- list of columns.

         * **out** (*str*) -- format of the output.

      Returns:
         output stats.

      Return type:
         ds (Series)

   check_na(subset=None, perc=False)

      Number/percentage of missing values in columns.

      Parameters:
         * **df** (*DataFrame*) -- input dataframe.

         * **subset** (*list*) -- list of columns.

         * **perc** (*bool*) -- output percentages.

      Returns:
         output stats.

      Return type:
         ds (Series)

   check_nunique(subset=None, perc=False)

      Number/percentage of unique values in columns.

      Parameters:
         * **df** (*DataFrame*) -- input dataframe.

         * **subset** (*list*) -- list of columns.

         * **perc** (*bool*) -- output percentages.

      Returns:
         output stats.

      Return type:
         ds (Series)

   classify_mappings(col1: str, col2: str, clean: bool = False) -> pandas.core.frame.DataFrame

      Classify mappings between items in two columns.

      Parameters:
         * **df1** (*DataFrame*) -- input dataframe.

         * **col1** (*str*) -- column #1.

         * **col2** (*str*) -- column #2.

         * **clean** (*str*) -- drop columns with the counts.

      Returns:
         output.

      Return type:
         (pd.DataFrame)

   clean(cols=[], drop_constants=False, drop_unnamed=True, verb=True)

      Deletes potentially temporary columns.

      Steps:
         1. Strip flanking white-spaces.

         2. Lower-case letters.

      Parameters:
         * **df** (*DataFrame*) -- input dataframe.

         * **drop_constants** (*bool*) -- whether to delete the
           columns with a single unique value.

         * **drop_unnamed** (*bool*) -- whether to delete the columns
           with 'Unnamed' prefix.

         * **verb** (*bool*) -- verbose.

      Returns:
         output dataframe.

      Return type:
         df (DataFrame)

   clean_columns()

      Standardise columns.

      Steps:
         1. Strip flanking white-spaces.

         2. Lower-case letters.

      Parameters:
         **df** (*DataFrame*) -- input dataframe.

      Returns:
         output dataframe.

      Return type:
         df (DataFrame)

   clean_compress(kws_compress={}, **kws_clean)

      *clean* and *compress* the dataframe.

      Parameters:
         * **df** (*DataFrame*) -- input dataframe.

         * **kws_compress** (*int*) -- keyword arguments for the
           *compress* function.

         * **test** (*bool*) -- verbose.

      Keyword Arguments:
         **kws_clean** (*dict*) -- parameters provided to *clean*
         function.

      Returns:
         output dataframe.

      Return type:
         df1 (DataFrame)

      See also: *clean* *compress*

   compress(coff_categories=20, test=False)

      Compress the dataframe by converting columns containing
      strings/objects to categorical.

      Parameters:
         * **df1** (*DataFrame*) -- input dataframe.

         * **coff_categories** (*int*) -- if the number of unique
           values are less than cutoff the it will be converted to
           categories.

         * **test** (*bool*) -- verbose.

      Returns:
         output dataframe.

      Return type:
         df1 (DataFrame)

   drop_constants()

      Deletes columns with a single unique value.

      Parameters:
         **df** (*DataFrame*) -- input dataframe.

      Returns:
         output dataframe.

      Return type:
         df (DataFrame)

   drop_inflates(col, cols_index, test=False)

      Deletes columns with high number of duplicates.

      Parameters:
         * **df1** (*DataFrame*) -- input dataframe.

         * **col** (*str*) -- column with values.

         * **cols_index** (*list*) -- index columns.

         * **test** (*bool*) -- verbose.

      Returns:
         output dataframe.

      Return type:
         df1 (DataFrame)

      -[ Notes ]-

      Under development.

   drop_levelcol()

      Deletes the potentially temporary columns names with "level"
      prefix.

      Parameters:
         **df** (*DataFrame*) -- input dataframe.

      Returns:
         output dataframe.

      Return type:
         df (DataFrame)

   drop_unnamedcol()

      Deletes the columns with "Unnamed" prefix.

      Parameters:
         **df** (*DataFrame*) -- input dataframe.

      Returns:
         output dataframe.

      Return type:
         df (DataFrame)

   dropby_patterns(l1, test=False)

      Deletes columns containing substrings i.e. patterns.

      Parameters:
         * **df1** (*DataFrame*) -- input dataframe.

         * **l1** (*list*) -- list of substrings.

         * **test** (*bool*) -- verbose.

      Returns:
         output dataframe.

      Return type:
         df1 (DataFrame)

   filter_rows(d, sign='==', logic='and', drop_constants=False, test=False, verb=True)

      Filter rows using a dictionary.

      Parameters:
         * **df** (*DataFrame*) -- input dataframe.

         * **d** (*dict*) -- dictionary.

         * **sign** (*str*) -- condition within mappings ('==').

         * **logic** (*str*) -- condition between mappings ('and').

         * **drop_constants** (*bool*) -- to drop the columns with
           single unique value (False).

         * **test** (*bool*) -- testing (False).

         * **verb** (*bool*) -- more verbose (True).

      Returns:
         output dataframe.

      Return type:
         df (DataFrame)

   flatten_columns(**kws)

      Multi-index columns to single-level.

      Parameters:
         **df** (*DataFrame*) -- input dataframe.

      Returns:
         output dataframe.

      Return type:
         df (DataFrame)

      Keyword Arguments:
         **kws** (*dict*) -- parameters provided to *coltuples2str*
         function.

   get_bools(cols, drop=False)

      Columns to bools. One-hot-encoder (*get_dummies*).

      Parameters:
         * **df** (*DataFrame*) -- input dataframe.

         * **cols** (*list*) -- columns to encode.

         * **drop** (*bool*) -- drop the *cols* (False).

      Returns:
         output dataframe.

      Return type:
         df (DataFrame)

   get_chunks(colindex, colvalue, bins=None, value='right')

      Get chunks of a dataframe.

      Parameters:
         * **df1** (*DataFrame*) -- input dataframe.

         * **colindex** (*str*) -- name of the index column.

         * **colvalue** (*str*) -- name of the column containing
           values [0-100]

         * **bins** (*int*) -- number of bins.

         * **value** (*str*) -- value to use as the name of the chunk
           ('right').

      Returns:
         output series.

      Return type:
         ds (Series)

   get_constants()

      Get the columns with a single unique value.

      Parameters:
         **df1** (*DataFrame*) -- input dataframe.

      Returns:
         list of columns.

      Return type:
         columns (list)

   get_groupby_columns()

      Get the columns supplied to *groupby*.

      Parameters:
         **df** (*DataFrame*) -- input dataframe.

      Returns:
         list of columns.

      Return type:
         columns (list)

   get_mappings(subset=None, keep='1:1', clean=False, cols=None)

      Classify the mapapping between items in two columns.

      Parameters:
         * **df1** (*DataFrame*) -- input dataframe.

         * **subset** (*list*) -- list of columns.

         * **keep** (*str*) -- type of mapping (1:1|1:m|m:1).

         * **clean** (*bool*) -- whether remove temporary columns.

         * **cols** (*list*) -- alias of *subset*.

      Returns:
         output dataframe.

      Return type:
         df (DataFrame)

   get_name(cols=None, coff=2, out=None)

      Gets the name of the dataframe.

      Especially useful within *groupby`+`pandarellel* context.

      Parameters:
         * **df1** (*DataFrame*) -- input dataframe.

         * **cols** (*list*) -- list groupby columns.

         * **coff** (*int*) -- cutoff of unique values to infer the
           name.

         * **out** (*str*) -- format of the output (list|not).

      Returns:
         name of the dataframe.

      Return type:
         name (tuple|str|list)

   groupby_filter_fast(col, fun, how, coff)

      Groupby and filter fast.

      Parameters:
         * **df1** (*DataFrame*) -- input dataframe.

         * **col** (*str*) -- column name.

         * **fun** (*object*) -- function to filter with.

         * **how** (*str*) -- greater or less than *coff* (>|<).

         * **coff** (*float*) -- cut-off.

      Returns:
         output dataframe.

      Return type:
         df1 (DataFrame)

   groupby_sort_values(col_groupby, col_sortby, subset=None, col_subset=None, func='mean', ascending=True)

      Sort groups.

      Parameters:
         * **df** (*DataFrame*) -- input dataframe.

         * **col_groupby** (*str**|**list*) -- column/s to groupby
           with.

         * **col_sortby** (*str**|**list*) -- column/s to sort values
           with.

         * **subset** (*list*) -- columns (None).

         * **col_subset** (*str*) -- column containing the subset
           (None).

         * **func** (*str*) -- aggregate function, provided to numpy
           ('mean').

         * **ascending** (*bool*) -- sort values ascending (True).

      Returns:
         output dataframe.

      Return type:
         df (DataFrame)

   lower_columns()

      Column names of the dataframe to lower-case letters.

      Parameters:
         **df** (*DataFrame*) -- input dataframe.

      Returns:
         output dataframe.

      Return type:
         df (DataFrame)

   make_ids(cols, ids_have_equal_length, sep='--', sort=False)

      Make ids by joining string ids in more than one columns.

      Parameters:
         * **df** (*DataFrame*) -- input dataframe.

         * **cols** (*list*) -- columns.

         * **ids_have_equal_length** (*bool*) -- ids have equal
           length, if True faster processing.

         * **sep** (*str*) -- separator between the ids ('--').

         * **sort** (*bool*) -- sort the ids before joining (False).

      Returns:
         output series.

      Return type:
         ds (Series)

   make_ids_sorted(cols, ids_have_equal_length, sep='--')

      Make sorted ids by joining string ids in more than one columns.

      Parameters:
         * **df** (*DataFrame*) -- input dataframe.

         * **cols** (*list*) -- columns.

         * **ids_have_equal_length** (*bool*) -- ids have equal
           length, if True faster processing.

         * **sep** (*str*) -- separator between the ids ('--').

      Returns:
         output series.

      Return type:
         ds (Series)

   melt_paired(cols_index=None, suffixes=None, cols_value=None)

      Melt a paired dataframe.

      Parameters:
         * **df** (*DataFrame*) -- input dataframe.

         * **cols_index** (*list*) -- paired index columns (None).

         * **suffixes** (*list*) -- paired suffixes (None).

         * **cols_value** (*list*) -- names of the columns containing
           the values (None).

      -[ Notes ]-

      Partial melt melts selected columns *cols_value*.

      -[ Examples ]-

      Paired parameters:
         cols_value=['value1','value2'], suffixes=['gene1','gene2'],

   merge_paired(df2, left_ons, right_on, common=[], right_ons_common=[], how='inner', validates=['1:1', '1:1'], suffixes=None, test=False, verb=True, **kws)

      Merge uppaired dataframes to a paired dataframe.

      Parameters:
         * **df1** (*DataFrame*) -- paired dataframe.

         * **df2** (*DataFrame*) -- unpaired dataframe.

         * **left_ons** (*list*) -- columns of the *df1* (suffixed).

         * **right_on** (*str**|**list*) -- column/s of the *df2* (to
           be suffixed).

         * **common** (*str**|**list*) -- common column/s between
           *df1* and *df2* (not suffixed).

         * **right_ons_common** (*str**|**list*) -- common column/s
           between *df2* to be used for merging (not to be suffixed).

         * **how** (*str*) -- method of merging ('inner').

         * **validates** (*list*) -- validate mappings for the 1st
           mapping between *df1* and *df2* and 2nd one between
           *df1+df2* and *df2* (['1:1','1:1']).

         * **suffixes** (*list*) -- suffixes to be used (None).

         * **test** (*bool*) -- testing (False).

         * **verb** (*bool*) -- verbose (True).

      Keyword Parameters:
         kws (dict): parameters provided to *merge*.

      Returns:
         output dataframe.

      Return type:
         df (DataFrame)

      -[ Examples ]-

      Parameters:
         how='inner', left_ons=['gene id gene1','gene id gene2'], #
         suffixed common='sample id', # not suffixed right_on='gene
         id', # to be suffixed right_ons_common=[], # not to be
         suffixed

   renameby_replace(replaces, ignore=True, **kws)

      Rename columns by replacing sub-strings.

      Parameters:
         * **df** (*DataFrame*) -- input dataframe.

         * **replaces** (*dict**|**list*) -- from->to format or list
           containing substrings to remove.

         * **ignore** (*bool*) -- if True, not validate the successful
           replacements.

      Returns:
         output dataframe.

      Return type:
         df (DataFrame)

      Keyword Arguments:
         **kws** (*dict*) -- parameters provided to *replacemany*
         function.

   sort_columns_by_values(cols_sortby=['mutation gene1', 'mutation gene2'], suffixes=['gene1', 'gene2'], clean=False)

      Sort the values in columns in ascending order.

      Parameters:
         * **df** (*DataFrame*) -- input dataframe.

         * **cols_sortby** (*list*) -- (['mutation gene1','mutation
           gene2'])

         * **suffixes** (*list*) -- suffixes, without no spaces.
           (['gene1','gene2'])

      Returns:
         output dataframe.

      Return type:
         df (DataFrame)

      -[ Notes ]-

      In the output dataframe, *sorted* means values are sorted
      because gene1>gene2.

   sort_valuesby_list(by, cats, **kws)

      Sort dataframe by custom order of items in a column.

      Parameters:
         * **df1** (*DataFrame*) -- input dataframe.

         * **by** (*str*) -- column.

         * **cats** (*list*) -- ordered list of items.

      Keyword parameters:
         kws (dict): parameters provided to *sort_values*.

      Returns:
         output dataframe.

      Return type:
         df (DataFrame)

   split_ids(col, sep='--', prefix=None)

      Split joined ids to individual ones.

      Parameters:
         * **df1** (*DataFrame*) -- input dataframe.

         * **col** (*str*) -- column containing the joined ids.

         * **sep** (*str*) -- separator within the joined ids ('--').

         * **prefix** (*str*) -- prefix of the individual ids (None).

      Returns:
         output dataframe.

      Return type:
         df1 (DataFrame)

   swap_paired_cols(suffixes=['gene1', 'gene2'])

      Swap suffixes of paired columns.

      Parameters:
         * **df** (*DataFrame*) -- input dataframe.

         * **suffixes** (*list*) -- suffixes.

      Returns:
         output dataframe.

      Return type:
         df (DataFrame)

   to_boolean()

      Boolean from ranges.

      Parameters:
         **df1** (*DataFrame*) -- input dataframe.

      Returns:
         output series.

      Return type:
         ds (Series)

   to_dict(cols, drop_duplicates=False)

      DataFrame to dictionary.

      Parameters:
         * **df** (*DataFrame*) -- input dataframe.

         * **cols** (*list*) -- list of two columns: 1st contains keys
           and second contains value.

         * **drop_duplicates** -- whether to drop the duplicate values
           (False).

      Returns:
         output dictionary.

      Return type:
         d (dict)

   to_map_binary(colgroupby=None, colvalue=None)

      Convert linear mappings to a binary map

      Parameters:
         * **df** (*DataFrame*) -- input dataframe.

         * **colgroupby** (*str*) -- name of the column for groupby.

         * **colvalue** (*str*) -- name of the column containing
           values.

      Returns:
         output dataframe.

      Return type:
         df1 (DataFrame)

   to_multiindex_columns(suffixes, test=False)

      Single level columns to multiindex.

      Parameters:
         * **df** (*DataFrame*) -- input dataframe.

         * **suffixes** (*list*) -- list of suffixes.

         * **test** (*bool*) -- verbose (False).

      Returns:
         output dataframe.

      Return type:
         df (DataFrame)

   to_ranges(colindex, colbool, sort=True)

      Ranges from boolean columns.

      Parameters:
         * **df1** (*DataFrame*) -- input dataframe.

         * **colindex** (*str*) -- column containing index items.

         * **colbool** (*str*) -- column containing boolean values.

         * **sort** (*bool*) -- sort the dataframe (True).

      Returns:
         output dataframe.

      Return type:
         df1 (DataFrame)

   validate_1_1_mappings(subset=None)

      Validate that the papping between items in two columns is 1:1.

      Parameters:
         * **df** (*DataFrame*) -- input dataframe.

         * **subset** (*list*) -- list of columns.

         * **out** (*str*) -- format of the output.

   validate_dense(subset=None, duplicates=True, na=True, message=None)

      Validate no missing values and no duplicates in the dataframe.

      Parameters:
         * **df01** (*DataFrame*) -- input dataframe.

         * **subset** (*list*) -- list of columns.

         * **duplicates** (*bool*) -- whether to check duplicates.

         * **na** (*bool*) -- whether to check na.

         * **message** (*str*) -- error message

   validate_no_duplicates(subset=None)

      Validate that no duplicates (alias of *validate_no_dups*)

   validate_no_dups(subset=None)

      Validate that no duplicates.

      Parameters:
         * **df** (*DataFrame*) -- input dataframe.

         * **subset** (*list*) -- list of columns.

   validate_no_na(subset=None)

      Validate no missing values in columns.

      Parameters:
         * **df** (*DataFrame*) -- input dataframe.

         * **subset** (*list*) -- list of columns.

         * **perc** (*bool*) -- output percentages.

      Returns:
         output stats.

      Return type:
         ds (Series)

roux.lib.to_class(cls)

   Get the decorator to attach functions.

   Parameters:
      **cls** (*class*) -- class object.

   Returns:
      decorator object.

   Return type:
      decorator (decorator)

   -[ References ]-

   https://gist.github.com/mgarod/09aa9c3d8a52a980bd4d738e52e5b97a

roux.lib.to_rd(func)
