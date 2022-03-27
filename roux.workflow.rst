roux.workflow package
*********************


Submodules
==========


roux.workflow.function module
=============================

roux.workflow.function.get_ios(l: list, test=False) -> tuple

roux.workflow.function.get_name(s: str, i: int) -> str

roux.workflow.function.get_path(s: str, validate: bool, prefixes=['data/', 'metadata/', 'plot/'], test=False) -> str

   TODOs: use >>*<<s

roux.workflow.function.get_quoted_path(s1)

roux.workflow.function.get_step(l: list, name: str, test=False, s4='    ') -> dict

roux.workflow.function.remove_dirs_from_outputs(outputs, test=False)

roux.workflow.function.to_task(notebookp, force=False, validate=False, path_prefix=None, verbose=True, test=False)


roux.workflow.io module
=======================

roux.workflow.io.get_lines(p, keep_comments=True)

roux.workflow.io.import_from_file(pyp)

roux.workflow.io.make_symlinks(d1, d2, project_path, data=True, test=False)

   Params d1:
      *project name* to *repo name*

   Params d2:
      *task name* to tuple containing *from project name* *to project
      name*

roux.workflow.io.read_metadata(ind='metadata')

   TODOs: 1. colors.yaml, database.yaml, constants.yaml

roux.workflow.io.read_nb_md(p)

roux.workflow.io.to_info(p='*_*_v*.ipynb', outp='README.md')

roux.workflow.io.to_py(notebookp, pyp=None, force=False, **kws_get_lines)

roux.workflow.io.to_workflow(df2, workflowp, s4='    ')


roux.workflow.knit module
=========================

roux.workflow.knit.f2params(f, test=False)

roux.workflow.knit.fun2params(f, test=False)

roux.workflow.knit.get_dparams(modulen2funn2params)

roux.workflow.knit.get_funn2params_by_module(module, module_exclude, prefix='')

roux.workflow.knit.get_modulen2funn2params_by_package(package, module_exclude, modulen_prefix=None)

roux.workflow.knit.get_modulen2funn2params_for_run(modulen2funn2params, cfg, force=False, paramns_binary=['force', 'test', 'debug', 'plot'])

roux.workflow.knit.get_output_parameter_names(k, dparam)

roux.workflow.knit.nb_to_py(notebookp, test=False, validate=True)

   Parameters:
      **check_outputs** -- only filter out non-exceutable code (i.e.
      trash) if False else edit the code

roux.workflow.knit.run_get_modulen2funn2params_for_run(package, modulen2funn2params_for_run)

roux.workflow.knit.run_package(cfgp, packagen, reruns=[], test=False, force=False, cores=4)

   Parameters:
      **reruns** -- list of file names

roux.workflow.knit.scriptp2modules(pyp)

roux.workflow.knit.sort_stepns(l)


roux.workflow.monitor module
============================

roux.workflow.monitor.plot_workflow_log(dplot)

   dplot=dparam


roux.workflow.version module
============================

roux.workflow.version.git_commit(repop, suffix_message='')


roux.workflow.workflow module
=============================

roux.workflow.workflow.get_scripts(ps, test=False, fast=True, cores=6, force=False, s4='    ')

roux.workflow.workflow.to_scripts(packagen, packagep, notebooksdp=None, validate=False, ps=None, scripts=True, snake=True, todos=False, git=True, clean=False, force=True, s4='    ', **kws)

   Parameters:
      **validate** -- validate if functions are formatted correctly.

   :TODOs : use https://github.com/jupyterlab/jupyterlab-git instead.


Module contents
===============
