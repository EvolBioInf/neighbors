# [`neighbors`](https://evolbio.files.academiccloud.de/s/xTY3kBmo8NysgJ2)
## Description
Identify target and neighbor genomes for marker discovery from whole
genome sequences. For an example application to over 100 bacterial
strains see our
[publication](https://pubmed.ncbi.nlm.nih.gov/39132289/).
## Introduction
Genetic markers are genomic regions that are common to a set of target
organisms and absent from all other organisms. This absence is often
tested by running marker candidates against comprehensive sequence
databases like [GenBank](https://www.ncbi.nlm.nih.gov/genbank/). Any
hit outside the targets is interpreted as cross-reactivity and
removed. However, for large candidate sets a search of
[GenBank](https://www.ncbi.nlm.nih.gov/genbank/) can be time
consuming. It is also not necessary, as evolution tells us the vast
majority of cross-reactive material is contained in the targets'
closest phylogenetic neighbors. The programs in `neighbors` help
identify the target and neighbor genomes listed in the current
assembly reports of
[GenBank](ftp.ncbi.nlm.nih.gov/genomes/ASSEMBLY_REPORTS/assembly_summary_genbank.txt),
and
[RefSeq](ftp.ncbi.nlm.nih.gov/genomes/ASSEMBLY_REPORTS/assembly_summary_refseq.txt). If
a genome is listed in both data sources, `neighbors` picks the RefSeq
accession.

Given a sample of target genomes and a sample of neighbor genomes
discovered with `neighbors`, the regions common to the targets that
are absent form the neighbors are good marker candidates. The program
[`fur`](https://github.com/evolbioinf/fur) is one example of a program
for identifying such regions. Once found, the sensitivity and
specificity of the marker candidates can be quantified using, for
example, the programs in [`prim`](https://github.com/evolbioinf/prim).

The [`neighbors`](https://neighbors.evolbio.mpg.de) web site gives
access to some of the facilities of this package.

## Authors
This software is written by the members of the Research Group
Bioinformatics a the Max-Planck-Institute for Evolutionary Biology,
Plön, Germany; contact [Bernhard
Haubold](https://www.evolbio.mpg.de/mitarbeiter/12020/) `haubold@evolbio.mpg.de` or
[Beatriz V. Mourato](https://beatrizvm.github.io/) `mourato@evolbio.mpg.de`

## Make the Programs
If you are on a Ubuntu system like Ubuntu on
[wsl](https://learn.microsoft.com/en-us/windows/wsl/install) under
MS-Windows or the [Ubuntu Docker
container](https://hub.docker.com/_/ubuntu), you can clone the
repository and change into it.
```
git clone https://github.com/evolbioinf/neighbors
cd neighbors
```
Then install the additional dependencies by running the script
[`setup.sh`](scripts/setup.sh).

```
bash scripts/setup.sh
```
Make the programs.
```
make
```
The directory `bin` now contains the ten executables of the
package. Put them somewhere in your `PATH`. Additional scripts are in
`scripts`.

The
[documentation](https://owncloud.gwdg.de/index.php/s/QC2FBA88HMHuiTB)
comes with a tutorial. To work through it, additional programs need to
be installed. Again, on Ubuntu you can run the script
[`setupTutorial.sh`](scripts/setupTutorial.sh).
```
bash scripts/setupTutorial.sh
```

## Make the Database
Get the database files and untar them.
```
curl https://neighbors.evolbio.mpg.de/data/neidbData.tgz -o neidbData.tgz
tar -xzvf neidbData.tgz
```
Change into `neidbData` and untar the taxonomy data.
```
cd neidbData
tar -xzvf taxdump.tar.gz
```
Run `makeNeiDb` to construct the database `neidb`.
```
makeNeiDb -d neidb
```

## Make the Documentation
Having run the basic setup, also setup the typesetting system.
```
bash scripts/setupDoc.sh
```
Generate the documentation in `doc/neighborsDoc.pdf`.
```
make doc
```

## Run Docker Container 
As an alternative to building `neighbors` from scratch, we also post it as a [docker
  container](https://hub.docker.com/r/itsers/neighbors). The container
  includes all programs needed to work through the tutorial in
  [`neighborsDoc.pdf`](https://owncloud.gwdg.de/index.php/s/QC2FBA88HMHuiTB).
```
docker pull itsers/neighbors
docker container run --detach-keys="ctrl-@" -h neighbors -it itsers/neighbors
```

## Make the Docker Container
The command
```
make docker
```
starts building a local copy of the docker image.
## License
[GNU General Public License](https://www.gnu.org/licenses/gpl.html)
