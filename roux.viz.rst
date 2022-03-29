roux.viz package
****************


Submodules
==========


roux.viz.annot module
=====================

roux.viz.annot.add_corner_labels(fig, pos, xoff=0, yoff=0, test=False, kw_text={})

roux.viz.annot.annot_boxplot(ax, dmetrics, xoffwithin=0.85, xoff=1.6, yoff=0, annotby='xs', position='top', test=False)

   Parameters:
      **dmetrics** -- hue in index, x in columns

   #todos #x|y off in % xmin,xmax=ax.get_xlim() (xmax-xmin)+(xmax-
   xmin)*0.35+xmin

roux.viz.annot.annot_contourf(colx, coly, colz, dplot, annot, ax=None, fig=None, vmin=0.2, vmax=1)

   annot can be none, dict,list like anything..

roux.viz.annot.annot_corners(labels, X, Y, ax, space=- 0.2, fontsize=18)

roux.viz.annot.annot_corr(x, y, method='spearman', **kws)

roux.viz.annot.annot_errorbar(ax, xdata, ydata, caps='  ', color='lightgray')

roux.viz.annot.annot_heatmap_boxes(ax, xy, width, height, fill=None, alpha=1, lw=1.1, ec='k', clip_on=False, scale_width=1, scale_height=1, xoff=0, yoff=0, **kws)

roux.viz.annot.annot_heatmap_text(ax, dannot, xoff=0, yoff=0, kws_text={}, annot_left='(', annot_right=')', annothalf='upper')

   kws_text={'marker','s','linewidth','facecolors','edgecolors'}

roux.viz.annot.annot_many(ax, df, axis2col, colannot, colcolor=None, color_annot='k', color_line='gray', axis2cutoffs={'x': None, 'y': None}, xoff_bend=0.1, xoff_annot=0.05, off_axes=1, test=False)

roux.viz.annot.annot_side(ax, df1, colx, coly, cols, loc='right', annot_count_max=5, invert_xaxis=False, offx3=0.15, offymin=0.1, offymax=0.9, break_pt=25, length_axhline=3, zorder=1, color='gray', kws_line={}, **kws_text)

roux.viz.annot.annot_subsets(dplot, colx, colsubsets, off_ylim=1.2, params_scatter={'alpha': 0.1, 'marker': '|', 'zorder': 2}, cmap='tab10', ax=None)

roux.viz.annot.confidence_ellipse(x, y, ax, n_std=3.0, facecolor='none', **kwargs)

   Create a plot of the covariance confidence ellipse of *x* and *y*.

   Parameters:
      * **x** (*array-like**, **shape** (**n**, **)*) -- Input data.

      * **y** (*array-like**, **shape** (**n**, **)*) -- Input data.

      * **ax** (*matplotlib.axes.Axes*) -- The axes object to draw the
        ellipse into.

      * **n_std** (*float*) -- The number of standard deviations to
        determine the ellipse's radiuses.

      * ****kwargs** -- Forwarded to *~matplotlib.patches.Ellipse*

   Returns:
      * *matplotlib.patches.Ellipse*

      * *Ref*

      * **1. https** (*//matplotlib.org/devdocs/gallery/statistics/co
        nfidence_ellipse.html*)

roux.viz.annot.dfannot2color(df, colannot, cmap='Spectral', renamecol=True, test=False)

roux.viz.annot.get_circled_digit(i)

roux.viz.annot.get_dmetrics(df, metricsby, colx, coly, colhue, xs, hues, alternative, test=False)

roux.viz.annot.perc_label(a, b=None, bracket=True)

roux.viz.annot.pval2annot(pval, alternative=None, alpha=None, fmt='*', linebreak=False, q=False)

   fmt: >>*<<>>|<|<<'num'

roux.viz.annot.pval2stars(pval, alternative)


roux.viz.arrange module
=======================


roux.viz.ax_ module
===================

roux.viz.ax_.append_legends(ax, labels, handles, **kws)

roux.viz.ax_.axvmetrics(ax, ds, label='', stat='mean std', color='#D3D3D3', alpha=0.1)

roux.viz.ax_.color_ax(ax, c)

roux.viz.ax_.color_ticklabels(ax, ticklabel2color, axis='y')

roux.viz.ax_.format_ticklabels(ax, axes=['x', 'y'], n=None, fmt=None, font='DejaVu Sans Mono')

   TODO: include color_ticklabels

roux.viz.ax_.get_axlims(ax)

roux.viz.ax_.get_axlimsby_data(X, Y, off=0.2, equal=False)

roux.viz.ax_.get_line_cap_length(ax, linewidth)

roux.viz.ax_.get_logo_ax(ax, size=0.5, bbox_to_anchor=None, loc=1, axes_kwargs={'zorder': - 1})

roux.viz.ax_.get_subplot_dimentions(ax=None)

   Calculate the aspect ratio of an axes boundary/frame

roux.viz.ax_.get_ticklabel2position(ax, axis='x')

roux.viz.ax_.grid(ax, axis=None)

roux.viz.ax_.rename_legends(ax, replaces, **kws_legend)

roux.viz.ax_.rename_ticklabels(ax, axis, rename=None, replace=None, ignore=False)

roux.viz.ax_.reset_legend_colors(ax)

roux.viz.ax_.set_(ax, test=False, **kws)

roux.viz.ax_.set_axlims(ax, off, axes=['x', 'y'])

   TODOs use ax.margins

roux.viz.ax_.set_colorbar(fig, ax, ax_pc, label, bbox_to_anchor=(0.05, 0.5, 1, 0.45), orientation='vertical')

roux.viz.ax_.set_equallim(ax, diagonal=False, difference=None, **kws_format_ticklabels)

roux.viz.ax_.set_label(x, y, s, ax, ha='left', va='top', title=False, **kws)

roux.viz.ax_.set_label_colorbar(ax, label)

roux.viz.ax_.set_legend_custom(ax, legend2param, param='color', lw=1, marker='o', markerfacecolor=True, size=10, color='k', linestyle='', title_ha='center', frameon=True, **kws)

   # TODOS 1. differnet number of points for eachh entry

      from matplotlib.legend_handler import HandlerTuple l1, =
      plt.plot(-1, -1, lw=0, marker="o",

         markerfacecolor='k', markeredgecolor='k')

      l2, = plt.plot(-0.5, -1, lw=0, marker="o",
         markerfacecolor="none", markeredgecolor='k')

      plt.legend([(l1,), (l1, l2)], ["test 1", "test 2"],
            handler_map={tuple: HandlerTuple(2)}

         )

   Ref: https://matplotlib.org/stable/api/markers_api.html
   http://www.cis.jhu.edu/~shanest/mpt/js/mathjax/mathjax-
   dev/fonts/Tables/STIX/STIX/All/All.html

roux.viz.ax_.set_legend_lines(ax, legend2param, param='color', lw=1, color='k', params_legend={})

roux.viz.ax_.set_legends_merged(axs)

roux.viz.ax_.set_logo(imp, ax, size=0.5, bbox_to_anchor=None, loc=1, axes_kwargs={'zorder': - 1}, params_imshow={'alpha': 1, 'aspect': 'auto', 'interpolation': 'catrom'}, test=False, force=False)

   # fig, ax = plt.subplots() for figsize in [ #
   [4,3],[3,4],

         [4,3],[6,4],[8,6] ]:

      fig=plt.figure(figsize=figsize) ax=plt.subplot()
      ax.yaxis.tick_left() ax.tick_params(axis='y', colors='black',
      labelsize=15) ax.tick_params(axis='x', colors='black',
      labelsize=15) ax.grid(b=True, which='major', color='#D3D3D3',
      linestyle='-') ax.scatter([1,2,3,4,5],[8,4,3,2,1], alpha=1.0)
      elen2params={} elen2params['xlim']=ax.get_xlim()
      elen2params['ylim']=ax.get_ylim()
      set_logo(imp='logos/Scer.svg.png',ax=ax,test=False, #
      bbox_to_anchor=[1,1,0,0.13], #          size=0.5

         )

      plt.tight_layout()

roux.viz.ax_.set_logo_circle(ax=None, facecolor='white', edgecolor='gray', test=False)

roux.viz.ax_.set_logo_interaction(ax=None, colors=['b', 'b', 'b'], lw=5, linestyle='-')

roux.viz.ax_.set_logo_yeast(ax=None, color='orange', test=False)

roux.viz.ax_.set_logos(label, element2color, ax=None, test=False)

roux.viz.ax_.set_sizelegend(fig, ax, ax_pc, sizes, label, scatter_size_scale, xoff=0.05, bbox_to_anchor=(0, 0.2, 1, 0.4))

roux.viz.ax_.set_ticklabels_color(ax, ticklabel2color, axis='y')

roux.viz.ax_.set_ylabel(ax, s=None, x=- 0.1, y=1.02, xoff=0, yoff=0)

roux.viz.ax_.sort_legends(ax, sort_order=None, **kws)


roux.viz.bar module
===================

roux.viz.bar.plot_bar_serial(ax, d1, polygon=False, polygon_x2i=0, labelis=[], y=0, ylabel=None, off_arrowy=0.15, **kws_rectangle)

roux.viz.bar.plot_barh_stacked_percentage(df1, coly, colannot, color=None, yoff=0, ax=None)

   Parameters:
      * **dplot** -- values in rows sum to 100%

      * **coly** -- yticklabels, e.g. retained and dropped

      * **colannot** -- col to annot

roux.viz.bar.plot_barh_stacked_percentage_intersections(df0, colxbool='paralog', colybool='essential', colvalue='value', colid='gene id', colalt='singleton', coffgroup=0.95, colgroupby='tissue')

roux.viz.bar.plot_intersections(ds1, item_name=None, figsize=[4, 4], text_width=2, yorder=None, sort_by='cardinality', sort_categories_by=None, element_size=40, facecolor='gray', bari_annot=None, totals_bar=False, totals_text=True, intersections_ylabel=None, intersections_min=None, test=False, annot_text=False, set_ylabelx=- 0.25, set_ylabely=0.5, **kws)

   upset sort_by:{‘cardinality’, ‘degree’} If ‘cardinality’, subset
   are listed from largest to smallest. If ‘degree’, they are listed
   in order of the number of categories intersected.

   sort_categories_by:{‘cardinality’, None} Whether to sort the
   categories by total cardinality, or leave them in the provided
   order.

   Ref: https://upsetplot.readthedocs.io/en/stable/api.html

roux.viz.bar.plot_text(df1, xlabel='overlap %', ylabel='gene set name', cols='s', colannot='Q', offx=0, xmin=None, ax=None)

roux.viz.bar.plot_value_counts(df, col, logx=False, kws_hist={'bins': 10}, kws_bar={}, grid=False, axes=None, fig=None, hist=True)


roux.viz.colors module
======================

roux.viz.colors.append_cmap(cmap='Reds', color='#D3DDDC', cmap_min=0.2, cmap_max=0.8, ncolors=100, ncolors_min=1, ncolors_max=0)

   Ref: https://matplotlib.org/stable/tutorials/colors/colormap-
   manipulation.html

roux.viz.colors.get_cmap_subset(cmap, vmin=0.0, vmax=1.0, n=100)

roux.viz.colors.get_colors(shade='light', c1='r', bright=False, test=False)

roux.viz.colors.get_colors_default()

roux.viz.colors.get_ncolors(n, cmap='Spectral', ceil=False, test=False, N=20, out='hex', **kws_get_cmap_subset)

roux.viz.colors.get_val2color(ds, vmin=None, vmax=None, cmap='Reds')

roux.viz.colors.make_cmap(cs, N=20, **kws)

roux.viz.colors.mix_colors(d)

   Ref: https://stackoverflow.com/a/61488997/3521099

roux.viz.colors.plot_cmap(cs, title='')

roux.viz.colors.rgbfloat2int(rgb_float)

roux.viz.colors.saturate_color(color, alpha)

   Ref: https://stackoverflow.com/a/60562502/3521099


roux.viz.convert module
=======================

roux.viz.convert.convert(filep, outd=None, fmt='JPEG')

roux.viz.convert.svg2png(svgp, pngp=None, params={'dpi': 500, 'scale': 4}, force=False)

roux.viz.convert.svg_resize(svgp, svgoutp=None, scale=1.2, pad=200, test=False)

roux.viz.convert.vector2raster(plotp, dpi=500, alpha=False, trim=False, force=False, test=False)

   convert -density 300 -trim

roux.viz.convert.vectors2rasters(plotd, ext='svg')


roux.viz.diff module
====================

roux.viz.diff.plot_ranking(dplot, x, y, colgroup, estimator='min', **kws_ax)

roux.viz.diff.plot_stats_diff(df2, coly=None, cols_subset=None, colsorty=None, tests=['MWU test, FDR corrected', 'FE test, FDR corrected'], show_q=True, show_ns=True, ascending=False, palette=None, ax=None, fig=None, params_ax={}, alpha=None, legend_title=None, loc='upper left', bbox_to_anchor=(1, 0), **kws_pointplot)

   Parameters:
      * **df2** -- output of *get_stats*

      * **coly** -- unique

   TODOs: 1. plot raw data 2. ns on the right


roux.viz.dist module
====================

roux.viz.dist.hist_annot(dplot, colx, colssubsets=[], bins=100, subset_unclassified=True, cmap='Reds_r', ylimoff=1.2, ywithinoff=1.2, annotaslegend=True, annotn=True, params_scatter={'alpha': 0.1, 'marker': '|', 'zorder': 2}, xlim=None, ax=None)

roux.viz.dist.plot_dists(df1, x, y, colindex, hue=None, order=None, hue_order=None, kind='box', show_p=True, show_n=True, show_n_prefix='', offx_n=0, xlim=None, offx_pval=0.05, offy_pval=None, saturate_color_alpha=1.5, ax=None, kws_stats={}, **kws)

   TODOs: 1. show n 2. show pval 3. sort

roux.viz.dist.plot_gaussianmixture(g, x, n_clusters=2, ax=None, test=False)

roux.viz.dist.plot_normal(x)

roux.viz.dist.pointplot_groupbyedgecolor(data, ax=None, **kws_pointplot)

roux.viz.dist.pointplot_join_hues(df1, x, y, hue, hues, order, hue_order, dodge, cmap='Reds', ax=None, **kws_pointplot)


roux.viz.figure module
======================

roux.viz.figure.ax2plotp(ax, prefix='plot/plot_', suffix='', fmts=['png'])

   Parameters:
      **plotp** -- preffix

roux.viz.figure.fun2args(f, test=False)

roux.viz.figure.fun2df(f)

roux.viz.figure.fun2ps(fun, test=False)

roux.viz.figure.get_lines(logp='log_notebook.log', sep='# plot', test=False)

roux.viz.figure.get_plot_inputs(plotp, df1, kws_plot, outd)

roux.viz.figure.get_subplots(nrows, ncols, total=None)

roux.viz.figure.labelplots(fig, axes, xoff=0, yoff=0, params_alignment={}, params_text={'ha': 'right', 'size': 20, 'va': 'bottom'}, test=False)

roux.viz.figure.labelsubplots(axes, xoff=0, yoff=0, test=False, kw_text={'ha': 'right', 'size': 20, 'va': 'bottom'})

   oldy

roux.viz.figure.line2plotstr(line)

roux.viz.figure.log_code()

roux.viz.figure.read_plot(p, safe=False, **kws)

roux.viz.figure.savefig(plotp, tight_layout=True, bbox_inches=None, fmts=['png'], savepdf=False, normalise_path=True, replaces_plotp=None, dpi=500, force=True, kws_replace_many={}, **kws)

roux.viz.figure.savelegend(plotp, legend, expand=[- 5, - 5, 5, 5], **kws_savefig)

   Ref: https://stackoverflow.com/a/47749903/3521099

roux.viz.figure.scatter_overlap(ax, funs)

roux.viz.figure.to_plot(plotp, df1=None, kws_plot={}, logp='log_notebook.log', sep='# plot', validate=False, show_path=False, show_path_offy=0, force=True, test=False, **kws)

   saveplot( df1=pd.DataFrame(), logp='log_00_metaanalysis.log',
   plotp='plot/schem_organism_phylogeny.svg', sep='# plot',
   kws_plot=kws_plot, force=False, test=False,
   kws_plot_savefig={'tight_layout':True}, )

   TODOs 1. add docstring

roux.viz.figure.to_script(srcp, plotp, defn='plot_', s4='    ', test=False, **kws)

roux.viz.figure.update_kws_plot(kws_plot, kws_plotp, test=False)

   Params kws_plot:
      input

   Params kws_plot>>kws_plot_<<:
      saved


roux.viz.io module
==================

roux.viz.io.concat_images(ps, how='h', test=False, **kws_outp)

roux.viz.io.to_data(path)

roux.viz.io.to_gif(ps, outp, duration=200, loop=0, optimize=True)

   Ref: 1. https://pillow.readthedocs.io/en/stable/handbook/image-
   file-formats.html#gif 2.
   https://stackoverflow.com/a/57751793/3521099

roux.viz.io.to_montage(ps, layout, hspace=0, vspace=0, test=False, **kws_outp)


roux.viz.line module
====================

roux.viz.line.plot_connections(dplot, label2xy, colval='$r_{s}$', line_scale=40, legend_title='similarity', label2rename=None, element2color=None, xoff=0, yoff=0, rectangle={'height': 0.32, 'width': 0.2}, params_text={'ha': 'center', 'va': 'center'}, params_legend={'bbox_to_anchor': (1.1, 0.5), 'frameon': False, 'ncol': 1}, legend_elements=[], params_line={'alpha': 1}, ax=None, test=False)

roux.viz.line.plot_groupby_qbin(dplot, bins, colindex, colx, coly, colhue=None, ax=None, aggfunc=None, ticklabels_precision=1, **params_pointplot)

roux.viz.line.plot_kinetics(df1, x, y, hue, cmap='Reds_r', ax=None, test=False, kws_legend={}, **kws_set)

roux.viz.line.plot_mean_std(df, cols=['mean', 'min', 'max', '50%'], plotp=None)

roux.viz.line.plot_range(df00, colvalue, colindex, k, headsize=15, headcolor='lightgray', ax=None)

roux.viz.line.plot_summarystats(df, cols=['mean', 'min', 'max', '50%'], plotp=None, ax=None, value_name=None)


roux.viz.scatter module
=======================

roux.viz.scatter.annot_stats(dplot, colx, coly, colz, stat_method=[], bootstrapped=False, params_set_label={}, ax=None)

roux.viz.scatter.plot_circlify(dplot, circvar2col, threshold_side=0, ax=None, cmap_parent='binary', cmap_child='Reds')

roux.viz.scatter.plot_corr(dplot, x, y, ax=None, params_sns_regplot={}, params_ax={})

roux.viz.scatter.plot_qq(x)

roux.viz.scatter.plot_reg(d, xcol, ycol, textxy=[0.65, 1], scafmt='hexbin', method='spearman', pval=True, bootstrapped=False, trendline=False, trendline_lowess=False, cmap='Reds', vmax=10, cbar_label=None, title_stat=False, axscale_log=False, params_scatter={}, ax=None, plotp=None, plotsave=False)

roux.viz.scatter.plot_scatter(dplot, colx, coly, colz=None, kind='hexbin', trendline_method='poly', stat_method='spearman', bootstrapped=False, cmap='Reds', label_colorbar=None, gridsize=25, params_plot={}, params_plot_trendline={}, params_set_label={'x': 0, 'y': 1}, ax=None, **kws)

   trendline:['poly','lowess'] stat_method=['mlr',"spearman"],

roux.viz.scatter.plot_scatter_agg(dplot, colgroupby, colx, coly, params_errorbar={}, params_legend={'bbox_to_anchor': [1, 1], 'loc': 2}, ax=None)

roux.viz.scatter.plot_scatterbysubsets(df, colx, coly, colannot, ax=None, dfout=False, kws_dfannot2color={'cmap': 'spring'}, label_n=False, kws_scatter={}, annot2color=None, equallim=True, test=False)

roux.viz.scatter.plot_trendline(dplot, colx, coly, params_plot={'color': 'r', 'linestyle': 'solid', 'lw': 2}, poly=False, lowess=True, params_poly={'deg': 1}, params_lowess={'frac': 0.7, 'it': 5}, ax=None)

   TODO label with goodness of fit, r (y_hat vs y)


roux.viz.set module
===================

roux.viz.set.plot_bool(df4, xorder, yorder, xticklabel2x, yticklabel2y, xmin_strip, color='#A8A8A8', ax=None, test=False)

roux.viz.set.plot_enrichment(dplot, x, y, s, size=None, color=None, annots_side=5, coff_fdr=None, xlim=None, xlim_off=0.2, ylim=None, ax=None, break_pt=25, annot_coff_fdr=False, kws_annot={'annot_count_max': 5, 'loc': 'right', 'offx3': 0.15}, **kws_scatter)

roux.viz.set.plot_groups(d2, xticklabel2x, xmin_strip, color='#f55f5f', ax=None, test=False)

roux.viz.set.plot_intersections_groups(df1, yorder, d1, xlabel=None, xorder=None, figsize=[4, 4], exclude=[], xmin_strip=- 0.6, scale='linear', heights=[3, 2, 3], wspace=0.05, hspace=None, palette=['#f55f5f', '#A8A8A8'], test=False, dbug=False)

roux.viz.set.plot_latice(df1, xmin_strip=- 0.6, line=None, color='#A8A8A8', ax=None, test=False)

roux.viz.set.plot_sets(df6, yorder, scale='linear', ax=None, test=False, **kws)

   counts per sets.

roux.viz.set.plot_subsets(df4, xorder, scale='linear', ax=None, test=False, **kws)

roux.viz.set.plot_venn(ds1, ax=None, figsize=[2.5, 2.5], show_n=True)


roux.viz.svg module
===================


Module contents
===============
