```
import pysam
import singlecellmultiomics.molecule
import singlecellmultiomics.fragment
import pysamiterators
alignments = pysam.AlignmentFile('my_bam.bam')
reference = pysamiterators.iterators.CachedFasta( pysam.FastaFile('my_reference.fasta' ) )
taps = singlecellmultiomics.molecule.TAPS(reference=reference)

with pysam.AlignmentFile('output.bam' , "wb",header=alignments.header) as output:
    for i,molecule in  enumerate( 
            singlecellmultiomics.molecule.MoleculeIterator(
                alignments=alignments,
                moleculeClass=singlecellmultiomics.molecule.NlaIIIMolecule,
                fragmentClass=singlecellmultiomics.fragment.NLAIIIFragment,
                molecule_class_args={
                    'reference':reference,
                    'site_has_to_be_mapped':True
                }      
            , contig=contig
            )):
        molecule.write_pysam(output)
```