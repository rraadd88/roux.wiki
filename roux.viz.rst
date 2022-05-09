roux.viz package
****************


Submodules
==========


roux.viz.annot module
=====================

roux.viz.annot.annot_confusion_matrix(df_: pandas.core.frame.DataFrame, ax: Optional[matplotlib.axes._axes.Axes] = None, off: float = 0.5) -> matplotlib.axes._axes.Axes

   Annotate a confusion matrix.

   Parameters:
      * **df** (*pd.DataFrame*) -- input data.

      * **ax** (*plt.Axes**, **optional*) -- *plt.Axes* object.
        Defaults to None.

      * **off** (*float**, **optional*) -- offset. Defaults to 0.5.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.annot.annot_side(ax: matplotlib.axes._axes.Axes, df1: pandas.core.frame.DataFrame, colx: str, coly: str, cols: Optional[str] = None, hue: Optional[str] = None, loc: str = 'right', scatter=False, lines=True, text=True, invert_xaxis: bool = False, offx3: float = 0.15, offymin: float = 0.1, offymax: float = 0.9, break_pt: int = 25, length_axhline: float = 3, va: str = 'bottom', zorder: int = 1, color: str = 'gray', kws_line: dict = {}, kws_scatter: dict = {'alpha': 0.75, 'marker': '|', 's': 100, 'zorder': 2}, **kws_text) -> matplotlib.axes._axes.Axes

   Annot elements of the plots on the of the side plot.

   Parameters:
      * **df1** (*pd.DataFrame*) -- input data

      * **colx** (*str*) -- column with x values.

      * **coly** (*str*) -- column with y values.

      * **cols** (*str*) -- column with labels.

      * **hue** (*str*) -- column with colors of the labels.

      * **ax** (*plt.Axes**, **optional*) -- *plt.Axes* object.
        Defaults to None.

      * **loc** (*str**, **optional*) -- location. Defaults to
        'right'.

      * **invert_xaxis** (*bool**, **optional*) -- invert xaxis.
        Defaults to False.

      * **offx3** (*float**, **optional*) -- x-offset for bend
        position of the arrow. Defaults to 0.15.

      * **offymin** (*float**, **optional*) -- x-offset minimum.
        Defaults to 0.1.

      * **offymax** (*float**, **optional*) -- x-offset maximum.
        Defaults to 0.9.

      * **break_pt** (*int**, **optional*) -- break point of the
        labels. Defaults to 25.

      * **length_axhline** (*float**, **optional*) -- length of the
        horizontal line i.e. the "underline". Defaults to 3.

      * **zorder** (*int**, **optional*) -- z-order. Defaults to 1.

      * **color** (*str**, **optional*) -- color of the line. Defaults
        to 'gray'.

      * **kws_line** (*dict**, **optional*) -- parameters for
        formatting the line. Defaults to {}.

   Keyword Arguments:
      **kws** -- parameters provided to the *ax.text* function.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.annot.color_ax(ax: matplotlib.axes._axes.Axes, c: str, linewidth: Optional[float] = None) -> matplotlib.axes._axes.Axes

   Color border of *plt.Axes*.

   Parameters:
      * **ax** (*plt.Axes*) -- *plt.Axes* object.

      * **c** (*str*) -- color.

      * **linewidth** (*float**, **optional*) -- line width. Defaults
        to None.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.annot.confidence_ellipse(x, y, ax, n_std=3.0, facecolor='none', **kwargs)

   Create a plot of the covariance confidence ellipse of *x* and *y*.

   x, y : array-like, shape (n, )
      Input data.

   ax : matplotlib.axes.Axes
      The axes object to draw the ellipse into.

   n_std : float
      The number of standard deviations to determine the ellipse's
      radiuses.

   >>**<<kwargs
      Forwarded to *~matplotlib.patches.Ellipse*

   Return type:
      matplotlib.patches.Ellipse

   -[ References ]-

   https://matplotlib.org/3.5.0/gallery/statistics/confidence_ellipse
   .html

roux.viz.annot.get_logo_ax(ax: matplotlib.axes._axes.Axes, size: float = 0.5, bbox_to_anchor: Optional[list] = None, loc: str = 1, axes_kwargs: dict = {'zorder': - 1}) -> matplotlib.axes._axes.Axes

   Get *plt.Axes* for placing the logo.

   Parameters:
      * **ax** (*plt.Axes*) -- *plt.Axes* object.

      * **size** (*float**, **optional*) -- size of the subplot.
        Defaults to 0.5.

      * **bbox_to_anchor** (*list**, **optional*) -- location.
        Defaults to None.

      * **loc** (*str**, **optional*) -- location. Defaults to 1.

      * **axes_kwargs** (*_type_**, **optional*) -- parameters
        provided to *inset_axes*. Defaults to {'zorder':-1}.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.annot.set_label(s: str, ax: matplotlib.axes._axes.Axes, x: float = 0, y: float = 0, ha: str = 'left', va: str = 'top', loc=None, off_loc=0.01, title: bool = False, **kws) -> matplotlib.axes._axes.Axes

   Set label on a plot.

   Parameters:
      * **x** (*float*) -- x position.

      * **y** (*float*) -- y position.

      * **s** (*str*) -- label.

      * **ax** (*plt.Axes*) -- *plt.Axes* object.

      * **ha** (*str**, **optional*) -- horizontal alignment. Defaults
        to 'left'.

      * **va** (*str**, **optional*) -- vertical alignment. Defaults
        to 'top'.

      * **loc** (*int**, **optional*) -- location of the label.
        1:'upper right', 2:'upper left', 3:'lower left':3, 4:'lower
        right'

      * **offs_loc** (*tuple**,**optional*) -- x and y location
        offsets.

      * **title** (*bool**, **optional*) -- set as title. Defaults to
        False.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.annot.set_logo(imp: str, ax: matplotlib.axes._axes.Axes, size: float = 0.5, bbox_to_anchor: Optional[list] = None, loc: str = 1, axes_kwargs: dict = {'zorder': - 1}, params_imshow: dict = {'alpha': 1, 'aspect': 'auto', 'interpolation': 'catrom'}, test: bool = False, force: bool = False) -> matplotlib.axes._axes.Axes

   Set logo.

   Parameters:
      * **imp** (*str*) -- path to the logo file.

      * **ax** (*plt.Axes*) -- *plt.Axes* object.

      * **size** (*float**, **optional*) -- size of the subplot.
        Defaults to 0.5.

      * **bbox_to_anchor** (*list**, **optional*) -- location.
        Defaults to None.

      * **loc** (*str**, **optional*) -- location. Defaults to 1.

      * **axes_kwargs** (*_type_**, **optional*) -- parameters
        provided to *inset_axes*. Defaults to {'zorder':-1}.

      * **params_imshow** (*_type_**, **optional*) -- parameters
        provided to the *imshow* function. Defaults to
        {'aspect':'auto','alpha':1, 'interpolation':'catrom'}.

      * **test** (*bool**, **optional*) -- test mode. Defaults to
        False.

      * **force** (*bool**, **optional*) -- overwrite file. Defaults
        to False.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.annot.show_box(ax: matplotlib.axes._axes.Axes, xy: tuple, width: float, height: float, fill: Optional[str] = None, alpha: float = 1, lw: float = 1.1, ec: str = 'k', clip_on: bool = False, scale_width: float = 1, scale_height: float = 1, xoff: float = 0, yoff: float = 0, **kws) -> matplotlib.axes._axes.Axes

   Highlight sections of a plot e.g. heatmap by drawing boxes.

   Parameters:
      * **xy** (*tuple*) -- position of left, bottom corner of the
        box.

      * **width** (*float*) -- width.

      * **height** (*float*) -- height.

      * **ax** (*plt.Axes**, **optional*) -- *plt.Axes* object.
        Defaults to None.

      * **fill** (*str**, **optional*) -- fill the box with color.
        Defaults to None.

      * **alpha** (*float**, **optional*) -- alpha of color. Defaults
        to 1.

      * **lw** (*float**, **optional*) -- line width. Defaults to 1.1.

      * **ec** (*str**, **optional*) -- edge color. Defaults to 'k'.

      * **clip_on** (*bool**, **optional*) -- clip the boxes by the
        axis limit. Defaults to False.

      * **scale_width** (*float**, **optional*) -- scale width.
        Defaults to 1.

      * **scale_height** (*float**, **optional*) -- scale height.
        Defaults to 1.

      * **xoff** (*float**, **optional*) -- x-offset. Defaults to 0.

      * **yoff** (*float**, **optional*) -- y-offset. Defaults to 0.

   Keyword Arguments:
      **kws** -- parameters provided to the *Rectangle* function.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes


roux.viz.arrange module
=======================


roux.viz.ax_ module
===================

roux.viz.ax_.append_legends(ax: matplotlib.axes._axes.Axes, labels: list, handles: list, **kws) -> matplotlib.axes._axes.Axes

   Append to legends.

   Parameters:
      * **ax** (*plt.Axes*) -- *plt.Axes* object.

      * **labels** (*list*) -- labels.

      * **handles** (*list*) -- handles.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.ax_.color_ticklabels(ax: matplotlib.axes._axes.Axes, ticklabel2color: dict, axis: str = 'y') -> matplotlib.axes._axes.Axes

   Set colors to ticklabels.

   Parameters:
      * **ax** (*plt.Axes*) -- *plt.Axes* object.

      * **ticklabel2color** (*dict*) -- colors of the ticklabels.

      * **axis** (*str*) -- axis (x|y).

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.ax_.drop_duplicate_legend(ax, **kws)

roux.viz.ax_.format_ticklabels(ax: matplotlib.axes._axes.Axes, axes: tuple = ['x', 'y'], n: Optional[int] = None, fmt: Optional[str] = None, font: str = 'DejaVu Sans Mono') -> matplotlib.axes._axes.Axes

   format_ticklabels _summary_

   Parameters:
      * **ax** (*plt.Axes*) -- *plt.Axes* object.

      * **axes** (*tuple**, **optional*) -- axes. Defaults to
        ['x','y'].

      * **n** (*int**, **optional*) -- number of ticks. Defaults to
        None.

      * **fmt** (*str**, **optional*) -- format. Defaults to None.

      * **font** (*str**, **optional*) -- font. Defaults to 'DejaVu
        Sans Mono'.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

   TODOs:
      1. include color_ticklabels

roux.viz.ax_.get_axlims(ax: matplotlib.axes._axes.Axes) -> matplotlib.axes._axes.Axes

   Get axis limits.

   Parameters:
      **ax** (*plt.Axes*) -- *plt.Axes* object.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.ax_.get_axlimsby_data(X: pandas.core.series.Series, Y: pandas.core.series.Series, off: float = 0.2, equal: bool = False) -> matplotlib.axes._axes.Axes

   Infer axis limits from data.

   Parameters:
      * **X** (*pd.Series*) -- x values.

      * **Y** (*pd.Series*) -- y values.

      * **off** (*float**, **optional*) -- offsets. Defaults to 0.2.

      * **equal** (*bool**, **optional*) -- equal limits. Defaults to
        False.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.ax_.get_line_cap_length(ax: matplotlib.axes._axes.Axes, linewidth: float) -> matplotlib.axes._axes.Axes

   Get the line cap length.

   Parameters:
      * **ax** (*plt.Axes*) -- *plt.Axes* object

      * **linewidth** (*float*) -- width of the line.

   Returns:
      *plt.Axes* object

   Return type:
      plt.Axes

roux.viz.ax_.get_subplot_dimentions(ax=None)

   Calculate the aspect ratio of *plt.Axes*.

   Parameters:
      **ax** (*plt.Axes*) -- *plt.Axes* object

   Returns:
      *plt.Axes* object

   Return type:
      plt.Axes

   -[ References ]-

   https://github.com/matplotlib/matplotlib/issues/8013#issuecomment-
   285472404

roux.viz.ax_.get_ticklabel2position(ax: matplotlib.axes._axes.Axes, axis: str) -> matplotlib.axes._axes.Axes

   Get positions of the ticklabels.

   Parameters:
      * **ax** (*plt.Axes*) -- *plt.Axes* object.

      * **axis** (*str*) -- axis (x|y).

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.ax_.rename_labels(ax, d1)

roux.viz.ax_.rename_legends(ax: matplotlib.axes._axes.Axes, replaces: dict, **kws_legend) -> matplotlib.axes._axes.Axes

   Rename legends.

   Parameters:
      * **ax** (*plt.Axes*) -- *plt.Axes* object.

      * **replaces** (*dict*) -- _description_

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.ax_.rename_ticklabels(ax: matplotlib.axes._axes.Axes, axis: str, rename: Optional[dict] = None, replace: Optional[dict] = None, ignore: bool = False) -> matplotlib.axes._axes.Axes

   Rename the ticklabels.

   Parameters:
      * **ax** (*plt.Axes**, **optional*) -- *plt.Axes* object.
        Defaults to None.

      * **axis** (*str*) -- axis (x|y).

      * **rename** (*dict**, **optional*) -- replace strings. Defaults
        to None.

      * **replace** (*dict**, **optional*) -- replace sub-strings.
        Defaults to None.

      * **ignore** (*bool**, **optional*) -- ignore warnings. Defaults
        to False.

   Raises:
      **ValueError** -- either *rename* or *replace* should be
      provided.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.ax_.reset_legend_colors(ax)

   Reset legend colors.

   Parameters:
      **ax** (*plt.Axes*) -- *plt.Axes* object.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.ax_.set_(ax: matplotlib.axes._axes.Axes, test: bool = False, **kws) -> matplotlib.axes._axes.Axes

   Ser many axis parameters.

   Parameters:
      * **ax** (*plt.Axes*) -- *plt.Axes* object.

      * **test** (*bool**, **optional*) -- test mode. Defaults to
        False.

   Keyword Arguments:
      **kws** -- parameters provided to the *ax.set* function.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.ax_.set_axlims(ax: matplotlib.axes._axes.Axes, off: float, axes: list = ['x', 'y']) -> matplotlib.axes._axes.Axes

   Set axis limits.

   Parameters:
      * **ax** (*plt.Axes*) -- *plt.Axes* object.

      * **off** (*float*) -- offset.

      * **axes** (*list**, **optional*) -- axis name/s. Defaults to
        ['x','y'].

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.ax_.set_colorbar(fig: object, ax: matplotlib.axes._axes.Axes, ax_pc: matplotlib.axes._axes.Axes, label: str, bbox_to_anchor: tuple = (0.05, 0.5, 1, 0.45), orientation: str = 'vertical')

   Set colorbar.

   Parameters:
      * **fig** (*object*) -- figure object.

      * **ax** (*plt.Axes*) -- *plt.Axes* object.

      * **ax_pc** (*plt.Axes*) -- *plt.Axes* object for the colorbar.

      * **label** (*str*) -- label

      * **bbox_to_anchor** (*tuple**, **optional*) -- location.
        Defaults to (0.05, 0.5, 1, 0.45).

      * **orientation** (*str**, **optional*) -- orientation. Defaults
        to "vertical".

   Returns:
      figure object.

roux.viz.ax_.set_equallim(ax: matplotlib.axes._axes.Axes, diagonal: bool = False, difference: Optional[float] = None, **kws_format_ticklabels) -> matplotlib.axes._axes.Axes

   Set equal axis limits.

   Parameters:
      * **ax** (*plt.Axes*) -- *plt.Axes* object.

      * **diagonal** (*bool**, **optional*) -- show diagonal. Defaults
        to False.

      * **difference** (*float**, **optional*) -- difference from .
        Defaults to None.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.ax_.set_grids(ax: matplotlib.axes._axes.Axes, axis: Optional[str] = None) -> matplotlib.axes._axes.Axes

   Show grids.

   Parameters:
      * **ax** (*plt.Axes*) -- *plt.Axes* object.

      * **axis** (*str**, **optional*) -- axis name. Defaults to None.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.ax_.set_label_colorbar(ax: matplotlib.axes._axes.Axes, label: str) -> matplotlib.axes._axes.Axes

   Find colorbar and set label for it.

   Parameters:
      * **ax** (*plt.Axes*) -- *plt.Axes* object.

      * **label** (*str*) -- label.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.ax_.set_legend_custom(ax: matplotlib.axes._axes.Axes, legend2param: dict, param: str = 'color', lw: float = 1, marker: str = 'o', markerfacecolor: bool = True, size: float = 10, color: str = 'k', linestyle: str = '', title_ha: str = 'center', frameon: bool = True, **kws) -> matplotlib.axes._axes.Axes

   Set custom legends.

   Parameters:
      * **ax** (*plt.Axes*) -- *plt.Axes* object.

      * **legend2param** (*dict*) -- legend name to parameter to
        change e.g. name of the color.

      * **param** (*str**, **optional*) -- parameter to change.
        Defaults to 'color'.

      * **lw** (*float**, **optional*) -- line width. Defaults to 1.

      * **marker** (*str**, **optional*) -- marker type. Defaults to
        'o'.

      * **markerfacecolor** (*bool**, **optional*) -- marker face
        color. Defaults to True.

      * **size** (*float**, **optional*) -- size of the markers.
        Defaults to 10.

      * **color** (*str**, **optional*) -- color of the markers.
        Defaults to 'k'.

      * **linestyle** (*str**, **optional*) -- line style. Defaults to
        ''.

      * **title_ha** (*str**, **optional*) -- title horizontal
        alignment. Defaults to 'center'.

      * **frameon** (*bool**, **optional*) -- show frame. Defaults to
        True.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

   TODOs:
      1. differnet number of points for eachh entry

            from matplotlib.legend_handler import HandlerTuple l1, =
            plt.plot(-1, -1, lw=0, marker="o",

               markerfacecolor='k', markeredgecolor='k')

            l2, = plt.plot(-0.5, -1, lw=0, marker="o",
               markerfacecolor="none", markeredgecolor='k')

            plt.legend([(l1,), (l1, l2)], ["test 1", "test 2"],
               handler_map={tuple: HandlerTuple(2)} )

   -[ References ]-

   https://matplotlib.org/stable/api/markers_api.html
   http://www.cis.jhu.edu/~shanest/mpt/js/mathjax/mathjax-
   dev/fonts/Tables/STIX/STIX/All/All.html

roux.viz.ax_.set_legends_merged(axs)

   Reset legend colors.

   Parameters:
      **axs** (*list*) -- list of *plt.Axes* objects.

   Returns:
      first *plt.Axes* object in the list.

   Return type:
      plt.Axes

roux.viz.ax_.set_ticklabels_color(ax: matplotlib.axes._axes.Axes, ticklabel2color: dict, axis: str = 'y') -> matplotlib.axes._axes.Axes

   Set colors to ticklabels.

   Parameters:
      * **ax** (*plt.Axes*) -- *plt.Axes* object.

      * **ticklabel2color** (*dict*) -- colors of the ticklabels.

      * **axis** (*str*) -- axis (x|y).

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.ax_.set_ylabel(ax: matplotlib.axes._axes.Axes, s: Optional[str] = None, x: float = - 0.1, y: float = 1.02, xoff: float = 0, yoff: float = 0) -> matplotlib.axes._axes.Axes

   Set ylabel horizontal.

   Parameters:
      * **ax** (*plt.Axes*) -- *plt.Axes* object.

      * **s** (*str**, **optional*) -- ylabel. Defaults to None.

      * **x** (*float**, **optional*) -- x position. Defaults to -0.1.

      * **y** (*float**, **optional*) -- y position. Defaults to 1.02.

      * **xoff** (*float**, **optional*) -- x offset. Defaults to 0.

      * **yoff** (*float**, **optional*) -- y offset. Defaults to 0.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.ax_.sort_legends(ax: matplotlib.axes._axes.Axes, sort_order: Optional[list] = None, **kws) -> matplotlib.axes._axes.Axes

   Sort legends.

   Parameters:
      * **ax** (*plt.Axes*) -- *plt.Axes* object.

      * **sort_order** (*list**, **optional*) -- order of legends.
        Defaults to None.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.ax_.split_ticklabels(ax: matplotlib.axes._axes.Axes, sep: str = ' ') -> matplotlib.axes._axes.Axes

   Split ticklabels.

   Parameters:
      * **ax** (*plt.Axes*) -- *plt.Axes* object.

      * **sep** (*str**, **optional*) -- separator within the tick
        labels. Defaults to ' '.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes


roux.viz.bar module
===================

roux.viz.bar.plot_bar_serial(d1: dict, polygon: bool = False, polygon_x2i: float = 0, labelis: list = [], y: float = 0, ylabel: Optional[str] = None, off_arrowy: float = 0.15, kws_rectangle={'height': 0.5, 'linewidth': 1}, ax: Optional[matplotlib.axes._axes.Axes] = None) -> matplotlib.axes._axes.Axes

   Barplots with serial increase in resolution.

   Parameters:
      * **d1** (*dict*) -- dictionary with the data.

      * **polygon** (*bool**, **optional*) -- show polygon. Defaults
        to False.

      * **polygon_x2i** (*float**, **optional*) -- connect polygon to
        this subset. Defaults to 0.

      * **labelis** (*list**, **optional*) -- label these subsets.
        Defaults to [].

      * **y** (*float**, **optional*) -- y position. Defaults to 0.

      * **ylabel** (*str**, **optional*) -- y label. Defaults to None.

      * **off_arrowy** (*float**, **optional*) -- offset for the
        arrow. Defaults to 0.15.

      * **kws_rectangle** (*_type_**, **optional*) -- parameters
        provided to the *rectangle* function. Defaults to
        dict(height=0.5,linewidth=1).

      * **ax** (*plt.Axes**, **optional*) -- *plt.Axes* object.
        Defaults to None.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.bar.plot_barh(df1: pandas.core.frame.DataFrame, colx: str, coly: str, colannnotside: Optional[str] = None, x1: Optional[float] = None, offx: float = 0, ax: Optional[matplotlib.axes._axes.Axes] = None, **kws) -> matplotlib.axes._axes.Axes

   Plot horizontal bar plot with text on them.

   Parameters:
      * **df1** (*pd.DataFrame*) -- input data.

      * **colx** (*str*) -- x column.

      * **coly** (*str*) -- y column.

      * **colannnotside** (*str*) -- column with annotations to show
        on the right side of the plot.

      * **x1** (*float*) -- x position of the text.

      * **offx** (*float*) -- x-offset of x1, multiplier.

      * **color** (*str*) -- color of the bars.

      * **ax** (*plt.Axes**, **optional*) -- *plt.Axes* object.
        Defaults to None.

   Keyword Arguments:
      **kws** -- parameters provided to the *barh* function.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.bar.plot_barh_stacked_percentage(df1: pandas.core.frame.DataFrame, coly: str, colannot: str, color: Optional[str] = None, yoff: float = 0, ax: Optional[matplotlib.axes._axes.Axes] = None) -> matplotlib.axes._axes.Axes

   Plot horizontal stacked bar plot with percentages.

   Parameters:
      * **df1** (*pd.DataFrame*) -- input data. values in rows sum to
        100%.

      * **coly** (*str*) -- y column. yticklabels, e.g. retained and
        dropped.

      * **colannot** (*str*) -- column with annotations.

      * **color** (*str**, **optional*) -- color. Defaults to None.

      * **yoff** (*float**, **optional*) -- y-offset. Defaults to 0.

      * **ax** (*plt.Axes**, **optional*) -- *plt.Axes* object.
        Defaults to None.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.bar.plot_barh_stacked_percentage_intersections(df0: pandas.core.frame.DataFrame, colxbool: str, colybool: str, colvalue: str, colid: str, colalt: str, colgroupby: str, coffgroup: float = 0.95, ax: Optional[matplotlib.axes._axes.Axes] = None) -> matplotlib.axes._axes.Axes

   Plot horizontal stacked bar plot with percentages and intesections.

   Parameters:
      * **df0** (*pd.DataFrame*) -- input data.

      * **colxbool** (*str*) -- x column.

      * **colybool** (*str*) -- y column.

      * **colvalue** (*str*) -- column with the values.

      * **colid** (*str*) -- column with ids.

      * **colalt** (*str*) -- column with the alternative subset.

      * **colgroupby** (*str*) -- column with groups.

      * **coffgroup** (*float**, **optional*) -- cut-off between the
        groups. Defaults to 0.95.

      * **ax** (*plt.Axes**, **optional*) -- *plt.Axes* object.
        Defaults to None.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

   -[ Examples ]-

   Parameters:
      colxbool='paralog', colybool='essential', colvalue='value',
      colid='gene id', colalt='singleton', coffgroup=0.95,
      colgroupby='tissue',

roux.viz.bar.plot_value_counts(df: pandas.core.frame.DataFrame, col: str, logx: bool = False, kws_hist: dict = {'bins': 10}, kws_bar: dict = {}, grid: bool = False, axes: Optional[list] = None, fig: Optional[object] = None, hist: bool = True)

   Plot pandas's *value_counts*.

   Parameters:
      * **df** (*pd.DataFrame*) -- input data *value_counts*.

      * **col** (*str*) -- column with counts.

      * **logx** (*bool**, **optional*) -- x-axis on log-scale.
        Defaults to False.

      * **kws_hist** (*_type_**, **optional*) -- parameters provided
        to the *hist* function. Defaults to {'bins':10}.

      * **kws_bar** (*dict**, **optional*) -- parameters provided to
        the *bar* function. Defaults to {}.

      * **grid** (*bool**, **optional*) -- show grids or not. Defaults
        to False.

      * **axes** (*list**, **optional*) -- list of *plt.axes*.
        Defaults to None.

      * **fig** (*object**, **optional*) -- figure object. Defaults to
        None.

      * **hist** (*bool**, **optional*) -- show histgram. Defaults to
        True.


roux.viz.colors module
======================

roux.viz.colors.append_cmap(cmap: str = 'Reds', color: str = '#D3DDDC', cmap_min: float = 0.2, cmap_max: float = 0.8, ncolors: int = 100, ncolors_min: int = 1, ncolors_max: int = 0)

   Append a color to colormap.

   Parameters:
      * **cmap** (*str**, **optional*) -- colormap. Defaults to
        'Reds'.

      * **color** (*str**, **optional*) -- color. Defaults to
        '#D3DDDC'.

      * **cmap_min** (*float**, **optional*) -- cmap_min. Defaults to
        0.2.

      * **cmap_max** (*float**, **optional*) -- cmap_max. Defaults to
        0.8.

      * **ncolors** (*int**, **optional*) -- number of colors.
        Defaults to 100.

      * **ncolors_min** (*int**, **optional*) -- number of colors
        minimum. Defaults to 1.

      * **ncolors_max** (*int**, **optional*) -- number of colors
        maximum. Defaults to 0.

   Returns:
      cmap.

   -[ References ]-

   https://matplotlib.org/stable/tutorials/colors/colormap-
   manipulation.html

roux.viz.colors.get_cmap_section(cmap, vmin: float = 0.0, vmax: float = 1.0, n: int = 100) -> object

   Get section of a colormap.

   Parameters:
      * **cmap** (*object**| **str*) -- colormap.

      * **vmin** (*float**, **optional*) -- minimum value. Defaults to
        0.0.

      * **vmax** (*float**, **optional*) -- maximum value. Defaults to
        1.0.

      * **n** (*int**, **optional*) -- resolution i.e. number of
        colors. Defaults to 100.

   Returns:
      cmap.

   Return type:
      object

roux.viz.colors.get_colors_default() -> list

   get default colors.

   Returns:
      colors.

   Return type:
      list

roux.viz.colors.get_ncolors(n: int, cmap: str = 'Spectral', ceil: bool = False, test: bool = False, N: int = 20, out: str = 'hex', **kws_get_cmap_section) -> list

   Get colors.

   Parameters:
      * **n** (*int*) -- number of colors to get.

      * **cmap** (*str**, **optional*) -- colormap. Defaults to
        'Spectral'.

      * **ceil** (*bool**, **optional*) -- ceil. Defaults to False.

      * **test** (*bool**, **optional*) -- test mode. Defaults to
        False.

      * **N** (*int**, **optional*) -- number of colors in the
        colormap. Defaults to 20.

      * **out** (*str**, **optional*) -- output. Defaults to 'hex'.

   Returns:
      colors.

   Return type:
      list

roux.viz.colors.get_val2color(ds: pandas.core.series.Series, vmin: Optional[float] = None, vmax: Optional[float] = None, cmap: str = 'Reds') -> dict

   Get color for a value.

   Parameters:
      * **ds** (*pd.Series*) -- values.

      * **vmin** (*float**, **optional*) -- minimum value. Defaults to
        None.

      * **vmax** (*float**, **optional*) -- maximum value. Defaults to
        None.

      * **cmap** (*str**, **optional*) -- colormap. Defaults to
        'Reds'.

   Returns:
      output.

   Return type:
      dict

roux.viz.colors.make_cmap(cs: list, N: int = 20, **kws)

   Create a colormap.

   Parameters:
      * **cs** (*list*) -- colors

      * **N** (*int**, **optional*) -- resolution i.e. number of
        colors. Defaults to 20.

   Returns:
      cmap.

roux.viz.colors.mix_colors(d: dict) -> str

   Mix colors.

   Parameters:
      **d** (*dict*) -- colors to alpha map.

   Returns:
      hex color.

   Return type:
      str

   -[ References ]-

   https://stackoverflow.com/a/61488997/3521099

roux.viz.colors.rgbfloat2int(rgb_float)

roux.viz.colors.saturate_color(color, alpha: float) -> object

   Saturate a color.

   Parameters:
      * **color** (*_type_*) --

      * **alpha** (*float*) -- alpha level.

   Returns:
      output.

   Return type:
      object

   -[ References ]-

   https://stackoverflow.com/a/60562502/3521099


roux.viz.convert module
=======================


roux.viz.diff module
====================


roux.viz.dist module
====================

roux.viz.dist.hist_annot(dplot: pandas.core.frame.DataFrame, colx: str, colssubsets: list = [], bins: int = 100, subset_unclassified: bool = True, cmap: str = 'hsv', ymin=None, ymax=None, ylimoff: float = 1, ywithinoff: float = 1.2, annotaslegend: bool = True, annotn: bool = True, params_scatter: dict = {'alpha': 0.1, 'marker': '|', 'zorder': 2}, xlim: Optional[tuple] = None, ax: Optional[matplotlib.axes._axes.Axes] = None, **kws) -> matplotlib.axes._axes.Axes

   Annoted histogram.

   Parameters:
      * **dplot** (*pd.DataFrame*) -- input dataframe.

      * **colx** (*str*) -- x column.

      * **colssubsets** (*list**, **optional*) -- columns indicating
        subsets. Defaults to [].

      * **bins** (*int**, **optional*) -- bins. Defaults to 100.

      * **subset_unclassified** (*bool**, **optional*) -- call non-
        annotated subset as 'unclassified'. Defaults to True.

      * **cmap** (*str**, **optional*) -- colormap. Defaults to
        'Reds_r'.

      * **ylimoff** (*float**, **optional*) -- y-offset for y-axis
        limit . Defaults to 1.2.

      * **ywithinoff** (*float**, **optional*) -- y-offset for the
        distance within labels. Defaults to 1.2.

      * **annotaslegend** (*bool**, **optional*) -- convert labels to
        legends. Defaults to True.

      * **annotn** (*bool**, **optional*) -- annotate sample sizes.
        Defaults to True.

      * **params_scatter** (*_type_**, **optional*) -- parameters of
        the scatter plot. Defaults to
        {'zorder':2,'alpha':0.1,'marker':'|'}.

      * **xlim** (*tuple**, **optional*) -- x-axis limits. Defaults to
        None.

      * **ax** (*plt.Axes**, **optional*) -- *plt.Axes* object.
        Defaults to None.

   Keyword Arguments:
      **kws** -- parameters provided to the *hist* function.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

   TODOs:
      For scatter, use *annot_side* with *loc='top'*.

roux.viz.dist.plot_dists(df1: pandas.core.frame.DataFrame, x: str, y: str, colindex: str, hue: Optional[str] = None, order: Optional[list] = None, hue_order: Optional[list] = None, kind: str = 'box', show_p: bool = True, show_n: bool = True, show_n_prefix: str = '', alternative: str = 'two-sided', offx_n: float = 0, xlim: Optional[tuple] = None, offx_pval: float = 0.05, offy_pval: Optional[float] = None, saturate_color_alpha: float = 1.5, ax: Optional[matplotlib.axes._axes.Axes] = None, test: bool = False, kws_stats: dict = {}, **kws) -> matplotlib.axes._axes.Axes

   Plot distributions.

   Parameters:
      * **df1** (*pd.DataFrame*) -- input data.

      * **x** (*str*) -- x column.

      * **y** (*str*) -- y column.

      * **colindex** (*str*) -- index column.

      * **hue** (*str**, **optional*) -- column with values to be
        encoded as hues. Defaults to None.

      * **order** (*list**, **optional*) -- order of categorical
        values. Defaults to None.

      * **hue_order** (*list**, **optional*) -- order of values to be
        encoded as hues. Defaults to None.

      * **kind** (*str**, **optional*) -- kind of distribution.
        Defaults to 'box'.

      * **show_p** (*bool**, **optional*) -- show p-values. Defaults
        to True.

      * **show_n** (*bool**, **optional*) -- show sample sizes.
        Defaults to True.

      * **show_n_prefix** (*str**, **optional*) -- show prefix of
        sample size label i.e. *n=*. Defaults to ''.

      * **offx_n** (*float**, **optional*) -- x-offset for the sample
        size label. Defaults to 0.

      * **xlim** (*tuple**, **optional*) -- x-axis limits. Defaults to
        None.

      * **offx_pval** (*float**, **optional*) -- x-offset for the
        p-value labels. Defaults to 0.05.

      * **offy_pval** (*float**, **optional*) -- y-offset for the
        p-value labels. Defaults to None.

      * **saturate_color_alpha** (*float**, **optional*) -- saturation
        of the color. Defaults to 1.5.

      * **ax** (*plt.Axes**, **optional*) -- *plt.Axes* object.
        Defaults to None.

      * **test** (*bool**, **optional*) -- test mode. Defaults to
        False.

      * **kws_stats** (*dict**, **optional*) -- parameters provided to
        the stat function. Defaults to {}.

   Keyword Arguments:
      **kws** -- parameters provided to the *seaborn* function.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

   TODOs:
      1. Sort categories.

      2. Change alpha of the boxplot rather than changing saturation
         of the swarmplot.

roux.viz.dist.plot_gmm(x: pandas.core.series.Series, coff: Optional[float] = None, mix_pdf: Optional[object] = None, two_pdfs: Optional[tuple] = None, weights: Optional[tuple] = None, n_clusters: int = 2, bins: int = 20, show_cutoff: bool = True, show_cutoff_line: bool = True, colors: list = ['gray', 'gray', 'lightgray'], out_coff: bool = False, hist: bool = True, test: bool = False, ax: Optional[matplotlib.axes._axes.Axes] = None, kws_axvline={'color': 'k'}, **kws) -> matplotlib.axes._axes.Axes

   Plot Gaussian mixture Models (GMMs).

   Parameters:
      * **x** (*pd.Series*) -- input vector.

      * **coff** (*float**, **optional*) -- intersection between two
        fitted distributions. Defaults to None.

      * **mix_pdf** (*object**, **optional*) -- Probability density
        function of the mixed distribution. Defaults to None.

      * **two_pdfs** (*tuple**, **optional*) -- Probability density
        functions of the separate distributions. Defaults to None.

      * **weights** (*tuple**, **optional*) -- weights of the
        individual distributions. Defaults to None.

      * **n_clusters** (*int**, **optional*) -- number of
        distributions. Defaults to 2.

      * **bins** (*int**, **optional*) -- bins. Defaults to 50.

      * **colors** (*list**, **optional*) -- colors of the invividual
        distributions and of the mixed one. Defaults to
        ['gray','gray','lightgray'].

      * **'gray'** --

      * **out_coff** (*bool**,**False*) -- return the cutoff. Defaults
        to False.

      * **hist** (*bool**, **optional*) -- show histogram. Defaults to
        True.

      * **test** (*bool**, **optional*) -- test mode. Defaults to
        False.

      * **ax** (*plt.Axes**, **optional*) -- *plt.Axes* object.
        Defaults to None.

   Keyword Arguments:
      * **kws** -- parameters provided to the *hist* function.

      * **kws_axvline** -- parameters provided to the *axvline*
        function.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.dist.plot_normal(x: pandas.core.series.Series, ax: Optional[matplotlib.axes._axes.Axes] = None) -> matplotlib.axes._axes.Axes

   Plot normal distribution.

   Parameters:
      * **x** (*pd.Series*) -- input vector.

      * **ax** (*plt.Axes**, **optional*) -- *plt.Axes* object.
        Defaults to None.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.dist.pointplot_groupbyedgecolor(data: pandas.core.frame.DataFrame, ax: Optional[matplotlib.axes._axes.Axes] = None, **kws) -> matplotlib.axes._axes.Axes

   Plot seaborn's *pointplot* grouped by edgecolor of points.

   Parameters:
      * **data** (*pd.DataFrame*) -- input data.

      * **ax** (*plt.Axes**, **optional*) -- *plt.Axes* object.
        Defaults to None.

   Keyword Arguments:
      **kws** -- parameters provided to the *seaborn*'s *pointplot*
      function.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes


roux.viz.figure module
======================

roux.viz.figure.get_subplots(nrows: int, ncols: int, total: Optional[int] = None) -> list

   Get subplots.

   Parameters:
      * **nrows** (*int*) -- number of rows.

      * **ncols** (*int*) -- number of columns.

      * **total** (*int**, **optional*) -- total subplots. Defaults to
        None.

   Returns:
      list of *plt.Axes* objects.

   Return type:
      list

roux.viz.figure.labelplots(fig, axes: list, xoff: float = 0, yoff: float = 0, params_alignment: dict = {}, params_text: dict = {'ha': 'right', 'size': 20, 'va': 'bottom'}, test: bool = False)

   Label (sub)plots.

   Parameters:
      * **fig** -- *plt.figure* object.

      * **axes** (*_type_*) -- list of *plt.Axes* objects.

      * **xoff** (*int**, **optional*) -- x offset. Defaults to 0.

      * **yoff** (*int**, **optional*) -- y offset. Defaults to 0.

      * **params_alignment** (*dict**, **optional*) -- alignment
        parameters. Defaults to {}.

      * **params_text** (*dict**, **optional*) -- parameters provided
        to *plt.text*. Defaults to {'size':20,'va':'bottom',
        'ha':'right' }.

      * **test** (*bool**, **optional*) -- test mode. Defaults to
        False.


roux.viz.io module
==================

roux.viz.io.get_lines(logp: str = 'log_notebook.log', sep: str = '# plot', test: bool = False) -> list

   Get lines from the log.

   Parameters:
      * **logp** (*str**, **optional*) -- path to the log file.
        Defaults to 'log_notebook.log'.

      * **sep** (*str**, **optional*) -- label marking the start of
        code of the plot. Defaults to '# plot'.

      * **test** (*bool**, **optional*) -- test mode. Defaults to
        False.

   Returns:
      lines of code.

   Return type:
      list

roux.viz.io.get_plot_inputs(plotp: str, df1: pandas.core.frame.DataFrame, kws_plot: dict, outd: str) -> tuple

   Get plot inputs.

   Parameters:
      * **plotp** (*str*) -- path of the plot.

      * **df1** (*pd.DataFrame*) -- data for the plot.

      * **kws_plot** (*dict*) -- parameters of the plot.

      * **outd** (*str*) -- output directory.

   Returns:
      (path,dataframe,dict)

   Return type:
      tuple

roux.viz.io.log_code()

   Log the code.

roux.viz.io.read_plot(p: str, safe: bool = False, test: bool = False, **kws) -> matplotlib.axes._axes.Axes

   Generate the plot from data, parameters and a script.

   Parameters:
      * **p** (*str*) -- path of the plot saved using *to_plot*
        function.

      * **safe** (*bool**, **optional*) -- read as an image. Defaults
        to False.

      * **test** (*bool**, **optional*) -- test mode. Defaults to
        False.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.io.savefig(plotp: str, tight_layout: bool = True, bbox_inches: Optional[list] = None, fmts: list = ['png'], savepdf: bool = False, normalise_path: bool = True, replaces_plotp: Optional[dict] = None, dpi: int = 500, force: bool = True, kws_replace_many: dict = {}, kws_savefig: dict = {}, **kws) -> str

   Wrapper around *plt.savefig*.

   Parameters:
      * **plotp** (*str*) -- output path or *plt.Axes* object.

      * **tight_layout** (*bool**, **optional*) -- tight_layout.
        Defaults to True.

      * **bbox_inches** (*list**, **optional*) -- bbox_inches.
        Defaults to None.

      * **savepdf** (*bool**, **optional*) -- savepdf. Defaults to
        False.

      * **normalise_path** (*bool**, **optional*) -- normalise_path.
        Defaults to True.

      * **replaces_plotp** (*dict**, **optional*) -- replaces_plotp.
        Defaults to None.

      * **dpi** (*int**, **optional*) -- dpi. Defaults to 500.

      * **force** (*bool**, **optional*) -- overwrite output. Defaults
        to True.

      * **kws_replace_many** (*dict**, **optional*) -- parameters
        provided to the *replace_many* function. Defaults to {}.

   Keyword Arguments:
      * **kws** -- parameters provided to *to_plotp* function.

      * **kws_savefig** -- parameters provided to *to_savefig*
        function.

      * **kws_replace_many** -- parameters provided to *replace_many*
        function.

   Returns:
      output path.

   Return type:
      str

roux.viz.io.savelegend(plotp: str, legend: object, expand: list = [- 5, - 5, 5, 5], **kws_savefig) -> str

   Save only the legend of the plot/figure.

   Parameters:
      * **plotp** (*str*) -- output path.

      * **legend** (*object*) -- legend object.

      * **expand** (*list**, **optional*) -- expand. Defaults to
        [-5,-5,5,5].

   Returns:
      output path.

   Return type:
      str

   -[ References ]-

   1. https://stackoverflow.com/a/47749903/3521099

roux.viz.io.to_concat(ps: list, how: str = 'h', test: bool = False, **kws_outp) -> str

   Concat images.

   Parameters:
      * **ps** (*list*) -- list of paths.

      * **how** (*str**, **optional*) -- horizontal (*h*) or vertical
        *v*. Defaults to 'h'.

      * **test** (*bool**, **optional*) -- test mode. Defaults to
        False.

   Returns:
      path of the output.

   Return type:
      str

roux.viz.io.to_convert(filep: str, outd: Optional[str] = None, fmt: str = 'JPEG') -> str

   Convert format of image using *PIL*.

   Parameters:
      * **filep** (*str*) -- input path.

      * **outd** (*str**, **optional*) -- output directory. Defaults
        to None.

      * **fmt** (*str**, **optional*) -- format of the output.
        Defaults to "JPEG".

   Returns:
      output path.

   Return type:
      str

roux.viz.io.to_data(path: str) -> str

   Convert to base64 string.

   Parameters:
      **path** (*str*) -- path of the input.

   Returns:
      base64 string.

roux.viz.io.to_gif(ps: list, outp: str, duration: int = 200, loop: int = 0, optimize: bool = True) -> str

   Convert to GIF.

   Parameters:
      * **ps** (*list*) -- list of paths.

      * **outp** (*str*) -- output path.

      * **duration** (*int**, **optional*) -- duration. Defaults to
        200.

      * **loop** (*int**, **optional*) -- loop or not. Defaults to 0.

      * **optimize** (*bool**, **optional*) -- optimize the size.
        Defaults to True.

   Returns:
      output path.

   Return type:
      str

   -[ References ]-

   1. https://pillow.readthedocs.io/en/stable/handbook/image-file-
      formats.html#gif

   2. https://stackoverflow.com/a/57751793/3521099

roux.viz.io.to_montage(ps: list, layout: list, hspace: float = 0, vspace: float = 0, test: bool = False, **kws_outp) -> str

   To montage.

   Parameters:
      * **ps** (*_type_*) -- list of paths.

      * **layout** (*_type_*) -- layout of the images.

      * **hspace** (*int**, **optional*) -- horizontal space. Defaults
        to 0.

      * **vspace** (*int**, **optional*) -- vertical space. Defaults
        to 0.

      * **test** (*bool**, **optional*) -- test mode. Defaults to
        False.

   Returns:
      path of the output.

   Return type:
      str

roux.viz.io.to_plot(plotp: str, df1: Optional[pandas.core.frame.DataFrame] = None, kws_plot: dict = {}, logp: str = 'log_notebook.log', sep: str = '# plot', validate: bool = False, show_path: bool = False, show_path_offy: float = 0, force: bool = True, test: bool = False, quiet: bool = True, **kws) -> str

   Save a plot.

   Parameters:
      * **plotp** (*str*) -- output path.

      * **df1** (*pd.DataFrame**, **optional*) -- dataframe with
        plotting data. Defaults to None.

      * **kws_plot** (*dict**, **optional*) -- parameters for
        plotting. Defaults to dict().

      * **logp** (*str**, **optional*) -- path to the log. Defaults to
        'log_notebook.log'.

      * **sep** (*str**, **optional*) -- separator marking the start
        of the plotting code in jupyter notebook. Defaults to '#
        plot'.

      * **validate** (*bool**, **optional*) -- validate the
        "readability" using *read_plot* function. Defaults to False.

      * **show_path** (*bool**, **optional*) -- show path on the plot.
        Defaults to False.

      * **show_path_offy** (*float**, **optional*) -- y-offset for the
        path label. Defaults to 0.

      * **force** (*bool**, **optional*) -- overwrite output. Defaults
        to True.

      * **test** (*bool**, **optional*) -- test mode. Defaults to
        False.

      * **quiet** (*bool**, **optional*) -- quiet mode. Defaults to
        False.

   Returns:
      output path.

   Return type:
      str

roux.viz.io.to_plotp(ax: matplotlib.axes._axes.Axes, prefix: str = 'plot/plot_', suffix: str = '', fmts: list = ['png']) -> str

   Infer output path for a plot.

   Parameters:
      * **ax** (*plt.Axes*) -- *plt.Axes* object.

      * **prefix** (*str**, **optional*) -- prefix with directory path
        for the plot. Defaults to 'plot/>>plot_<<'.

      * **suffix** (*str**, **optional*) -- suffix of the filename.
        Defaults to ''.

      * **fmts** (*list**, **optional*) -- formats of the images.
        Defaults to ['png'].

   Returns:
      output path for the plot.

   Return type:
      str

roux.viz.io.to_raster(plotp: str, dpi: int = 500, alpha: bool = False, trim: bool = False, force: bool = False, test: bool = False) -> str

   to_raster _summary_

   Parameters:
      * **plotp** (*str*) -- input path.

      * **dpi** (*int**, **optional*) -- DPI. Defaults to 500.

      * **alpha** (*bool**, **optional*) -- transparency. Defaults to
        False.

      * **trim** (*bool**, **optional*) -- trim margins. Defaults to
        False.

      * **force** (*bool**, **optional*) -- overwrite output. Defaults
        to False.

      * **test** (*bool**, **optional*) -- test mode. Defaults to
        False.

   Returns:
      _description_

   Return type:
      str

   -[ Notes ]-

   1. Runs a bash command: *convert -density 300 -trim*.

roux.viz.io.to_rasters(plotd, ext='svg')

   Convert many images to raster. Uses inkscape.

   Parameters:
      * **plotd** (*str*) -- directory.

      * **ext** (*str**, **optional*) -- extension of the output.
        Defaults to 'svg'.

roux.viz.io.to_script(srcp: str, plotp: str, defn: str = 'plot_', s4: str = '    ', test: bool = False, **kws) -> str

   Save the script with the code for the plot.

   Parameters:
      * **srcp** (*str*) -- path of the script.

      * **plotp** (*str*) -- path of the plot.

      * **defn** (*str**, **optional*) -- prefix of the function.
        Defaults to ">>plot_<<".

      * **s4** (*str**, **optional*) -- a tab. Defaults to '    '.

      * **test** (*bool**, **optional*) -- test mode. Defaults to
        False.

   Returns:
      path of the script.

   Return type:
      str

roux.viz.io.update_kws_plot(kws_plot: dict, kws_plotp: dict, test: bool = False) -> dict

   Update the input parameters.

   Parameters:
      * **kws_plot** (*dict*) -- input parameters.

      * **kws_plotp** (*dict*) -- saved parameters.

      * **test** (*bool**, **optional*) -- _description_. Defaults to
        False.

   Returns:
      updated parameters.

   Return type:
      dict


roux.viz.line module
====================

roux.viz.line.plot_connections(dplot: pandas.core.frame.DataFrame, label2xy: dict, colval: str = '$r_{s}$', line_scale: int = 40, legend_title: str = 'similarity', label2rename: Optional[dict] = None, element2color: Optional[dict] = None, xoff: float = 0, yoff: float = 0, rectangle: dict = {'height': 0.32, 'width': 0.2}, params_text: dict = {'ha': 'center', 'va': 'center'}, params_legend: dict = {'bbox_to_anchor': (1.1, 0.5), 'frameon': False, 'ncol': 1}, legend_elements: list = [], params_line: dict = {'alpha': 1}, ax: Optional[matplotlib.axes._axes.Axes] = None, test: bool = False) -> matplotlib.axes._axes.Axes

   Plot connections between points with annotations.

   Parameters:
      * **dplot** (*pd.DataFrame*) -- input data.

      * **label2xy** (*dict*) -- label to position.

      * **colval** (*str**, **optional*) -- column with values.
        Defaults to '{s}$'.

      * **line_scale** (*int**, **optional*) -- line_scale. Defaults
        to 40.

      * **legend_title** (*str**, **optional*) -- legend_title.
        Defaults to 'similarity'.

      * **label2rename** (*dict**, **optional*) -- label2rename.
        Defaults to None.

      * **element2color** (*dict**, **optional*) -- element2color.
        Defaults to None.

      * **xoff** (*float**, **optional*) -- xoff. Defaults to 0.

      * **yoff** (*float**, **optional*) -- yoff. Defaults to 0.

      * **rectangle** (*_type_**, **optional*) -- rectangle. Defaults
        to {'width':0.2,'height':0.32}.

      * **params_text** (*_type_**, **optional*) -- params_text.
        Defaults to {'ha':'center','va':'center'}.

      * **params_legend** (*_type_**, **optional*) -- params_legend.
        Defaults to {'bbox_to_anchor':(1.1, 0.5), 'ncol':1,
        'frameon':False}.

      * **legend_elements** (*list**, **optional*) -- legend_elements.
        Defaults to [].

      * **params_line** (*_type_**, **optional*) -- params_line.
        Defaults to {'alpha':1}.

      * **ax** (*plt.Axes**, **optional*) -- *plt.Axes* object.
        Defaults to None.

      * **test** (*bool**, **optional*) -- test mode. Defaults to
        False.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.line.plot_kinetics(df1: pandas.core.frame.DataFrame, x: str, y: str, hue: str, cmap: str = 'Reds_r', ax: Optional[matplotlib.axes._axes.Axes] = None, test: bool = False, kws_legend: dict = {}, **kws_set) -> matplotlib.axes._axes.Axes

   Plot time-dependent kinetic data.

   Parameters:
      * **df1** (*pd.DataFrame*) -- input data.

      * **x** (*str*) -- x column.

      * **y** (*str*) -- y column.

      * **hue** (*str*) -- hue column.

      * **cmap** (*str**, **optional*) -- colormap. Defaults to
        'Reds_r'.

      * **ax** (*plt.Axes**, **optional*) -- *plt.Axes* object.
        Defaults to None.

      * **test** (*bool**, **optional*) -- test mode. Defaults to
        False.

      * **kws_legend** (*dict**, **optional*) -- legend parameters.
        Defaults to {}.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.line.plot_range(df00: pandas.core.frame.DataFrame, colvalue: str, colindex: str, k: str, headsize: int = 15, headcolor: str = 'lightgray', ax: Optional[matplotlib.axes._axes.Axes] = None) -> matplotlib.axes._axes.Axes

   Plot range/intervals e.g. genome coordinates as lines.

   Parameters:
      * **df00** (*pd.DataFrame*) -- input data.

      * **colvalue** (*str*) -- column with values.

      * **colindex** (*str*) -- column with ids.

      * **k** (*str*) -- subset name.

      * **headsize** (*int**, **optional*) -- margin at top. Defaults
        to 15.

      * **headcolor** (*str**, **optional*) -- color of the margin.
        Defaults to 'lightgray'.

      * **ax** (*plt.Axes**, **optional*) -- *plt.Axes* object.
        Defaults to None.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes


roux.viz.scatter module
=======================

roux.viz.scatter.plot_qq(x: pandas.core.series.Series) -> matplotlib.axes._axes.Axes

   plot QQ.

   Parameters:
      **x** (*pd.Series*) -- input vector.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

roux.viz.scatter.plot_scatter(dplot: pandas.core.frame.DataFrame, colx: str, coly: str, colz: Optional[str] = None, kind: str = 'scatter', trendline_method: str = 'poly', stat_method: str = 'spearman', bootstrapped: bool = False, cmap: str = 'Reds', label_colorbar: Optional[str] = None, gridsize: int = 25, bbox_to_anchor: list = [1, 1], loc: str = 'upper left', title: Optional[str] = None, params_plot: dict = {}, params_plot_trendline: dict = {}, params_set_label: dict = {}, ax: Optional[matplotlib.axes._axes.Axes] = None, **kws) -> matplotlib.axes._axes.Axes

   Plot scatter.

   Parameters:
      * **dplot** (*pd.DataFrame*) -- input dataframe.

      * **colx** (*str*) -- x column.

      * **coly** (*str*) -- y column.

      * **colz** (*str**, **optional*) -- z column. Defaults to None.

      * **kind** (*str**, **optional*) -- kind of scatter. Defaults to
        'hexbin'.

      * **trendline_method** (*str**, **optional*) -- trendline method
        ['poly','lowess']. Defaults to 'poly'.

      * **stat_method** (*str**, **optional*) -- method of annoted
        stats ['mlr',"spearman"]. Defaults to "spearman".

      * **bootstrapped** (*bool**, **optional*) -- bootstrap data.
        Defaults to False.

      * **cmap** (*str**, **optional*) -- colormap. Defaults to
        'Reds'.

      * **label_colorbar** (*str**, **optional*) -- label of the
        colorbar. Defaults to None.

      * **gridsize** (*int**, **optional*) -- number of grids in the
        hexbin. Defaults to 25.

      * **bbox_to_anchor** (*list**, **optional*) -- location of the
        legend. Defaults to [1,1].

      * **loc** (*str**, **optional*) -- location of the legend.
        Defaults to 'upper left'.

      * **title** (*str**, **optional*) -- title of the plot. Defaults
        to None.

      * **params_plot** (*dict**, **optional*) -- parameters provided
        to the *plot* function. Defaults to {}.

      * **params_plot_trendline** (*dict**, **optional*) -- parameters
        provided to the *plot_trendline* function. Defaults to {}.

      * **params_set_label** (*dict**, **optional*) -- parameters
        provided to the *set_label* function. Defaults to
        dict(x=0,y=1).

      * **ax** (*plt.Axes**, **optional*) -- *plt.Axes* object.
        Defaults to None.

   Keyword Arguments:
      **kws** -- parameters provided to the *plot* function.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

   -[ Notes ]-

   For a rasterized scatter plot set *scatter_kws={'rasterized':
   True}*

   TODOs:
      1. Access the function as an attribute of roux-data i.e. *rd*.

roux.viz.scatter.plot_trendline(dplot: pandas.core.frame.DataFrame, colx: str, coly: str, params_plot: dict = {'color': 'r', 'lw': 2}, poly: bool = False, lowess: bool = True, linestyle: str = 'solid', params_poly: dict = {'deg': 1}, params_lowess: dict = {'frac': 0.7, 'it': 5}, ax: Optional[matplotlib.axes._axes.Axes] = None, **kws) -> matplotlib.axes._axes.Axes

   Plot a trendline.

   Parameters:
      * **dplot** (*pd.DataFrame*) -- input dataframe.

      * **colx** (*str*) -- x column.

      * **coly** (*str*) -- y column.

      * **params_plot** (*dict**, **optional*) -- parameters provided
        to the plot. Defaults to
        {'color':'r','linestyle':'solid','lw':2}.

      * **poly** (*bool**, **optional*) -- apply polynomial function.
        Defaults to False.

      * **lowess** (*bool**, **optional*) -- apply lowess function.
        Defaults to True.

      * **params_poly** (*_type_**, **optional*) -- parameters
        provided to the polynomial function. Defaults to {'deg':1}.

      * **params_lowess** (*_type_**, **optional*) -- parameters
        provided to the lowess function.. Defaults to
        {'frac':0.7,'it':5}.

      * **ax** (*plt.Axes**, **optional*) -- *plt.Axes* object.
        Defaults to None.

   Keyword Arguments:
      **kws** -- parameters provided to the *plot* function.

   Returns:
      *plt.Axes* object.

   Return type:
      plt.Axes

   TODOs:
      1. Label with goodness of fit, r (y_hat vs y)


roux.viz.set module
===================


roux.viz.svg module
===================


Module contents
===============
