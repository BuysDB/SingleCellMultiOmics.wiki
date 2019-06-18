Imports for this example:
```
import IPython.display
import singlecellmultiomics.universalBamTagger.universalBamTagger as ut
import singlecellmultiomics.bamProcessing.alignment_view as av
import pysamiterators.iterators as pits
import itertools
```

```
with pysam.AlignmentFile('example.bam') as af:
    for molecule in ut.MoleculeIterator(alignmentfile=af):
        if len(molecule)>=3: # Select a molecule with at least 3 fragments of evidence
            break
```
### Molecule data structure
Example molecule: (List of fragment pairs: (R1,R2),(R1,R2)
```
[(<pysam.libcalignedsegment.AlignedSegment at 0x7fb2d79378e8>,
  <pysam.libcalignedsegment.AlignedSegment at 0x7fb2d7c83228>),
 (<pysam.libcalignedsegment.AlignedSegment at 0x7fb2d7c83d68>,
  <pysam.libcalignedsegment.AlignedSegment at 0x7fb2d7c83408>)]
```

### Molecule sample selection

Select only molecules from Sample_A, molecules containing SM tag == "Sample_A"
```
with pysam.AlignmentFile('example.bam') as af:
    for molecule in ut.MoleculeIterator(alignmentfile=af, sample_select='Sample_A'):
        pass
```

Select only molecules from Sample_A, Sample_B or Sample_X. Any iterable can be used, like a list or set.
```
with pysam.AlignmentFile('example.bam') as af:
    for molecule in ut.MoleculeIterator(alignmentfile=af, 
                                        sample_select=set(('Sample_A','Sample_B','Sample_X'))):
        pass
```
### Molecule assignment Hamming distance
To allow for some sequencing errors in the unique molecular identifier (UMI).

Allow a single base to be different in assigning reads to a molecule:
```
with pysam.AlignmentFile('example.bam') as af:
    for molecule in ut.MoleculeIterator(alignmentfile=af,umi_hamming_distance=1):
        pass
```

## Random primers / RT reactions
The placement and sequence of the random primer is informative about how many reverse transcription reactions captured the molecule. 
The following code obtains all reverse transcription reactions and associated reads for one molecule:
```
for i,(random_primer, reads) in enumerate( ut.molecule_to_random_primer_dict(molecule).items()):
    print(i,random_primer, f'RT reaction yielding {len(reads)} reads')
```

Results in:
```
0 (11601, 'CACCAG') RT reaction yielding 2 reads
1 (11603, 'CAAGCA') RT reaction yielding 1 reads
2 (11603, 'CCAACA') RT reaction yielding 1 reads
3 (11527, 'TGGGTT') RT reaction yielding 1 reads
```

### Visualisation of the molecule (HTML alignment visualisation)

```
# Obtain the span of the molecule, (Where on the reference does the molecule map)
chrom, start_span, end_span = pits.getListSpanningCoordinates(
    itertools.chain.from_iterable( molecule ))
# Create header which indicates where the molecule maps:
html = f"<h3>{chrom}:{start_span}-{end_span}</h3>"
for i,(random_primer, reads) in enumerate( ut.molecule_to_random_primer_dict(molecule).items()): 
    html+=av.visualise_molecule(
        reads,start_span=start_span, end_span= end_span,reference=reference,
        show_reference=(i==0) # Only show reference sequence for the first read pair
    )
```
# Show the HTML in a jupyter notebook
```
import IPython.display
IPython.display.HTML( html )
```


