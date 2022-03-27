roux.query package
******************


Submodules
==========


roux.query.biomart module
=========================

roux.query.biomart.get_ensembl_dataset_name(x)

roux.query.biomart.query(species, release, attributes=None, filters=None, databasep='data/database', dataset_name=None, force=False, **kws_query)

      filters={
         # REMOVE: mitochondria/sex chr
            'chromosome_name':[str(i) for i in list(range(1,23))],

         # REMOVE: non protein coding
            'biotype':['protein_coding'], }

   TODO: restrict to a ensembl release version


roux.query.ensembl module
=========================

roux.query.ensembl.convert_coords_human_assemblies(release, chrom, start, end, frm=38, to=37, test=False, force=False)

roux.query.ensembl.coords2geneid(x, biotype='protein_coding')

roux.query.ensembl.geneid2homology(x='ENSG00000148584', release=100, homologytype='orthologues', outd='data/database', force=False)

   Gene id to homology.

      outp='data/database/'+replacemany(p.split(';content-
      type')[0],{'https://':'','?':'/',';':'/'})+'.json'

   Ref: f"https://e{release}.rest.ensembl.org/documentation/info/homo
   logy_ensemblgene

roux.query.ensembl.get_utr_sequence(ensembl, x, loc='five')

   from pyensembl import EnsemblRelease ensembl
   EnsemblRelease(release=100)

roux.query.ensembl.gid2dnaseq(id, ensembl)

   from pyensembl import EnsemblRelease ensembl
   EnsemblRelease(release=100)

roux.query.ensembl.gid2gname(id, ensembl)

   from pyensembl import EnsemblRelease ensembl
   EnsemblRelease(release=100)

roux.query.ensembl.gid2pid_longest(gid, ensembl)

   from pyensembl import EnsemblRelease ensembl
   EnsemblRelease(release=100)

roux.query.ensembl.gname2gid(name, ensembl)

   from pyensembl import EnsemblRelease ensembl
   EnsemblRelease(release=100)

roux.query.ensembl.is_protein_coding(x, ensembl, geneid=True)

   from pyensembl import EnsemblRelease ensembl
   EnsemblRelease(release=100)

roux.query.ensembl.map_id(df1, gene_id, release, release_to, out='df', test=False)

   gene_id='ENSG00000187990',release=75,release_to=100,

   ## m:m mappings are possible ## e.g. https://useast.ensembl.org/Ho
   mo_sapiens/Gene/Idhistory?db=core;g=ENSG00000276410;r=6:26043227-2
   6043713;t=ENST00000615966

roux.query.ensembl.map_ids(srcp, dbp, ids, release=75, release_to=100, species='human', test=False)

   srcp='deps/ensembl-tools/scripts/id_history_converter/IDmapper.pl',
   dbp='data/database/ensembl_id_history_converter/db.pqt',
   ids=ensembl.gene_ids(),

roux.query.ensembl.map_ids_(ids, df00, release, release_to)

roux.query.ensembl.pid2domains(x, release, species='homo_sapiens', outd='data/database', force=False)

roux.query.ensembl.pid2prtseq(id, ensembl, length=False)

   from pyensembl import EnsemblRelease ensembl
   EnsemblRelease(release=100)

roux.query.ensembl.pid2tid(protein_id, ensembl)

   from pyensembl import EnsemblRelease ensembl
   EnsemblRelease(release=100)

roux.query.ensembl.proteinid2domains(x, release, species='homo_sapiens', outd='data/database', force=False)

roux.query.ensembl.read_idmapper_output(outp)

roux.query.ensembl.rest(ids, function='lookup', target_taxon='9606', release='100', format_='full', test=False, **kws)

roux.query.ensembl.taxid2name(k)

roux.query.ensembl.taxname2id(k)

roux.query.ensembl.tid2cdsseq(id, ensembl)

   from pyensembl import EnsemblRelease ensembl
   EnsemblRelease(release=100)

roux.query.ensembl.tid2gid(id, ensembl)

   from pyensembl import EnsemblRelease ensembl
   EnsemblRelease(release=100)

roux.query.ensembl.tid2pid(id, ensembl)

   from pyensembl import EnsemblRelease ensembl
   EnsemblRelease(release=100)

roux.query.ensembl.tid2prtseq(id, ensembl)

   from pyensembl import EnsemblRelease ensembl
   EnsemblRelease(release=100)


Module contents
===============
