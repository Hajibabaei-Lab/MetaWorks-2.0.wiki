# Configuration Guide

This guide covers all configuration options available in MetaWorks 2.0+ based on the actual pipeline structure. All parameters are set in YAML configuration files.

## 📋 Configuration File Structure

MetaWorks uses YAML configuration files to specify pipeline parameters. The main configuration file (`config_ESV.yaml`) contains all settings needed to run the pipeline.

### Basic File Structure
```yaml
# Sample identification and file location
sample_source: "folder"  # or "csv"
samples_csv: "samples.csv"
fastq_dir: "/path/to/raw/fastq/files"

# Output directory
dir: "COI_results"

# Processing parameters
pooling: 'Yes'
marker: 'COI'

# Tool-specific settings
SEQPREP: {...}
CUTADAPT: {...}
VSEARCH_DENOISE: {...}
RDP: {...}
```

## 📂 Input Data Configuration

### Sample Source Options

#### Option 1: Folder-based (Recommended)
```yaml
sample_source: "folder"
fastq_dir: "/path/to/MetaWorks/testing/COI_data"
```

**Requirements:**
- Files must follow naming convention: `sample_L001_R1_001.fastq.gz` and `sample_L001_R2_001.fastq.gz`
- All files in the specified directory
- Consistent naming across all samples

#### Option 2: CSV-based Sample List
```yaml
sample_source: "csv"
samples_csv: "samples.csv"
```

**CSV format:**
```csv
sample,path
sample1,/path/to/sample1_L001_R{read}_001.fastq.gz
sample2,/path/to/sample2_L001_R{read}_001.fastq.gz
```

### Output Directory
```yaml
dir: "COI"  # Creates directory for all pipeline outputs
```

**Generated structure:**
```
COI/
├── paired/           # Merged paired-end reads
├── trimmed/          # Adapter-trimmed sequences
├── stats/            # Processing statistics
├── results.csv       # Main results file
├── taxonomy.csv      # Taxonomic assignments
└── ESV.table         # Abundance matrix
```

## 🧬 Marker-Specific Configuration

### COI (Cytochrome c Oxidase I)
```yaml
marker: 'COI'
pseudogene_filtering: 'yes'
removal_type: 2  # HMM-based filtering
hmm: 'hmm/bold.hmm'
grep_type: 1
taxon1: '-e Arthropoda'

ORFFINDER:
    g: 5      # Invertebrate mitochondrial genetic code
    s: 2      # Any sense codon start
    ml: 30    # Minimum ORF length
    n: 'true' # Ignore nested ORFs
    strand: 'plus'
```

### 16S rRNA (Bacteria)
```yaml
marker: '16S'
pseudogene_filtering: 'no'

RDP:
    custom: 'no'
    c: 0
    f: "fixrank"
```

### 16S Vertebrate
```yaml
marker: '16S_vertebrate'
pseudogene_filtering: 'no'

RDP:
    custom: 'yes'
    t: "/path/to/16S_vertebrate_trained/rRNAClassifier.properties"
```

### ITS (Fungi)
```yaml
marker: 'ITS_fungi'
pseudogene_filtering: 'no'
ITSpart: 'ITS2'  # or 'ITS1'

RDP:
    custom: 'no'
    g: 'fungallsu'  # Options: 'fungallsu', 'fungalits_unite', 'fungalits_warcup'
```

### ITS (Plants)
```yaml
marker: 'ITS_plants'
pseudogene_filtering: 'no'
ITSpart: 'ITS2'

RDP:
    custom: 'yes'
    t: "/path/to/ITS_plants_trained/rRNAClassifier.properties"
```

### rbcL (Land Plants)
```yaml
marker: 'rbcL_landPlant'
pseudogene_filtering: 'yes'
removal_type: 1  # Longest ORF method

ORFFINDER:
    g: 1      # Standard genetic code
    s: 0      # ATG only
    ml: 100   # Minimum ORF length
    n: 'true'
    strand: 'plus'
```

### 12S (Fish/Vertebrates)
```yaml
marker: '12S_fish'  # or '12S_vertebrate'
pseudogene_filtering: 'no'

RDP:
    custom: 'yes'
    t: "/path/to/12S_fish_trained/rRNAClassifier.properties"
```

### 18S (Eukaryotes)
```yaml
marker: '18S_eukaryota'  # or '18S_diatom'
pseudogene_filtering: 'no'

RDP:
    custom: 'yes'
    t: "/path/to/18S_eukaryota_trained/rRNAClassifier.properties"
```

## ⚙️ Read Processing Parameters

### Read Pairing (SeqPrep)
```yaml
SEQPREP:
    q: 13     # Phred quality cutoff for overlap (default 13)
    o: 25     # Minimum overlap length (bp)
    m: 0.02   # Maximum fraction of mismatches in overlap
    n: 0.90   # Minimum fraction of matching overlap
```

### Adapter/Primer Trimming (CutAdapt)
```yaml
CUTADAPT:
    fasta: "/path/to/adapters_anchored.fasta"
    m: 150        # Minimum sequence length after trimming
    q: "20,20"    # Quality cutoffs (5' end, 3' end)
    e: 0.1        # Error rate (fraction of mismatches allowed)
    O: 3          # Minimum adapter overlap
    mn: 3         # Maximum number of N's
    rc: "Yes"     # Enable reverse complement search
```

### Denoising Strategy
```yaml
pooling: 'Yes'  # Global pooling (recommended)
# OR
pooling: 'No'   # Per-sample processing

VSEARCH_DENOISE:
    minsize: 8  # Minimum cluster size to retain
```

**Pooling Decision:**
- `'Yes'`: Better for rare sequence detection, consistent ESV definitions
- `'No'`: Lower memory usage, suitable for discovery of diversity at each individual sample site (may remove rare sequences)

## 🧮 Taxonomic Assignment Configuration

### RDP Classifier Settings
```yaml
RDP:
    memory: "10g"    # Memory allocation for RDP classifier
    custom: 'yes'    # Use custom-trained classifier
    t: "/path/to/rRNAClassifier.properties"  # Path to classifier
```
### Built-in RDP Classifiers
```yaml
RDP:
    custom: 'no'
    # For 16S:
    c: 0
    f: "fixrank"
    # For fungal markers:
    g: 'fungallsu'  # Options: 'fungallsu', 'fungalits_unite', 'fungalits_warcup'
```

### Threading Configuration
```yaml
VSEARCH_TABLE:
    t: 4  # Number of threads for ESV table creation
```

## 🧬 Pseudogene Filtering Configuration

### Enable/Disable Pseudogene Filtering
```yaml
pseudogene_filtering: 'yes'  # For protein-coding genes (COI, rbcL)
pseudogene_filtering: 'no'   # For rRNA genes (16S, ITS, 18S, 28S)
```

### Method 1: Longest ORF Filtering
```yaml
removal_type: 1

ORFFINDER:
    g: 5          # Genetic code (5 for invertebrate mito, 2 for vertebrate mito, 1 for standard)
    s: 2          # Start codon (0=ATG only, 1=ATG+alternatives, 2=any sense codon)
    ml: 30        # Minimum ORF length
    n: 'true'     # Ignore nested ORFs
    strand: 'plus' # Strand to analyze ('plus', 'minus', 'both')
```

**Genetic Code Selection:**
- `1`: Standard/universal genetic code (rbcL, nuclear genes)
- `2`: Vertebrate mitochondrial code (COI vertebrates)
- `5`: Invertebrate mitochondrial code (COI invertebrates)

### Method 2: HMM Profile Filtering (COI only)
```yaml
removal_type: 2
hmm: 'hmm/bold.hmm'  # Path to HMM profile
grep_type: 1         # Simple grep (1) or compound grep (2)
taxon1: '-e Arthropoda'     # Primary taxonomic filter
taxon2: '-v Chordata'       # Secondary taxonomic filter (if grep_type: 2)
```

**Taxonomic Filtering Examples:**
```yaml
# Target arthropods only
grep_type: 1
taxon1: '-e Arthropoda'

# Target invertebrates (all metazoa except vertebrates)
grep_type: 2
taxon1: '-e Metazoa'
taxon2: '-v Chordata'

# Target vertebrates only
grep_type: 1
taxon1: '-e Chordata'
```

## 📊 Output Configuration

### Report Format
```yaml
report_type: 1  # Combined results file (recommended for <500 samples)
report_type: 2  # Separate component files (recommended for >500 samples)
```

### Output Headers
The pipeline automatically selects appropriate headers based on marker type. Headers are predefined for different taxonomic classification depths:

```yaml
HEADER:
    # These are automatically selected - don't modify unless needed
    condition6: 'GlobalESV,SampleName,ESVsize,ESVseq,Strand,Root,RootRank,rBP,...'
    condition7: 'GlobalESV,SampleName,ESVsize,ESVseq,Strand,Domain,DomainRank,dBP,...'
    # ... additional header formats
```

## ✅ Configuration Validation

### Pre-run Checks
```bash
# Verify paths exist
ls -la /path/to/fastq/dir/
ls -la /path/to/classifier/rRNAClassifier.properties
ls -la /path/to/adapters_anchored.fasta

# Test configuration syntax
snakemake --configfile config_ESV.yaml --dry-run

# Validate file naming
ls /path/to/fastq/dir/*_L001_R1_001.fastq.gz
ls /path/to/fastq/dir/*_L001_R2_001.fastq.gz
```

### Common Configuration Errors
1. **Incorrect file paths**: Use absolute paths or verify relative paths
2. **Wrong marker name**: Must match exactly (case-sensitive)
3. **Incompatible pseudogene settings**: Don't use pseudogene filtering with rRNA markers
4. **Memory allocation**: Ensure RDP memory setting doesn't exceed available RAM
5. **File naming**: Ensure FASTQ files follow required naming convention

---

**Next Steps**: 
- Test your configuration with a dry run
- Start with a small subset of samples
- Monitor resource usage during initial runs
- Adjust parameters based on results quality