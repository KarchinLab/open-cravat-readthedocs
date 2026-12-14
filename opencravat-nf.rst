========================
Nextflow (opencravat-nf)
========================

`opencravat-nf <https://github.com/KarchinLab/opencravat-nf>`_ is a
`Nextflow <https://www.nextflow.io/>`_ pipeline that runs OpenCRAVAT. It
installs requested annotators, annotates variant files, and writes
the SQLite results and reports like ``oc run``. Nextflow handles the
software (Docker, Singularity, Apptainer or Conda), the compute (laptop, HPC
scheduler, AWS Batch, Seqera Platform and others), running parallel batches and merging results, and restarting failed runs
with ``-resume``.

Use ``opencravat-nf`` to:

- annotate many files, in parallel on a cluster or in the cloud
- annotate the output of an nf-core variant-calling pipeline
  (`sarek <https://nf-co.re/sarek>`_,
  `raredisease <https://nf-co.re/raredisease>`_ or
  `oncoanalyser <https://nf-co.re/oncoanalyser>`_) via Nextflow
- add OpenCRAVAT annotations to an `Exomiser <https://exomiser.readthedocs.io>`_
  shortlist of candidate variants
- prepare somatic variants for mutational-signature analysis with
  `nf-core/sigprofiler <https://nf-co.re/modules/sigprofiler>`_
- repeat a run later with exactly the same annotator versions

The pipeline is built on the `nf-core <https://nf-co.re/>`_ template,
and will operate with the usual style of a sample sheet naming the
input files, and uses usual nf-core options (``-profile``,
``-params-file``, institutional configs).

.. image:: figures/opencravat-nf_metro_map.svg
  :width: 700
  :alt: opencravat-nf workflow: input variants go through OPENCRAVAT_SETUP,
        then OC_BATCH and OPENCRAVAT_MERGEREPORT to produce SQLite results and
        reports, or through OPENCRAVAT_VCFANNO to produce annotated VCF.

Steps in the pipeline
=====================

The pipeline has three steps:

1. ``OPENCRAVAT_SETUP`` downloads selected annotators, plus the genome
   mappers and reporters they need, into an OpenCRAVAT modules directory.
2. ``OC_BATCH`` annotates the input files with ``oc run``, in one batch or in
   several batches at once.
3. ``OPENCRAVAT_MERGEREPORT`` merges the batch results with
   ``oc util mergesqlite`` and writes reports with
   ``oc report``.

With ``--vcfanno``, step 2 runs ``oc vcfanno`` instead (see
:doc:`VCFAnno`) and step 3 is skipped: the output is annotated VCF only.

Quick start
===========

Running locally requires `Nextflow
<https://www.nextflow.io/docs/latest/install.html>`_ and a container
engine such as Docker or Singularity. Platforms such as Seqera can
also import the GitHub pipeline. A local installation of OpenCRAVAT is
not required, containers will be downloaded that match the pipeline's
versions.

First check that the setup works with the bundled test data:

::

  nextflow run KarchinLab/opencravat-nf -profile test,docker --outdir ./test_results

Then write a samplesheet listing the input files:

::

  input,genome,label,format
  sample1.vcf.gz,hg38,,
  cohortA.vcf.gz,hg38,cohort_a,
  sample3.hgvs.txt,hg19,sample3,hgvs

and run the pipeline:

::

  nextflow run KarchinLab/opencravat-nf \
    -profile docker \
    --input samplesheet.csv \
    --annotators clinvar,gnomad4,revel \
    --reports tsv,vcf \
    --outdir ./results

Annotator names are the module names from the
`OpenCRAVAT store <https://run.opencravat.org/submit/nocache/index.html?store>`_.
``--reports`` accepts ``tsv``, ``vcf``, ``excel`` and ``sigprofiler``; in
general ``--reports <name>`` runs the store's ``<name>reporter`` module, so any
reporter in the store can be requested this way.

For a reproducible run, pin a pipeline release with ``-r <version>`` (see the
`releases page <https://github.com/KarchinLab/opencravat-nf/releases>`_).

Samplesheet
===========

The samplesheet is a CSV file with a header row. Only ``input`` is required.

.. list-table::
   :header-rows: 1
   :widths: 15 85

   * - Column
     - Description
   * - ``input``
     - Variant file: VCF, CRAVAT, old CRAVAT, ClinGen or HGVS.
   * - ``genome``
     - ``hg38``, ``hg19`` or ``hg18``. If empty, ``--genome`` is used
       (default ``hg38``).
   * - ``label``
     - Optional. Names this row's output when it is kept separate, and
       prefixes its sample IDs when its result also holds samples from other
       files.
   * - ``format``
     - Optional. ``vcf``, ``cravat``, ``oldcravat``, ``clingen`` or ``hgvs``,
       passed to ``oc run -i``. If empty, OpenCRAVAT detects the format.


Batching and merging
====================

By default every input file is annotated in a single ``oc run`` and the
result is one SQLite file. For large inputs, split the work:

- ``--batch_size 1`` annotates each file separately and in parallel, then
  merges the results into one SQLite file.
- ``--batch_size 1 --merge false`` annotates each file separately and keeps a
  separate result for each.
- ``--batch_size N`` puts *N* files in each batch.

All rows in a batch must use the same genome and the same ``format``; the
pipeline stops with an error if they don't.

When a result holds samples from more than one input file, sample IDs are
prefixed with the row's label and file extension,
``<label>.<extension>__<sample id>`` (for example
``tumor1.gz__NA00001``), so that samples with the same name in different files
stay distinct. Set ``label`` in the samplesheet to control these IDs.

Annotating output from other pipelines
======================================

``opencravat-nf`` can read the output of three nf-core pipelines and of Exomiser
directly as input, without a samplesheet. Set ``--input_format`` and
give ``--genome`` explicitly, since these tools name assemblies differently
(for example ``GATK.GRCh38``, ``GRCh38`` or ``38`` are all ``hg38``).

.. list-table::
   :header-rows: 1
   :widths: 20 40 40

   * - ``--input_format``
     - ``--input``
     - Files annotated
   * - ``sarek``
     - ``<sarek outdir>/csv/variantcalled.csv``
     - Every VCF listed, one per sample and variant caller
   * - ``raredisease``
     - The raredisease output directory
     - ``call_snv/genome/*_snv.vcf.gz``, one per case
   * - ``oncoanalyser``
     - The oncoanalyser output directory
     - ``*/purple/*.purple.somatic.vcf.gz``, one per tumor
   * - ``exomiser``
     - The `Exomiser <https://exomiser.readthedocs.io>`_ results directory
     - ``*.vcf.gz``, one per analysis. Exomiser writes VCF only when its
       ``outputFormats`` includes ``VCF``.

For example, after a sarek run:

::

  nextflow run KarchinLab/opencravat-nf \
    -profile docker \
    --input sarek_out/csv/variantcalled.csv \
    --input_format sarek \
    --genome hg38 \
    --annotators clinvar,gnomad4 \
    --reports tsv \
    --outdir oc_out

Fast VCF mode
=============

``--vcfanno`` runs :doc:`oc vcfanno <VCFAnno>` instead of ``oc run``. It adds
OpenCRAVAT annotations to the INFO field of each input VCF and skips the
SQLite database, which makes it much faster on large, many-sample VCFs. Each
input file is annotated separately, ``--reports`` and ``--report_filter`` do
not apply, and every input must be VCF.

Filtering reports for downstream analyses
=========================================

OpenCRAVAT annotations can be used to filter variants to those of highest interest before using them in downstream pipleines such as rare-disease inheritance and ranking (e.g. nf-core/raredisease), or phenotype-driven prioritization (e.g. exomiser/exomiser-nf).

``--report_filter`` takes an OpenCRAVAT filter file, a JSON tree of
``and``/``or`` rules over annotation columns, and applies it when writing
reports. The SQLite result still holds every variant; only the report files are
filtered. The rules must sit under a top-level ``"variant"`` key (a filter
without it is silently ignored), and every column a rule uses must come from an
annotator in the run:

::

  {
    "variant": {
      "operator": "and",
      "rules": [
        { "column": "base__so", "test": "in", "value": ["MIS", "STG", "FSI", "FSD"] },
        { "column": "gnomad4__af", "test": "lessThan", "value": 0.01 }
      ]
    }
  }

The pipeline ships an example,
``assets/report_filters/spliceai_or_coding.json``, which keeps
protein-altering coding variants and intronic variants with a SpliceAI delta
score of 0.5 or more. It needs ``spliceai`` in ``--annotators``.

Reusing modules and pinning versions
====================================

A first run downloads about 1 GB of base modules (genome mappers and
reporters) plus the selected annotators. To avoid downloading them
again, save the modules directory once and reuse it:

::

  # build and save it
  nextflow run KarchinLab/opencravat-nf -profile docker \
    --input samplesheet.csv --annotators clinvar,gnomad4 \
    --save_modules_dir --outdir ./results

  # reuse it
  nextflow run KarchinLab/opencravat-nf -profile docker \
    --input samplesheet.csv --modules_dir ./results/modules \
    --outdir ./results2

If ``--annotators`` is used with ``--modules_dir``, the new
modules are installed into a copy in the work directory. The original
directory is never changed.

Each run that builds a modules directory records the exact module versions in
``<outdir>/pipeline_info/oc-modules.lock.json`` (the output of
``oc module freeze``). Pass that file as ``--annotator_lock_file`` to repeat
the run with the same module versions.

Modules are downloaded from the OpenCRAVAT :doc:`AWS Open Data <AWS-OpenData>`
mirrors: the ``eu-west-2`` mirror when the run's AWS region starts with
``eu-``, otherwise the ``us-east-1`` mirror. Set ``--oc_store_url`` to choose
a different source.

Output
======

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - File
     - Contents
   * - ``opencravat/<name>.sqlite``
     - All annotation results. Open it with ``oc gui`` or upload it to the
       `OpenCRAVAT server <https://run.opencravat.org>`_
       (see :doc:`3.-Viewing-Results`).
   * - ``opencravat/<name>.variant.tsv``
     - With ``--reports tsv``.
   * - ``opencravat/<name>.vcf``
     - With ``--reports vcf``.
   * - ``opencravat/<name>.xlsx``
     - With ``--reports excel``.
   * - ``opencravat/<name>.sigprofiler.tsv``
     - With ``--reports sigprofiler``. One row per variant and sample
       (``chr``, ``Indiv``, ``from``, ``to``, ``ref``, ``alt``, ``NV``), ready
       for the `nf-core/sigprofiler <https://nf-co.re/modules/sigprofiler>`_
       module. Single-base substitutions only, by default.
   * - ``opencravat/<name>.oc.vcf.gz``
     - With ``--vcfanno``, instead of the files above.
   * - ``pipeline_info/oc-modules.lock.json``
     - Module versions used, for ``--annotator_lock_file``.
   * - ``pipeline_info/``
     - Nextflow execution report, timeline, trace, software versions and
       parameters.
   * - ``modules/``
     - With ``--save_modules_dir``.

``<name>`` is ``--outname`` if set. Otherwise a single input keeps its own
name, and a merge of several inputs is called ``combined``. With
``--merge false`` each batch gets its own set of files, named after the row's
``label`` or input file name.

Citation
========

Please cite ``opencravat-nf`` as
`doi:10.5281/zenodo.24677674 <https://doi.org/10.5281/zenodo.24677674>`_,
along with OpenCRAVAT itself and the annotators you used.

More information
================

- `Source code and README <https://github.com/KarchinLab/opencravat-nf>`_
- `Usage documentation <https://github.com/KarchinLab/opencravat-nf/blob/main/docs/usage.md>`_
- `Output documentation <https://github.com/KarchinLab/opencravat-nf/blob/main/docs/output.md>`_
- `Issues <https://github.com/KarchinLab/opencravat-nf/issues>`_
