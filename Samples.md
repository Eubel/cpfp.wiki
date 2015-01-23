#Fun with beta-globin
Beta globine ([PDB-ID 1HHO](http://www.rcsb.org/pdb/explore/explore.do?structureId=1hho)) is an alpha helical protein which carries oxygen in your blood.
You can load a structure of beta globin using rsync and the [DSSP server](http://swift.cmbi.ru.nl/gv/dssp/):
```bash
$ rsync -avz rsync://rsync.cmbi.ru.nl/dssp/1hho.dssp ~/1hho.dssp
```
Next, clone the CPFP reposity in your java project and import the folbetaGlobine.chains()[0]lowing packages:
```Java
import cpfp.agents.DsspAgent;
import cpfp.obj.*;
```
Then you can create your DSSP structure in any method:
```Java
DsspStructure globine = DsspAgent.getStructureFromFile("/home/yourUsername/1hho.dssp");
```
Each molecule in the structure file (here 1hho.dssp) is one chain. Here you have both alpha and beta globin in the file.
```Java
Chain betaGlobine = globine.chains()[1];
```
Then you have access to all amino acids of beta globin:
```Java
//get the name of an amino acid (here G15 for glycine at the position 15)
String gly15 = betaGlobine.chains()[0].aminoAcids()[14].toString();

// get the first psi angle in the first Chain of betaGlobine
double firstPsi = betaGlobine.chains()[0].aminoAcids()[0].psi();
System.out.println("first psi: " + firstPsi);

// get the Phi of Gly-15 in the first Chain (1HHO:1)
double phiOfS3ChainA = betaGlobine.chains()[0].aminoAcids()[14].phi();
System.out.println("15th phi: " + phiOfS3ChainA);
```