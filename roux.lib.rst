roux.lib package
****************


Submodules
==========


roux.lib.df module
==================

io_df -> io_dfs -> io_files io_sys -> io_files

roux.lib.df.agg_bools(df1, cols)

   reverse pd.get_dummies

   Parameters:
      **df1** -- bools

roux.lib.df.agg_by_order(x, order)

   List op. TODO: convert categories to numbers and take min

roux.lib.df.agg_by_order_counts(x, order)

   List op. demo: df=pd.DataFrame({'a1':['a','b','c','a','b','c','d'],
   'b1':['a1','a1','a1','b1','b1','b1','b1'],})
   df.groupby('b1').apply(lambda df : agg_by_order_counts(x=df['a1'],

      order=['b','c','a'], ))

roux.lib.df.aggcol_by_qbins(df, colx, coly, colgroupby=None, bins=10)

   get_stats_by_bins(df,colx,coly,fun,bins=4)

roux.lib.df.apply_as_map(df, index, columns, values, fun, **kws)

   Parameters:
      **fun** -- map to map

roux.lib.df.assert_dense(df01, subset=None, duplicates=True, na=True, message=None)

roux.lib.df.boolean_to_ranges(df1, colindex, colbool, sort=True)

   TODOs: compare with io_sets.bools2intervals

roux.lib.df.check_duplicated(df, cols=None, subset=None, out='bool')

roux.lib.df.check_inflation(df1, cols=None)

roux.lib.df.check_intersections(df, colindex=None, colgroupby=None, plot=False, **kws_plot)

   'variable', lin -> map -> groupby (ds)

roux.lib.df.check_mappings(df, cols=None, out='df')

   identify duplicates within columns

roux.lib.df.check_na(df, cols=None)

roux.lib.df.check_na_percentage(df, cols=None, how=None)

   prefer check_na

roux.lib.df.check_nunique(df, cols=None)

roux.lib.df.clean(df, cols=[], drop_constants=False, drop_unnamed=True, verb=True)

   Deletes temporary columns :param df: pandas dataframe

roux.lib.df.clean_columns(df, **kws)

roux.lib.df.clean_compress(df, kws_compress={}, **kws_clean)

roux.lib.df.colobj2str(df, test=False)

roux.lib.df.coltuples2str(cols, sep=' ')

roux.lib.df.column_suffixes2multiindex(df, suffixes, test=False)

roux.lib.df.compress(df1, coff_categories=20, test=False)

roux.lib.df.dellevelcol(df)

   Deletes all the temporary columns names "level".

   Parameters:
      **df** -- pandas dataframe

roux.lib.df.delunnamedcol(df)

   Deletes all the unnamed columns

   Parameters:
      **df** -- pandas dataframe

roux.lib.df.dfmap2symmcolidx(df, test=False)

roux.lib.df.dict2df(d, colkey='key', colvalue='value')

roux.lib.df.drop_constants(df)

roux.lib.df.drop_inflates(df1, col, cols_index, test=False)

   Drop abnormally high number of duplicates

roux.lib.df.drop_levelcol(df)

   Deletes all the temporary columns names "level".

   Parameters:
      **df** -- pandas dataframe

roux.lib.df.drop_unnamedcol(df)

   Deletes all the unnamed columns

   Parameters:
      **df** -- pandas dataframe

roux.lib.df.dropby_patterns(df1, l1, test=False)

roux.lib.df.dropna_by_subset(df, colgroupby, colaggs, colval, colvar, test=False)

roux.lib.df.fill_diagonal(df, filler=None)

roux.lib.df.fill_symmetricdf_across_diagonal(df, fill=None)

roux.lib.df.fill_symmetricdf_indices(dsubmap, vals=None)

roux.lib.df.filter_rows(df, d, sign='==', logic='and', drop_constants=False, test=False, verb=True)

roux.lib.df.filter_rows_bydict(df, d, sign='==', logic='and', drop_constants=False, test=False, verb=True)

roux.lib.df.filterby_mappings(df1, cols=None, maps=['1:1'], test=False)

   :cols :

roux.lib.df.flatten_columns(df, **kws)

roux.lib.df.get_alt_id(s1='A--B', s2='A')

roux.lib.df.get_bools(df, cols, drop=False)

roux.lib.df.get_chunks(df1, colindex, colvalue, bins=None, value='right')

   based on other df

   Parameters:
      **colvalue** -- value within [0-100]

roux.lib.df.get_colsubset2stats(dannot, colssubset=None)

roux.lib.df.get_constants(df1)

roux.lib.df.get_diagonalvals(df)

roux.lib.df.get_group(groups, i=None, verbose=True)

roux.lib.df.get_groupby_columns(df_)

   ## TODOs # get colgroupby:name dict

roux.lib.df.get_intersectionsbysubsets(df, cols_fracby2vals, cols_subset, col_ids, bins)

   cols_fracby: cols_subset:

roux.lib.df.get_mappings(df1, cols=None, keep='1:1', clean=False)

   validate by df1.rd.check_mappings(cols)

roux.lib.df.get_name(df1, cols=None, coff=2, out=None)

roux.lib.df.get_offdiagonal_values(dcorr, side='lower', take_diag=False, replace=nan)

roux.lib.df.get_totals(ds1)

   Params ds1:
      check_intersections output

roux.lib.df.groupby_filter_fast(df1, col, fun, how, coff)

   TODOs: deprecate if *pandas.core.groupby.DataFrameGroupBy.filter*
   is faster.

roux.lib.df.groupby_sort_values(df, col_groupby, col_sortby, subset=None, col_subset=None, func='mean', ascending=True)

class roux.lib.df.log(pandas_obj)

   Bases: "object"

   TODOs: create the attr using strings e.g. setattr import inspect
   fun=inspect.currentframe().f_code.co_name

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

roux.lib.df.log_apply(df, fun, *args, **kwargs)

roux.lib.df.log_shape_change(d1, fun='')

roux.lib.df.lower_columns(df, **kws)

roux.lib.df.make_ids(df, cols, ids_have_equal_length=True, sep='--', sort=False)

roux.lib.df.make_ids_sorted(df, cols, ids_have_equal_length, sep='--', sort=True)

roux.lib.df.map_ids(df, df2, colgroupby, col_mergeon, order_subsets=None, **kws_merge)

   Parameters:
      * **df** -- target

      * **df2** -- sources. labels in colgroupby

roux.lib.df.melt_paired(df, cols_index=None, suffixes=None, cols_value=None)

   Completely/partially melt paired dataframe.

   Partial melt melts selected columns *cols_value*.

   cols_value=['value1','value2'], suffixes=['gene1','gene2'],

roux.lib.df.meltlistvalues(df, collist, rowsep=None)

   for merging dfs with names with df with synonymns param colsyn: col
   containing tuples of synonymns

roux.lib.df.ranges_to_boolean(df2)

roux.lib.df.renameby_replace(df, replaces, ignore=True, **kws)

roux.lib.df.reverse_ids(df, col, colonly=None, fast=False)

   Parameters:
      * **col** -- ids

      * **colonly** -- e.g. sorted

roux.lib.df.reverse_ids_(x)

roux.lib.df.sort_columns_by_values(df, cols_sortby=['mutation gene1', 'mutation gene2'], suffixes=['gene1', 'gene2'])

   sorts in ascending order.  *sorted* means values are sorted because
   gene1>gene2.

roux.lib.df.sort_values_groupby(df, col_groupby, col_sortby, subset=None, col_subset=None, func='mean', ascending=True)

roux.lib.df.sort_valuesby_list(df1, by, cats, **kws)

roux.lib.df.split_ids(df1, col, sep='--')

roux.lib.df.split_rows(df, collist, rowsep=None)

   for merging dfs with names with df with synonymns param colsyn: col
   containing tuples of synonymns

roux.lib.df.subset_cols_by_cutoffs(df, col2cutoffs, quantile=False, outdf=False, fast=False, test=False)

roux.lib.df.swap_paired_cols(df_, suffixes=['gene1', 'gene2'])

roux.lib.df.to_cat(ds1, cats, ordered=True)

   Series op.

roux.lib.df.to_map_binary(df, colgroupby=None, colvalue=None)

   linear mappings to binary map no mappings -> False

roux.lib.df.validate_dense(df01, subset=None, duplicates=True, na=True, message=None)


roux.lib.dfs module
===================

io_df -> io_dfs -> io_files

dtypes 'b'       boolean 'i'       (signed) integer 'u'       unsigned
integer 'f'       floating-point 'c'       complex-floating point 'O'
(Python) objects 'S', 'a'  (byte-)string 'U'       Unicode 'V'
raw data (void)

roux.lib.dfs.filter_dfs(dfs, cols, how='inner')

roux.lib.dfs.merge_dfs(dfs, **params_merge)

roux.lib.dfs.merge_dfs_auto(dfs, how='left', suffixes=['', '_'], test=False, fast=False, drop_duplicates=True, sort=True, **params_merge)

roux.lib.dfs.merge_paired(df1, df2, left_ons, right_on, common=[], right_ons_common=[], how='inner', validates=['1:1', '1:1'], suffixes=None, test=False, verb=True, **kws)

   how='inner', left_ons=['gene id gene1','gene id gene2'], # suffixed
   common='sample id', # not suffixed right_on='gene id', # to be
   suffixed right_ons_common=[], # not to be suffixed

roux.lib.dfs.merge_subset(df, colsubset, subset, cols_value, on, how='left', suffixes=['', '.1'], **kws_merge)

   merge a subset from a linear df, sideways


roux.lib.dict module
====================

roux.lib.dict.convert_tuplekeys2nested(d1)

roux.lib.dict.flip_dict(d)

roux.lib.dict.groupby_value(d)

roux.lib.dict.head_dict(d, lines=5)

roux.lib.dict.merge_dict_values(l, test=False)

roux.lib.dict.merge_dicts(l)

roux.lib.dict.pprint_dict(d, indent=0)

   thanks to https://stackoverflow.com/a/3229493/3521099

roux.lib.dict.read_dict(p, fmt='', **kws)

roux.lib.dict.read_json(path_to_file, encoding=None)

roux.lib.dict.read_pickle(p)

roux.lib.dict.read_yaml(p)

roux.lib.dict.sort_dict(d1, by=1, ascending=True)

roux.lib.dict.to_dict(d, p, **kws)

roux.lib.dict.to_json(data, p)

roux.lib.dict.to_yaml(d, p, **kws)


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

roux.lib.io.apply_on_paths(ps, func, replaces_outp=None, path=None, replaces_index=None, drop_index=True, colindex='path', filter_rows=None, fast=False, progress_bar=True, params={}, dbug=False, test1=False, kws_read_table={}, **kws)

   Parameters:
      **func** --

   def apply_(p,outd='data/data_analysed',force=False):
      outp=f"{outd}/{basenamenoext(p)}.pqt' if exists(outp) and not
      force:

         return

      df01=read_table(p)

   apply_on_paths( ps=glob("data/data_analysed/>>*<<"), func=apply_,
   outd="data/data_analysed/", force=True, fast=False, read_path=True,
   ) :params path: tuple (colindex,replaces_index) :param
   replaces_outp: to genrate outp :param replaces_index: to replace
   (e.g. dirname) in p :param colindex: column containing path

roux.lib.io.backup(p, outd, versioned=False, suffix='', zipped=False, test=True, no_test=False)

   * create version dir in outd
        1. move ps to version (time) dir with common parents till the
           level of the version dir

        2. zip or not

   TODOs: chain to if exists and force

   trash dirs
      find and move/zip "find -regex .*/_.*" "find -regex .*/test.*"

roux.lib.io.cat(ps, outp)

   Concatenate text files.

roux.lib.io.check_chunks(outd, col, plot=True)

roux.lib.io.download(url, path=None, outd='data/database', force=False)

roux.lib.io.get_download_date(path)

roux.lib.io.get_encoding(p)

   Get encoding of a file.

roux.lib.io.get_logp(ps)

roux.lib.io.get_path(p)

roux.lib.io.get_version(suffix='')

roux.lib.io.post_read_table(df1, clean, tables, verbose=True, **kws_clean)

roux.lib.io.pqt2tsv(p)

roux.lib.io.read_excel(p, sheet_name=None, to_dict=False, kws_cloud={}, **params)

roux.lib.io.read_ps(ps, test=True)

roux.lib.io.read_table(p, params={}, ext=None, test=False, filterby_time=None, clean=True, check_paths=True, kws_clean={}, kws_cloud={}, tables=1, verbose=True, **kws_read_tables)

      param replaces_index:
         'basenamenoext' if path to basename

      param params['columns']:
         columns to read

      #read many :param drop_index: (True) :param colindex: ('path')
      :param replaces_index: str|dict|fun 'decimal':'.'

      examples: 1. Specific columns only: params=dict(columns=list)

      2. s='.vcf|vcf.gz' read_table(p,

         params_read_csv=dict( #compression='gzip', sep='
         ',comment='#',header=None, names=replacemany(get_header(path
         ,comment='#',lineno=-1),['#','

   '],'').split('  '))
         )

      TODOs: 1. deprecate params_read_csv

         if len(params_read_csv.keys())!=0:
            params=params_read_csv.copy()

roux.lib.io.read_tables(ps, fast=False, filterby_time=None, drop_index=True, to_dict=False, params={}, tables=None, **kws_apply_on_paths)

   Parameters:
      **ps** -- list

   TODO:
      info: creation dates of the newest and the oldest files.

roux.lib.io.read_url(url)

   Read text from a url.

roux.lib.io.read_zip(p, file_open=None, fun_read=None)

roux.lib.io.to_excel(sheetname2df, datap, append=False, **kws)

roux.lib.io.to_manytables(df, p, colgroupby, fmt='', ignore=False, **kws_get_chunks)

   Params colvalue:
      if colgroupby=='chunk'

   Params fmt:
      if '=' column names in the folder name e.g. col1=True

   TODOs: 1. fmt='=' by default.

roux.lib.io.to_outp(ps, outd=None, outp=None, suffix='')

roux.lib.io.to_pathtable(p)

   temporary back_compatible TODOs: 1. deprecate

roux.lib.io.to_table(df, p, colgroupby=None, test=False, **kws)

roux.lib.io.to_table_pqt(df, p, engine='fastparquet', compression='gzip', **kws_pqt)

roux.lib.io.to_zip(p, outp=None, fmt='zip')

roux.lib.io.tsv2pqt(p)

roux.lib.io.version(p, outd=None, **kws)


roux.lib.seq module
===================

roux.lib.seq.aai2nti(i)

   # nt index is 0-based # aa index is 1-based # test  #
   dict(zip(range(1,60),[aai2nti(i) for i in range(1,60)]))

roux.lib.seq.aathreeletters2one(s)

roux.lib.seq.align(s1, s2, test=False, seqfmt='dna', psm=None, pmm=None, pgo=None, pge=None, matrix=None, outscore=False)

   Creates pairwise local alignment between seqeunces. Get the
   visualization and alignment scores. :param s1: seqeunce 1 :param
   s2: seqeunce 2

   REF: http://biopython.org/DIST/docs/api/Bio.pairwise2-module.html
   The match parameters are:

   CODE  DESCRIPTION x     No parameters. Identical characters have
   score of 1, otherwise 0. m     A match score is the score of
   identical chars, otherwise mismatch

      score.

   d     A dictionary returns the score of any pair of characters. c
   A callback function returns scores. The gap penalty parameters are:

   CODE  DESCRIPTION x     No gap penalties. s     Same open and
   extend gap penalties for both sequences. d     The sequences have
   different open and extend gap penalties. c     A callback function
   returns the gap penalties.   -- DNA:  localms:
   psm=2,pmm=0.5,pgo=-3,pge=-1): Protein: http://resources.qiagenbioi
   nformatics.com/manuals/clcgenomicsworkbench/650/Use_scoring_matric
   es.html

roux.lib.seq.align_global(seq1, seq2, test=False)

roux.lib.seq.atgcRatio(x, seqtype)

roux.lib.seq.bedids2bed(df, col_genomeocoord)

roux.lib.seq.cumulativeSkew(x, seqtype)

roux.lib.seq.dedup_fasta(fap, faoutp=None)

roux.lib.seq.diDiKGap(x, g, m4)

roux.lib.seq.diMonoKGap(x, g, m3)

roux.lib.seq.diTriKGap(x, g, m5)

roux.lib.seq.fa2df(alignedfastap, ids2cols=False)

roux.lib.seq.fap2id2seq(fap)

roux.lib.seq.gcContent(x, seqtype)

roux.lib.seq.genomeocoords2bed(df, col_genomeocoord)

roux.lib.seq.genomeocoords2sections(genomecoord)

roux.lib.seq.get_align_metrics(alignments, outscore=False, test=False)

roux.lib.seq.get_seq_feats(X, cfg)

   cfg={'seqtype':'DNA', 'kTuple':3,

      'g':5,} # kGap

roux.lib.seq.gffatributes2ids(s)

   Deconvolutes ids from *attributes* column in GFF3 to seprate
   columns. :param s: attribute string. :returns: tuple of ids

roux.lib.seq.hamming_distance(s1, s2)

   Return the Hamming distance between equal-length sequences

roux.lib.seq.ids2seqs2fasta(ids2seqs, fastap)

roux.lib.seq.kmers(seq, k)

roux.lib.seq.monoDiKGap(x, g, m3)

roux.lib.seq.monoMonoKGap(x, g, m2)

   AA      0-gap (2-mer) A_A     1-gap A__A    2-gap A___A   3-gap
   A____A  4-gap

roux.lib.seq.monoTriKGap(x, g, m4)

roux.lib.seq.process_fasta(infap, outfap, deff, deff_params)

roux.lib.seq.pseudoKNC(x, kTuple, elements)

roux.lib.seq.read_fasta(fap, key_type='id', duplicates=False)

roux.lib.seq.reverse_complement(s)

roux.lib.seq.reverse_complement_multintseq(seq, nt2complement)

roux.lib.seq.reverse_complement_multintseqreg(seq, multint2regcomplement, nt2complement)

roux.lib.seq.seq_with_substitution(record, pos, sub, test=False)

roux.lib.seq.str2seq(s, prt=False)

roux.lib.seq.to_fasta(ids2seqs, fastap)

roux.lib.seq.translate(dnaseq, fmtout=<class 'str'>, tax_id=None)

   Translates a DNA seqeunce :param dnaseq: DNA sequence :param
   fmtout: format of output sequence

roux.lib.seq.triDiKGap(x, g, m5)

roux.lib.seq.triMonoKGap(x, g, m4)

roux.lib.seq.zCurve(x, seqtype)


roux.lib.set module
===================

roux.lib.set.bools2intervals(v)

roux.lib.set.compare_lists_jaccard(dn2list, jaccard=False, count=True, fast=False, test=False)

   TODO: feed as an estimator to df.corr() TODO: way to fill up the
   symetric half of the adjacency matrix

roux.lib.set.dfbool2intervals(df, colbool)

   ds contains bool values

roux.lib.set.difference(l1, l2)

roux.lib.set.dropna(x)

roux.lib.set.flatten(l)

roux.lib.set.get_alt(l1, s)

roux.lib.set.get_windows(a, size=None, overlap=None, segments=None, overlap_fraction=None, stretch_last=False, out_ranges=True)

   Parameters:
      **out_ranges** -- ranges if True else positions.

   Notes: int gives floor.

roux.lib.set.group_list_bylen(l, length)

roux.lib.set.intersection(l)

roux.lib.set.intersections(dn2list, jaccard=False, count=True, fast=False, test=False)

   TODO: feed as an estimator to df.corr() TODO: way to fill up the
   symetric half of the adjacency matrix

roux.lib.set.jaccard_index(l1, l2)

roux.lib.set.jaccard_index_df(df)

roux.lib.set.jaccard_index_dict(dn2list, jaccard=True, count=False, fast=False, test=False)

roux.lib.set.list2intersection(l)

roux.lib.set.list2str(x)

roux.lib.set.list2union(l)

roux.lib.set.list_value_counts(l)

roux.lib.set.merge_unique_dropna(l)

roux.lib.set.nintersection(l)

roux.lib.set.nunion(l)

roux.lib.set.nunique(l, **kws)

roux.lib.set.range_overlap(l1, l2)

roux.lib.set.rankwithlist(l, lwith, test=False)

   rank l wrt lwith

roux.lib.set.sort_list_by_list(l, byl)

roux.lib.set.to_list(l1, p)

roux.lib.set.tuple2str(tup, sep='; ')

roux.lib.set.union(l)

roux.lib.set.unique(l)

roux.lib.set.unique_dropna(l)

roux.lib.set.unique_dropna_str(l, sep='; ')

roux.lib.set.unique_str(l1)


roux.lib.str module
===================


"io_strs"
---------

roux.lib.str.align(s1, s2, prefix=False, suffix=False, common=True)

   test: [ get_prefix(source,target,common=False),
   get_prefix(source,target,common=True),
   get_suffix(source,target,common=False),
   get_suffix(source,target,common=True),]

roux.lib.str.bracket(s, sbracket)

roux.lib.str.byte2str(b)

roux.lib.str.convertstr2format(col, form)

   Convert input string to input regex (*form*).

   Parameters:
      * **col** -- input string.

      * **form** -- eg. for hdf5: *"^[a-zA-Z_][a-zA-Z0-9_]*$"*

roux.lib.str.decode(obscured, out=None, **kws)

roux.lib.str.dict2str(d1, sep=';', sep2='=')

roux.lib.str.encode(data, **kws)

roux.lib.str.findall(s, substring, outends=False, outstrs=False, suffixlen=0)

roux.lib.str.get_bracket(s, l='(', r=')')

roux.lib.str.get_fix(s1, s2, **kws)

roux.lib.str.get_prefix(s1, s2, common=True, clean=True)

roux.lib.str.get_suffix(s1, s2, common=True, clean=True)

roux.lib.str.getall_fillers(s, leftmarker='{', rightmarker='}', leftoff=0, rightoff=0)

roux.lib.str.isstrallowed(s, form)

   Checks is input string conforms to input regex (*form*).

   Parameters:
      * **s** -- input string.

      * **form** -- eg. for hdf5: *"^[a-zA-Z_][a-zA-Z0-9_]*$"*

roux.lib.str.linebreaker(i, break_pt=16, sep=' ')

   used for adding labels in plots.

   Parameters:
      * **l** -- list of strings

      * **break_pt** -- number, insert new line after this many
        letters

roux.lib.str.list2ranges(l)

roux.lib.str.make_pathable_string(s, replacewith='_')

   Removes symbols from a string to be compatible with directory
   structure.

   Parameters:
      **s** -- string

roux.lib.str.normalisestr(s)

roux.lib.str.num2str(num, magnitude=False, coff=10000, decimals=0)

   TODOs 1. ~ if magnitude else not

roux.lib.str.remove_accents_df(df)

roux.lib.str.removesuffix(s1, suffix)

   TODOS:  deprecate in py>39 use .removesuffix() instead.

roux.lib.str.replace_many(s, replaces, replacewith='', ignore=False)

roux.lib.str.replacebyposition(s, i, replaceby)

roux.lib.str.replacelist(l, replaces, replacewith='')

roux.lib.str.replacemany(s, replaces, replacewith='', ignore=False)

roux.lib.str.s2re(s, ss2re)

roux.lib.str.splitlabel(label, splitby=' ', ctrl='__')

   used for adding labels in plots.

   Parameters:
      * **label** -- string

      * **splitby** -- string split the label by this character/string

      * **ctrl** -- string, marker that denotes a control condition

roux.lib.str.str2dict(s, sep=';', sep_equal='=')

   thanks to https://stackoverflow.com/a/186873/3521099

roux.lib.str.str2num(s)

roux.lib.str.str2tiles(s, tilelen=10, test=False)

roux.lib.str.str2urlformat(s)

roux.lib.str.str_ranges2list(s, func=<class 'int'>, range_marker='-', sep=',', replace=['[', ']'])

roux.lib.str.str_split(strng, sep, pos)

   https://stackoverflow.com/a/52008134/3521099

roux.lib.str.strlist2one(l, label='')

roux.lib.str.tuple2str(tup, sep=' ')


roux.lib.sys module
===================

io_sys -> io_files

roux.lib.sys.basenamenoext(p)

roux.lib.sys.create_symlink(p, outp, test=False)

roux.lib.sys.get_all_subpaths(d='.', include_directories=False)

   Get all the subpaths (folders and files) from a path.

roux.lib.sys.get_datetime(outstr=True)

roux.lib.sys.get_deps(cfg=None, deps=[])

roux.lib.sys.get_env(env_name)

roux.lib.sys.get_excecution_location(depth=1)

roux.lib.sys.get_logger(program='program', argv=None, level=None, dp=None)

roux.lib.sys.get_time()

   Gets current time in a form of a formated string. Used in logger
   function.

roux.lib.sys.input_binary(q)

roux.lib.sys.is_interactive()

   Check if the UI is interactive e.g. jupyter or command line.

roux.lib.sys.is_interactive_notebook()

      Check if the UI is interactive e.g. jupyter or command line.

      difference in sys.module of notebook and shell
      'IPython.core.completerlib',

         'IPython.core.payloadpage', 'IPython.utils.tokenutil',
         '_sysconfigdata_m_linux_x86_64-linux-gnu', 'faulthandler',
         'imp', 'ipykernel.codeutil', 'ipykernel.datapub',
         'ipykernel.displayhook', 'ipykernel.heartbeat',
         'ipykernel.iostream', 'ipykernel.ipkernel',
         'ipykernel.kernelapp', 'ipykernel.parentpoller',
         'ipykernel.pickleutil', 'ipykernel.pylab',
         'ipykernel.pylab.backend_inline', 'ipykernel.pylab.config',
         'ipykernel.serialize', 'ipykernel.zmqshell', 'storemagic'

      # code from roux.global_imports import * import sys with
      open('notebook.txt','w') as f:

         f.write('

   '.join(sys.modules))

      from roux.global_imports import * import sys with
      open('shell.txt','w') as f:

         f.write('

   '.join(sys.modules))
      set(open('notebook.txt','r').read().split('

   ')).difference(open('shell.txt','r').read().split(' '))

roux.lib.sys.makedirs(p, exist_ok=True, **kws)

roux.lib.sys.p2time(filename, time_type='m')

   Get the creation/modification dates of files.

roux.lib.sys.ps2time(ps, **kws_p2time)

roux.lib.sys.runbash(s1, env, test=False, **kws)

   TODOs: 1. logp 2. error ignoring

roux.lib.sys.runbash_tmp(s1, env, df1=None, inp='INPUT', input_type='df', output_type='path', tmp_infn='in.txt', tmp_outfn='out.txt', outp=None, force=False, test=False, **kws)

   Parameters:
      **df1** -- input dataframe to be saved as tsv


roux.lib.text module
====================

roux.lib.text.get_header(path, comment='#', lineno=None)

roux.lib.text.pdf_to_text(pdf_path, pages=None)

   This function extracts text from pdf file and return text as
   string. :param pdf_path: path to pdf file. :return: text string
   containing text of pdf.

roux.lib.text.read(p)

roux.lib.text.read_lines(p)


Module contents
===============

class roux.lib.rd(pandas_obj)

   Bases: "object"

   agg_bools(*args, **kwargs)

   aggcol_by_qbins(*args, **kwargs)

   apply_as_map(*args, **kwargs)

   assert_dense(*args, **kwargs)

   boolean_to_ranges(*args, **kwargs)

   check_duplicated(*args, **kwargs)

   check_inflation(*args, **kwargs)

   check_intersections(*args, **kwargs)

   check_mappings(*args, **kwargs)

   check_na(*args, **kwargs)

   check_na_percentage(*args, **kwargs)

   check_nunique(*args, **kwargs)

   clean(*args, **kwargs)

   clean_columns(*args, **kwargs)

   clean_compress(*args, **kwargs)

   colobj2str(*args, **kwargs)

   column_suffixes2multiindex(*args, **kwargs)

   compress(*args, **kwargs)

   dfmap2symmcolidx(*args, **kwargs)

   drop_constants(*args, **kwargs)

   drop_inflates(*args, **kwargs)

   drop_levelcol(*args, **kwargs)

   drop_unnamedcol(*args, **kwargs)

   dropby_patterns(*args, **kwargs)

   dropna_by_subset(*args, **kwargs)

   fill_diagonal(*args, **kwargs)

   fill_symmetricdf_across_diagonal(*args, **kwargs)

   fill_symmetricdf_indices(*args, **kwargs)

   filter_rows(*args, **kwargs)

   filterby_mappings(*args, **kwargs)

   flatten_columns(*args, **kwargs)

   get_bools(*args, **kwargs)

   get_chunks(*args, **kwargs)

   get_colsubset2stats(*args, **kwargs)

   get_constants(*args, **kwargs)

   get_diagonalvals(*args, **kwargs)

   get_groupby_columns(*args, **kwargs)

   get_intersectionsbysubsets(*args, **kwargs)

   get_mappings(*args, **kwargs)

   get_name(*args, **kwargs)

   get_offdiagonal_values(*args, **kwargs)

   groupby_filter_fast(*args, **kwargs)

   groupby_sort_values(*args, **kwargs)

   lower_columns(*args, **kwargs)

   make_ids(*args, **kwargs)

   make_ids_sorted(*args, **kwargs)

   map_ids(*args, **kwargs)

   melt_paired(*args, **kwargs)

   merge_paired(*args, **kwargs)

   ranges_to_boolean(*args, **kwargs)

   renameby_replace(*args, **kwargs)

   reverse_ids(*args, **kwargs)

   sort_columns_by_values(*args, **kwargs)

   sort_valuesby_list(*args, **kwargs)

   split_ids(*args, **kwargs)

   split_rows(*args, **kwargs)

   subset_cols_by_cutoffs(*args, **kwargs)

   swap_paired_cols(*args, **kwargs)

   to_dict(*args, **kwargs)

   to_map_binary(*args, **kwargs)

   validate_dense(*args, **kwargs)

roux.lib.to_class(cls)

   Ref:
   https://gist.github.com/mgarod/09aa9c3d8a52a980bd4d738e52e5b97a

roux.lib.to_rd(func)
