roux.query package
******************


Submodules
==========


roux.query.biomart module
=========================

roux.query.biomart.get_ensembl_dataset_name(x: str) -> str

   Get the name of the Ensembl dataset.

   Parameters:
      **x** (*str*) -- species name.

   Returns:
      output.

   Return type:
      str

roux.query.biomart.query(species: str, release: int, attributes: Optional[list] = None, filters: Optional[list] = None, databasep: str = 'data/database', dataset_name: Optional[str] = None, force: bool = False, **kws_query) -> pandas.core.frame.DataFrame

   Query the biomart database.

   Parameters:
      * **species** (*str*) -- species name.

      * **release** (*int*) -- Ensembl release.

      * **attributes** (*list**, **optional*) -- list of attributes.
        Defaults to None.

      * **filters** (*list**, **optional*) -- list of filters.
        Defaults to None.

      * **databasep** (*str**, **optional*) -- path to the local
        database folder. Defaults to 'data/database'.

      * **dataset_name** (*str**, **optional*) -- dataset name.
        Defaults to None.

      * **force** (*bool**, **optional*) -- overwrite output. Defaults
        to False.

   Returns:
      output

   Return type:
      pd.DataFrame

   -[ Examples ]-

   1. Setting filters for the human data:
         filters={ # REMOVE: mitochondria/sex chr

            'chromosome_name':[str(i) for i in list(range(1,23))],

         # REMOVE: non protein coding
            'biotype':['protein_coding'], }


roux.query.ensembl module
=========================

roux.query.ensembl.convert_coords_human_assemblies(release: int, chrom: str, start: int, end: int, frm: int = 38, to: int = 37, test: bool = False, force: bool = False) -> dict

   Convert coordinates between human assemblies.

   Parameters:
      * **release** (*int*) -- Ensembl release.

      * **chrom** (*str*) -- chromosome name.

      * **start** (*int*) -- start position.

      * **end** (*int*) -- end position.

      * **frm** (*int**, **optional*) -- assembly to convert from.
        Defaults to 38.

      * **to** (*int**, **optional*) -- assembly to convert to.
        Defaults to 37.

      * **test** (*bool**, **optional*) -- test mode. Defaults to
        False.

      * **force** (*bool**, **optional*) -- overwrite outputs.
        Defaults to False.

   Returns:
      output.

   Return type:
      dict

roux.query.ensembl.get_utr_sequence(k: str, ensembl: object, loc: str = 'five') -> str

   Protein id to UTR sequence.

   Parameters:
      * **k** (*str*) -- transcript id.

      * **ensembl** (*object*) -- ensembl object.

      * **loc** (*str*) -- location of the UTR.

   Returns:
      UTR sequence.

   Return type:
      str

   -[ Notes ]-

   1. *ensembl* object.
         from pyensembl import EnsemblRelease ensembl
         EnsemblRelease(release=100)

roux.query.ensembl.is_protein_coding(k: str, ensembl: object, geneid: bool = True) -> bool

   A gene or protein is protein coding or not.

   Parameters:
      * **k** (*str*) -- protein/gene id.

      * **ensembl** (*object*) -- ensembl object.

      * **geneid** (*bool*) -- if gene id is provided.

   Returns:
      is protein coding.

   Return type:
      bool

   -[ Notes ]-

   1. *ensembl* object.
         from pyensembl import EnsemblRelease ensembl
         EnsemblRelease(release=100)

roux.query.ensembl.map_id(df1: pandas.core.frame.DataFrame, gene_id: str, release: str, release_to: str, out: str = 'df', test: bool = False) -> pandas.core.frame.DataFrame

   Map ids between releases.

   Parameters:
      * **df1** (*pd.DataFrame*) -- input dataframe.

      * **gene_id** (*str*) -- gene id.

      * **release** (*str*) -- release to convert from.

      * **release_to** (*str*) -- release to convert to.

      * **out** (*str**, **optional*) -- output type. Defaults to
        'df'.

      * **test** (*bool**, **optional*) -- test mode. Defaults to
        False.

   Returns:
      output.

   Return type:
      pd.DataFrame

   -[ Notes ]-

   1. m:m mappings are possible. e.g. https://useast.ensembl.org/Homo
      _sapiens/Gene/Idhistory?db=core;g=ENSG00000276410;r=6:26043227-
      26043713;t=ENST00000615966

roux.query.ensembl.map_ids(srcp: str, dbp: str, ids: list, release: int = 75, release_to: int = 100, species: str = 'human', test: bool = False) -> pandas.core.frame.DataFrame

   Map many ids between Ensembl releases.

   Parameters:
      * **srcp** (*str*) -- path to the IDmapper.pl file.

      * **dbp** (*str*) -- path to the database.

      * **ids** (*list*) -- list of ids.

      * **release** (*str*) -- release to convert from.

      * **release_to** (*str*) -- release to convert to.

      * **species** (*str**, **optional*) -- species name. Defaults to
        'human'.

      * **test** (*bool**, **optional*) -- test mode. Defaults to
        False.

   Returns:
      output.

   Return type:
      pd.DataFrame

   -[ Examples ]-

   srcp='deps/ensembl-tools/scripts/id_history_converter/IDmapper.pl',
   dbp='data/database/ensembl_id_history_converter/db.pqt',
   ids=ensembl.gene_ids(),

roux.query.ensembl.map_ids_(ids: list, df00: pandas.core.frame.DataFrame, release: int, release_to: int) -> pandas.core.frame.DataFrame

   Function for mapping many ids.

   Parameters:
      * **ids** (*list*) -- list of ids.

      * **df00** (*pd.DataFrame*) -- source dataframe.

      * **release** (*str*) -- release to convert from.

      * **release_to** (*str*) -- release to convert to.

   Returns:
      output.

   Return type:
      pd.DataFrame

roux.query.ensembl.read_idmapper_output(outp: str) -> pandas.core.frame.DataFrame

   Read the output of Ensembl's idmapper.

   Parameters:
      **outp** (*str*) -- path to the file.

   Returns:
      output.

   Return type:
      pd.DataFrame

roux.query.ensembl.rest(ids: list, function: str = 'lookup', target_taxon: str = '9606', release: str = '100', format_: str = 'full', test: bool = False, **kws)

   Query Ensembl database using REST API.

   Parameters:
      * **ids** (*list*) -- ids.

      * **function** (*str**, **optional*) -- query function. Defaults
        to 'lookup'.

      * **target_taxon** (*str**, **optional*) -- taxonomic id of the
        species. Defaults to '9606'.

      * **release** (*str**, **optional*) -- ensembl release. Defaults
        to '100'.

      * **format** (*str**, **optional*) -- format of the output.
        Defaults to 'full'.

      * **test** (*bool**, **optional*) -- test mode. Defaults to
        False.

   Keyword Arguments:
      **kws** -- additional queries.

   Raises:
      **ValueError** -- ids should be str or list.

   Returns:
      output.

   Return type:
      dict

roux.query.ensembl.to_cdsseq(k: str, ensembl: object) -> str

   Transcript id to coding sequence (CDS).

   Parameters:
      * **k** (*str*) -- transcript id.

      * **ensembl** (*object*) -- ensembl object.

   Returns:
      CDS sequence.

   Return type:
      str

   -[ Notes ]-

   1. *ensembl* object.
         from pyensembl import EnsemblRelease ensembl
         EnsemblRelease(release=100)

roux.query.ensembl.to_dnaseq(k: str, ensembl: object) -> str

   Gene id to DNA sequence.

   Parameters:
      * **k** (*str*) -- gene id.

      * **ensembl** (*object*) -- ensembl object.

   Returns:
      DNA sequence.

   Return type:
      str

   -[ Notes ]-

   1. *ensembl* object.
         from pyensembl import EnsemblRelease ensembl
         EnsemblRelease(release=100)

roux.query.ensembl.to_domains(x: str, release: int, species: str = 'homo_sapiens', outd: str = 'data/database', force: bool = False) -> pandas.core.frame.DataFrame

   Protein id to domains.

   Parameters:
      * **x** (*str*) -- protein id.

      * **release** (*int*) -- Ensembl release.

      * **species** (*str**, **optional*) -- species name. Defaults to
        'homo_sapiens'.

      * **outd** (*str**, **optional*) -- path of the output
        directory. Defaults to 'data/database'.

      * **force** (*bool**, **optional*) -- overwrite output. Defaults
        to False.

   Returns:
      output.

   Return type:
      pd.DataFrame

roux.query.ensembl.to_gene_id(k: str, ensembl: object) -> str

   Transcript id to gene id.

   Parameters:
      * **k** (*str*) -- transcript id.

      * **ensembl** (*object*) -- ensembl object.

   Returns:
      gene id.

   Return type:
      str

   -[ Notes ]-

   1. *ensembl* object.
         from pyensembl import EnsemblRelease ensembl
         EnsemblRelease(release=100)

roux.query.ensembl.to_gene_name(k: str, ensembl: object) -> str

   Gene id to gene name.

   Parameters:
      * **k** (*str*) -- gene id.

      * **ensembl** (*object*) -- ensembl object.

   Returns:
      gene name.

   Return type:
      str

   -[ Notes ]-

   1. *ensembl* object.
         from pyensembl import EnsemblRelease ensembl
         EnsemblRelease(release=100)

roux.query.ensembl.to_homology(x: str, release: int = 100, homologytype: str = 'orthologues', outd: str = 'data/database', force: bool = False) -> dict

   Query homology of a gene using Ensembl REST API.

   Parameters:
      * **x** (*str*) -- gene id.

      * **release** (*int**, **optional*) -- Ensembl release number.
        Defaults to 100.

      * **homologytype** (*str**, **optional*) -- type of the
        homology. Defaults to 'orthologues'.

      * **outd** (*str**, **optional*) -- path of the output folder.
        Defaults to 'data/database'.

      * **force** (*bool**, **optional*) -- overwrite output. Defaults
        to False.

   Returns:
      output.

   Return type:
      dict

   -[ References ]-

   1. Documentation: https://e{release}.rest.ensembl.org/documentatio
      n/info/homology_ensemblgene

roux.query.ensembl.to_protein_id(k: str, ensembl: object) -> str

   Transcript id to protein id.

   Parameters:
      * **x** (*str*) -- transcript id.

      * **ensembl** (*str*) -- ensembl object.

   Returns:
      protein id.

   Return type:
      str

   -[ Notes ]-

   1. *ensembl* object.
         from pyensembl import EnsemblRelease ensembl
         EnsemblRelease(release=100)

roux.query.ensembl.to_protein_id_longest(k: str, ensembl: object) -> str

   Gene id to protein id of the longest protein.

   Parameters:
      * **k** (*str*) -- gene id.

      * **ensembl** (*object*) -- ensembl object.

   Returns:
      protein id.

   Return type:
      str

   -[ Notes ]-

   1. *ensembl* object.
         from pyensembl import EnsemblRelease ensembl
         EnsemblRelease(release=100)

roux.query.ensembl.to_protein_seq(k: str, ensembl: object, transcript: bool = False) -> str

   Protein/transcript id to protein sequence.

   Parameters:
      * **k** (*str*) -- protein id.

      * **ensembl** (*object*) -- ensembl object.

   Returns:
      protein sequence.

   Return type:
      str

   -[ Notes ]-

   1. *ensembl* object.
         from pyensembl import EnsemblRelease ensembl
         EnsemblRelease(release=100)

roux.query.ensembl.to_species_name(k: str) -> str

   Convert to species name.

   Parameters:
      **k** (*_type_*) -- taxonomic id.

   Returns:
      species name.

   Return type:
      str

roux.query.ensembl.to_taxid(k: str) -> str

   Convert to taxonomic ids.

   Parameters:
      **k** (*str*) -- species name.

   Returns:
      taxonomic id.

   Return type:
      str

roux.query.ensembl.to_transcript_id(k: str, ensembl: object) -> str

   Protein id to transcript id.

   Parameters:
      * **k** (*str*) -- protein id.

      * **ensembl** (*object*) -- ensembl object.

   Returns:
      transcript id.

   Return type:
      str

   -[ Notes ]-

   1. *ensembl* object.
         from pyensembl import EnsemblRelease ensembl
         EnsemblRelease(release=100)


Module contents
===============
