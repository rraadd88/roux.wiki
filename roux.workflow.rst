roux.workflow package
*********************


Submodules
==========


roux.workflow.function module
=============================

roux.workflow.function.get_ios(l: list, test=False) -> tuple

   Get input and output (IO) paths.

   Parameters:
      * **l** (*list*) -- list of lines of code.

      * **test** (*bool**, **optional*) -- test mode. Defaults to
        False.

   Returns:
      paths of inputs and outputs.

   Return type:
      tuple

roux.workflow.function.get_name(s: str, i: int, sep_step: str = '## step') -> str

   Get name of the function.

   Parameters:
      * **s** (*str*) -- lines in markdown format.

      * **sep_step** (*str**, **optional*) -- separator marking the
        start of a step. Defaults to "## step".

      * **i** (*int*) -- index of the step.

   Returns:
      name of the function.

   Return type:
      str

roux.workflow.function.get_path(s: str, validate: bool, prefixes=['data/', 'metadata/', 'plot/'], test=False) -> str

   Extract pathsfrom a line of code.

   Parameters:
      * **s** (*str*) -- line of code.

      * **validate** (*bool*) -- validate the output.

      * **prefixes** (*list**, **optional*) -- allowed prefixes.
        Defaults to ['data/','metadata/','plot/'].

      * **test** (*bool**, **optional*) -- test mode. Defaults to
        False.

   Returns:
      path.

   Return type:
      str

   TODOs:
      1. Use wildcards i.e. >>*<<'s.

roux.workflow.function.get_quoted_path(s1: str) -> str

   Quoted paths.

   Parameters:
      **s1** (*str*) -- path.

   Returns:
      quoted path.

   Return type:
      str

roux.workflow.function.get_step(l: list, name: str, sep_step: str = '## step', sep_step_end: str = '## tests', test=False, tab='    ') -> dict

   Get code for a step.

   Parameters:
      * **l** (*list*) -- list of lines of code

      * **name** (*str*) -- name of the function.

      * **test** (*bool**, **optional*) -- test mode. Defaults to
        False.

      * **tab** (*str**, **optional*) -- tab format. Defaults to '
        '.

   Returns:
      step name to code map.

   Return type:
      dict

roux.workflow.function.remove_dirs_from_outputs(outputs: list, test: bool = False) -> list

   Remove directories from the output paths.

   Parameters:
      * **outputs** (*list*) -- output paths.

      * **test** (*bool**, **optional*) -- test mode. Defaults to
        False.

   Returns:
      paths.

   Return type:
      list

roux.workflow.function.to_task(notebookp, task=None, sep_step: str = '## step', sep_step_end: str = '## tests', notebook_suffix: str = '_v', force=False, validate=False, path_prefix=None, verbose=True, test=False) -> str

   Get the lines of code for a task (script to be saved as an
   individual *.py* file).

   Parameters:
      * **notebookp** (*_type_*) -- path of the notebook.

      * **sep_step** (*str**, **optional*) -- separator marking the
        start of a step. Defaults to "## step".

      * **sep_step_end** (*str**, **optional*) -- separator marking
        the end of a step. Defaults to "## tests".

      * **notebook_suffix** (*str**, **optional*) -- suffix of the
        notebook file to be considered as a "task".

      * **force** (*bool**, **optional*) -- overwrite output. Defaults
        to False.

      * **validate** (*bool**, **optional*) -- validate output.
        Defaults to False.

      * **path_prefix** (*_type_**, **optional*) -- prefix to the
        path. Defaults to None.

      * **verbose** (*bool**, **optional*) -- show verbose. Defaults
        to True.

      * **test** (*bool**, **optional*) -- test mode. Defaults to
        False.

   Returns:
      lines of the code.

   Return type:
      str


roux.workflow.io module
=======================

roux.workflow.io.create_workflow_report(workflowp: str, env: str) -> int

   Create report for the workflow run.

   Parameters:
      * **workflowp** (*str*) -- path of the workflow file
        (*snakemake*).

      * **env** (*str*) -- name of the conda virtual environment where
        required the workflow dependency is available i.e.
        *snakemake*.

roux.workflow.io.get_lines(p: str, keep_comments: bool = True) -> list

   Get lines of code from notebook.

   Parameters:
      * **p** (*str*) -- path to notebook.

      * **keep_comments** (*bool**, **optional*) -- keep comments.
        Defaults to True.

   Returns:
      lines.

   Return type:
      list

roux.workflow.io.import_from_file(pyp: str)

   Import functions from python (*.py*) file.

   Parameters:
      **pyp** (*str*) -- python file (*.py*).

roux.workflow.io.make_symlinks(d1: dict, d2: dict, project_path: str, data: bool = True, notebook_suffix: str = '_v', test: bool = False) -> list

   Make symbolic links.

   Parameters:
      * **d1** (*dict*) -- *project name* to *repo name*.

      * **d2** (*dict*) -- *task name* to tuple containing *from
        project name* *to project name*.

      * **project_path** (*str*) -- path of the repository.

      * **data** (*bool**, **optional*) -- make links for the data.
        Defaults to True.

      * **notebook_suffix** (*str**, **optional*) -- suffix of the
        notebook file to be considered as a "task".

      * **test** (*bool**, **optional*) -- test mode. Defaults to
        False.

   Returns:
      list of commands.

   Return type:
      list

roux.workflow.io.read_metadata(ind: str = 'metadata') -> dict

   Read metadata.

   Parameters:
      **ind** (*str**, **optional*) -- input directory. Defaults to
      'metadata'.

   Returns:
      output.

   Return type:
      dict

   TODOs:
      1. Metadata files include colors.yaml, database.yaml,
         constants.yaml etc.

roux.workflow.io.read_nb_md(p: str) -> list

   Read notebook's documentation in the markdown cells.

   Parameters:
      **p** (*str*) -- path of the notebook.

   Returns:
      lines of the strings.

   Return type:
      list

roux.workflow.io.to_info(p: str = '*_*_v*.ipynb', outp: str = 'README.md') -> str

   Save README.md file.

   Parameters:
      * **p** (*str**, **optional*) -- path of the notebook files that
        would be converted to "tasks". Defaults to '*_*_v*.ipynb'.

      * **outp** (*str**, **optional*) -- path of the output file.
        Defaults to 'README.md'.

   Returns:
      path of the output file.

   Return type:
      str

roux.workflow.io.to_parameters(f: object, test: bool = False) -> dict

   Get function to parameters map.

   Parameters:
      * **f** (*object*) -- function.

      * **test** (*bool**, **optional*) -- test mode. Defaults to
        False.

   Returns:
      output.

   Return type:
      dict

roux.workflow.io.to_py(notebookp: str, pyp: Optional[str] = None, force: bool = False, **kws_get_lines) -> str

   To python script (.py).

   Parameters:
      * **notebookp** (*str*) -- path to the notebook path.

      * **pyp** (*str**, **optional*) -- path to the python file.
        Defaults to None.

      * **force** (*bool**, **optional*) -- overwrite output. Defaults
        to False.

   Returns:
      path of the output.

   Return type:
      str

roux.workflow.io.to_workflow(df2: pandas.core.frame.DataFrame, workflowp: str, tab: str = '    ') -> str

   Save workflow file.

   Parameters:
      * **df2** (*pd.DataFrame*) -- input table.

      * **workflowp** (*str*) -- path of the workflow file.

      * **tab** (*str**, **optional*) -- tab format. Defaults to '
        '.

   Returns:
      path of the workflow file.

   Return type:
      str


roux.workflow.knit module
=========================

roux.workflow.knit.nb_to_py(notebookp: str, test: bool = False, validate: bool = True, sep_step: str = '## step', notebook_suffix: str = '_v')

   notebook to script.

   Parameters:
      * **notebookp** (*str*) -- path to the notebook.

      * **sep_step** (*str**, **optional*) -- separator marking the
        start of a step. Defaults to "## step".

      * **notebook_suffix** (*str**, **optional*) -- suffix of the
        notebook file to be considered as a "task".

      * **test** (*bool**, **optional*) -- test mode. Defaults to
        False.

      * **validate** (*bool**, **optional*) -- validate. Defaults to
        True.

   TODOs:
      1. Add *check_outputs* parameter to only filter out non-
         executable code (i.e. tests) if False else edit the code.

roux.workflow.knit.sort_stepns(l: list) -> list

   Sort steps (functions) of a task (script).

   Parameters:
      **l** (*list*) -- list of steps.

   Returns:
      sorted list of steps.

   Return type:
      list


roux.workflow.monitor module
============================

roux.workflow.monitor.plot_workflow_log(dplot: pandas.core.frame.DataFrame) -> matplotlib.axes._axes.Axes

   Plot workflow log.

   Parameters:
      **dplot** (*pd.DataFrame*) -- input data (dparam).

   Returns:
      output.

   Return type:
      plt.Axes

   TODOs:
      1. use the statistics tagged as *## stats*.


roux.workflow.version module
============================

roux.workflow.version.git_commit(repop: str, suffix_message: str = '')

   Version control.

   Parameters:
      * **repop** (*str*) -- path to the repository.

      * **suffix_message** (*str**, **optional*) -- add suffix to the
        version (commit) message. Defaults to ''.


roux.workflow.workflow module
=============================

roux.workflow.workflow.get_scripts(ps: list, notebook_prefix: str = '\\d{2}', notebook_suffix: str = '_v\\d{2}', test: bool = False, fast: bool = True, cores: int = 6, force: bool = False, tab: str = '    ', **kws) -> pandas.core.frame.DataFrame

   Get scripts.

   Parameters:
      * **ps** (*list*) -- paths.

      * **notebook_prefix** (*str**, **optional*) -- prefix of the
        notebook file to be considered as a "task".

      * **notebook_suffix** (*str**, **optional*) -- suffix of the
        notebook file to be considered as a "task".

      * **test** (*bool**, **optional*) -- test mode. Defaults to
        False.

      * **fast** (*bool**, **optional*) -- parallel processing.
        Defaults to True.

      * **cores** (*int**, **optional*) -- cores to use. Defaults to
        6.

      * **force** (*bool**, **optional*) -- overwrite the outputs.
        Defaults to False.

      * **tab** (*str**, **optional*) -- tab in spaces. Defaults to '
        '.

   Returns:
      output table.

   Return type:
      pd.DataFrame

roux.workflow.workflow.to_scripts(packagep: str, notebooksdp: str, validate: bool = False, ps: Optional[list] = None, notebook_prefix: str = '\\d{2}', notebook_suffix: str = '_v\\d{2}', scripts: bool = True, workflow: bool = True, sep_step: str = '## step', todos: bool = False, git: bool = True, clean: bool = False, test: bool = False, force: bool = True, tab: str = '    ', **kws)

   To scripts.

   Parameters:
      * **packagen** (*#*) -- package name.

      * **packagep** (*str*) -- path to the package.

      * **notebooksdp** (*str**, **optional*) -- path to the
        notebooks. Defaults to None.

      * **validate** (*bool**, **optional*) -- validate if functions
        are formatted correctly. Defaults to False.

      * **ps** (*list**, **optional*) -- paths. Defaults to None.

      * **notebook_prefix** (*str**, **optional*) -- prefix of the
        notebook file to be considered as a "task".

      * **notebook_suffix** (*str**, **optional*) -- suffix of the
        notebook file to be considered as a "task".

      * **scripts** (*bool**, **optional*) -- make scripts. Defaults
        to True.

      * **workflow** (*bool**, **optional*) -- make workflow file.
        Defaults to True.

      * **sep_step** (*str**, **optional*) -- separator marking the
        start of a step. Defaults to "## step".

      * **todos** (*bool**, **optional*) -- show todos. Defaults to
        False.

      * **git** (*bool**, **optional*) -- save version. Defaults to
        True.

      * **clean** (*bool**, **optional*) -- clean temporary files.
        Defaults to False.

      * **test** (*bool**, **optional*) -- test mode. Defaults to
        False.

      * **force** (*bool**, **optional*) -- overwrite outputs.
        Defaults to True.

      * **tab** (*str**, **optional*) -- tab size. Defaults to '    '.

   Keyword parameters:
      kws: parameters provided to the *get_script* function,
         including *sep_step* and *sep_step_end*

   TODOs:
      1. For version control, use https://github.com/jupyterlab
         /jupyterlab-git.


Module contents
===============
