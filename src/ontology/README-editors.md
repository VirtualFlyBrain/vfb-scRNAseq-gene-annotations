These notes are for the EDITORS of VFB_scRNAseq_genes

This project was created using the [ontology development kit](https://github.com/INCATools/ontology-development-kit). See the site for details.

For more details on ontology management, please see the [OBO tutorial](https://github.com/jamesaoverton/obo-tutorial) or the [Gene Ontology Editors Tutorial](https://go-protege-tutorial.readthedocs.io/en/latest/)

You may also want to read the [GO ontology editors guide](http://go-ontology.readthedocs.org/)

## Requirements

 1. Protege (for editing)
 2. A git client (we assume command line git)
 3. [docker](https://www.docker.com/get-docker) (for managing releases)

## Editors Version

Make sure you have an ID range in the [idranges file](VFB_scRNAseq_genes-idranges.owl)

If you do not have one, get one from the maintainer of this repo.

The editors version is [VFB_scRNAseq_genes-edit.owl](VFB_scRNAseq_genes-edit.owl)

** DO NOT EDIT VFB_scRNAseq_genes.obo OR VFB_scRNAseq_genes.owl in the top level directory **

[../../VFB_scRNAseq_genes.owl](../../VFB_scRNAseq_genes.owl) is the release version

To edit, open the file in Protege. First make sure you have the repository cloned, see [the GitHub project](https://github.com/VirtualFlyBrain/vfb-scRNAseq-gene-annotations) for details.

You should discuss the git workflow you should use with the maintainer
of this repo, who should document it here. If you are the maintainer,
you can contact the odk developers for assistance. You may want to
copy the flow an existing project, for example GO: [Gene Ontology
Editors Tutorial](https://go-protege-tutorial.readthedocs.io/en/latest/).

In general, it is bad practice to commit changes to master. It is
better to make changes on a branch, and make Pull Requests.

## ID Ranges

These are stored in the file

 * [VFB_scRNAseq_genes-idranges.owl](VFB_scRNAseq_genes-idranges.owl)

** ONLY USE IDs WITHIN YOUR RANGE!! **

If you have only just set up this repository, modify the idranges file
	and add yourself or other editors. Note Protege does not read the file
- it is up to you to ensure correct Protege configuration.


### Setting ID ranges in Protege

We aim to put this up on the technical docs for OBO on http://obofoundry.org/

For now, consult the [GO Tutorial on configuring Protege](http://go-protege-tutorial.readthedocs.io/en/latest/Entities.html#new-entities)

## Imports

All import modules are in the [imports/](imports/) folder.

There are two ways to include new classes in an import module

 1. Reference an external ontology class in the edit ontology. In Protege: "add new entity", then paste in the PURL
 2. Add to the imports/ont_terms.txt file, for example imports/go_terms.txt

After doing this, you can run

`./run.sh make all_imports`

to regenerate imports.

Note: the ont_terms.txt file may include 'starter' classes seeded from
the ontology starter kit. It is safe to remove these.

## Release Manager notes

A release rebuilds the gene and FlyBase entity annotations from their sources and
commits the release files. Make one when the inputs have changed: new genes in
vfb-scRNAseq's or vfb-EPseq-ontology's `expression/FBgn_list.txt`, new entities in
either repo's `metadata/FlyBase_entity_list.txt`, or a new FlyBase release. The build
reads those lists from each repo's `main`, so merge the source PRs first.

You need [docker](https://www.docker.com/get-docker) (for the ODK image, which
[run.sh](run.sh) wraps) and access to FlyBase Chado (VFB's copy, else
chado.flybase.org).

**For a new FlyBase release**, first replace the FlyBase files the build reads from
`src/ontology/tmp/` (vfb-scRNAseq's weekly release check opens an issue for each FlyBase
release, listing these steps and any ids that changed):

* gene groups OBO: download it by hand (svn login needed) from the release's folder in
  https://svn.flybase.org/flybase/release_browse_lists/ to `tmp/gene_groups.obo`, then
  run `sh run.sh make components/gene_groups.obo`.
* the gene/transcript mapping, GO annotations and gene group data:
  `sh run.sh make fb_downloads FB_RELEASE=FB2026_04` (the new release's name). It prints
  the release (for the GO file, the date generated) from each file's header; check it is
  the new one. The build unzips each downloaded `.tsv.gz` over the previous `.tsv`.

1. Branch from an up-to-date `main`, named for the date:

        git checkout main && git pull
        git checkout -b release_YYYY-MM-DD

2. Build:

        cd src/ontology
        sh run_release.sh

    This runs `make prepare_release_notest -B` in the ODK container and copies
    `VFB_scRNAseq_genes.owl`, `VFB_scRNAseq_genes-base.owl` and
    `VFB_scRNAseq_genes-full.owl` to the top level. Their `owl:versionIRI` ends with
    today's date. `run.sh` runs docker with a terminal (`-it`): where there is none
    (e.g. a script or an agent) it stops with "cannot attach stdin to a TTY-enabled
    container"; run it as `script -q /dev/null sh run_release.sh < /dev/null` instead.

3. Check the build: no errors at the end of the log, the class count is about the
    same as the last release or larger (`grep -c '<owl:Class rdf:about' VFB_scRNAseq_genes.owl`),
    new entities have FlyBase labels, and the log has no "some FBgns not found"
    warning. Ids FlyBase Chado doesn't have get no labels; they are listed in
    `reports/missing_FB_entities.txt` (rewritten every build) and
    `reports/missing_FBgns.txt`, which is only written when a gene is missing, so an
    old copy can be left from an earlier build: check its date.

4. Commit the release files and open a PR titled `release files YYYY-MM-DD`:

        git add ../../VFB_scRNAseq_genes*.owl VFB_scRNAseq_genes-edit.owl imports/merged_import.owl
        git commit -m "release files YYYY-MM-DD"
        git push -u origin release_YYYY-MM-DD

    The diff is large (the files are reserialised); review the summary, not every line.

5. After the PR is merged, make a GitHub release from `main`
    (https://github.com/VirtualFlyBrain/vfb-scRNAseq-gene-annotations/releases/new):

    * tag `vYYYY-MM-DD`: the lowercase `v` is required and the date must match the
      `owl:versionIRI` of the release files. It cannot be changed afterwards.
    * title `YYYY-MM-DD`; notes saying what changed.
    * attach the three release files: `VFB_scRNAseq_genes.owl`,
      `VFB_scRNAseq_genes-base.owl` and `VFB_scRNAseq_genes-full.owl`.

    No more than one release per day.

6. Put it on VFB: run the `genes-publish` Argo workflow (VirtualFlyBrain/vfb-k8s
    `apps/pipeline/workflowtemplates/genes-publish.yaml`), which copies
    `VFB_scRNAseq_genes.owl` from this repo's `main` (parameter `ref`) into VFB's public
    OWL directory:

        argo -n pipeline submit --from wftmpl/genes-publish

    It refuses a file under half the size of the published one (`-p allow-shrink=true` if
    that is intended).

    VFB does not read the GitHub release. The next VFB data release loads the file.

# Travis Continuous Integration System

Check the build status here: [![Build Status](https://travis-ci.org/VirtualFlyBrain/vfb-scRNAseq-gene-annotations.svg?branch=master)](https://travis-ci.org/VirtualFlyBrain/vfb-scRNAseq-gene-annotations)

Note: if you have only just created this project you will need to authorize travis for this repo.

 1. Go to [https://travis-ci.org/profile/VirtualFlyBrain](https://travis-ci.org/profile/VirtualFlyBrain)
 2. click the "Sync account" button
 3. Click the tick symbol next to vfb-scRNAseq-gene-annotations

Travis builds should now be activated