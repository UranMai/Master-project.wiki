https://science.sciencemag.org/content/sci/suppl/2019/05/01/364.6439.480.DC1/aav5095_Gaiha_SM.pdf

[RING. Bonds conditions](http://old.protein.bio.unipd.it/ring/about)

### Bonds' energies
Table of bonds and their energies defined here https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4987896/

<img src="https://user-images.githubusercontent.com/54233946/108077355-7c166f00-707d-11eb-981b-b477c2610fdf.jpg" width="550" height="400">

### RSA
RSA - relative accessible surface area (relative solvent accessibility) of amino acid residue.\
Measure of residue solvent exposure, in other words the extent of accessibility of acid to solvent (water)

`RSA = ASA/MaxASA`

ASA - solvent-accessible solvent area,\
MaxASA - max solvent area for acid, taken from Rose (1985) _!maybe change to Tein (2013)_

### Bfactor
Bfactor - temp factor, reflects to atomic fluctuations

### Salt Bridges
[_J. E. Donald, D. W. Kulp, W. F. DeGrado, Salt bridges: Geometrically specific, designable interactions._](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3069487/)

Anionic acids: ASP, GLU\
Cationic acids: LYS, ARG, HIS (TYR, SER)

1. Barlow and Thornton. **Distance cutoff of 4 Å between N-O atom pairs** as a definition of salt bridge formation. Greater than this distance apart do not qualify as forming a salt bridge\
Kumar and Nussinov. Distance cutoff of 4 Å between functional group centroids

### Hydrogen bonds
https://sci-hub.se/https://doi.org/10.1002/prot.22248

http://pubs.sciepub.com/ajme/3/2/3/index.html

Donor and acceptor atoms of polar sidechains are defined from the article and released in functions `isDonor()` and `isAcceptor()`\
**Distance criterion: b/w donor and acceptor < 3.5 A**\
**Angles criterion: DHA angle > 90 (donor-hydrogen-acceptor)**\
Hydrogen bonds between polar sidechains and mainchain/sidechain atom groups:\
Hydrogen bonds between polar sidechains and water:\
* HA distance < 2.52 for SC as a donor
* 2.72 < DA distance <3.25 for SC as an acceptor

### Pi-Pi interactions
* https://pubs.rsc.org/en/content/articlelanding/2016/sc/c5sc01386k#!divAbstract
* https://sci-hub.se/10.1016/0022-2836(91)90271-7#
* https://www.jbc.org/content/273/25/15458.full.pdf

Involved aromatic side chain rings of acids: HIS, TYR, TRP, PHE\
Consider 2 cases of angle b/w normals to ring planes of acids (pipi_angle): 
1. pipi_angle < 90 and
2. pipi_angle < 90

Constraints: 
1. distance b/w centres of rings <= 4.4 A & pipi_angle < 30
2. distance b/w centres of rings <= 5.5 A & 60 < pipi_angle < 120

version2: distance < 6 A

### Pi-Cation interactions
* https://en.wikipedia.org/wiki/Cation%E2%80%93pi_interaction
* https://www.pnas.org/content/96/17/9459
* https://pubs.rsc.org/en/content/articlelanding/2018/sc/c7sc04905f#fn1

We assume Lys and Arg are always protonated.\
Cationic sidechain (Lys or Arg (more likely)) and Aromatic sidechain (Phe, Tyr, or Trp)\
Distance cutoff - 6 A and angle < 30 defined [here](https://sci-hub.se/10.1006/jmbi.1994.1022) and [here](https://www.pnas.org/content/96/17/9459)

### Other variants ([anion-Pi](https://pubs.rsc.org/en/content/articlelanding/2016/sc/c5sc01386k#!divAbstract))
<img src="https://user-images.githubusercontent.com/54233946/108218950-45585b80-7146-11eb-8e1d-ecf2da264ef6.gif" width="250" height="200">


### Disulfide 
* https://academic.oup.com/peds/article/17/11/795/1632483

CYS amino acids with S atoms, with distance cutoff < 3A (used in RING web server).\
(in article 2.3 A is used)

### Van der Waals interactions
VdW radii taken from https://sci-hub.se/https://doi.org/10.1021/j100785a001#
* https://en.wikipedia.org/wiki/Lennard-Jones_potential
Distance cutoff [criteria](https://sci-hub.se/https://doi.org/10.1039/B206867B)

### Metal bonds
* https://sci-hub.se/https://doi.org/10.1107/S0907444906014594#

