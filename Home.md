<html><body>
<!--StartFragment--><html><head></head><body><h1>Welcome to MetaWorks 2.0+ Wiki</h1>
<p><a href="https://github.com/yourusername/MetaWorks-2.0/stargazers"><img src="https://img.shields.io/github/stars/yourusername/MetaWorks-2.0?style=social" alt="GitHub stars"></a>
<a href="https://github.com/yourusername/MetaWorks-2.0/network/members"><img src="https://img.shields.io/github/forks/yourusername/MetaWorks-2.0?style=social" alt="GitHub forks"></a>
<a href="https://github.com/yourusername/MetaWorks-2.0/issues"><img src="https://img.shields.io/github/issues/yourusername/MetaWorks-2.0" alt="GitHub issues"></a></p>
<blockquote>
<p><strong>Enhanced MetaWorks Pipeline</strong>: An improved and extended version of the original MetaWorks multi-marker metabarcode processing pipeline</p>
</blockquote>
<h2>🚀 What's New in This Fork</h2>
<p>This enhanced version of MetaWorks builds upon the excellent foundation established by Porter &amp; Hajibabaei (2022), adding significant improvements:</p>
<ul>
<li>🐳 <strong>Docker Containerization</strong>: Complete containerized environment eliminates dependency conflicts and ensures reproducible results across systems</li>
<li>⚡ <strong>Parallel RDP Classifier</strong>: Multi-threaded taxonomic assignment dramatically reduces processing time for large datasets</li>
<li>🧩 <strong>Modular Architecture</strong>: Rules split into logical modules (preprocessing, denoising, pseudogene filtering) for easier maintenance and customization</li>
<li>🔧 <strong>Flexible Sample Input</strong>: Support for both CSV-based sample sheets and folder-based sample discovery</li>
<li>🐍 <strong>Enhanced Python Scripts</strong>: Modernized Python 3 scripts with improved error handling and performance</li>
<li>📊 <strong>Advanced Statistics</strong>: Comprehensive quality metrics and processing statistics at each pipeline step</li>
</ul>
<h2>📋 Quick Navigation</h2>

Section | Description
-- | --
Installation Guide | Step-by-step installation instructions
Quick Start | Get running in 10 minutes
Supported Markers | Complete list of supported metabarcoding markers
Workflows | Detailed workflow documentation
Configuration | Pipeline configuration options
Troubleshooting | Common issues and solutions
API Reference | Command-line interface documentation
Examples | Real-world usage examples
Contributing | How to contribute to this project


<h2>⚡ Key Features</h2>
<h3>Multi-Marker Processing</h3>
<p>Process multiple metabarcoding markers in a single, harmonized workflow using consistent bioinformatic approaches across all supported markers.</p>
<h3>Exact Sequence Variants (ESVs)</h3>
<p>Generate high-resolution ESVs or traditional OTUs with taxonomic assignments and confidence scores using the RDP Classifier.</p>
<h3>Scalable Architecture</h3>
<p>Built with Snakemake for reproducible, scalable processing on everything from laptops to high-performance computing clusters.</p>
<h3>Specialized Processing</h3>
<ul>
<li><strong>ITS markers</strong>: Automatic removal of flanking conserved rRNA regions</li>
<li><strong>Protein-coding markers</strong>: Pseudogene filtering using profile HMMs</li>
<li><strong>Quality control</strong>: Comprehensive read quality assessment and filtering</li>
</ul>
<h2>🎯 Use Cases</h2>
<p><strong>Research Applications</strong></p>
<ul>
<li>Biodiversity assessments</li>
<li>Environmental monitoring</li>
<li>Ecological studies</li>
<li>Taxonomic surveys</li>
</ul>
<p><strong>Operational Applications</strong></p>
<ul>
<li>Biomonitoring programs</li>
<li>Environmental impact assessments</li>
<li>Water quality monitoring</li>
<li>Conservation projects</li>
</ul>
<h2>📄 Original Citation</h2>
<p>If you use this enhanced pipeline, please cite the original MetaWorks paper:</p>
<blockquote>
<p>Porter, T. M., &amp; Hajibabaei, M. (2022). MetaWorks: A flexible, scalable bioinformatic pipeline for high-throughput multi-marker biodiversity assessments. <em>PLOS ONE</em>, 17(9), e0274260. <a href="https://doi.org/10.1371/journal.pone.0274260">doi:10.1371/journal.pone.0274260</a></p>
</blockquote>
<p><strong>Additional Citations:</strong></p>
<ul>
<li>COI classifier: Porter, T. M., &amp; Hajibabaei, M. (2018). <em>Scientific Reports</em>, 8, 4226.</li>
<li>Pseudogene filtering: Porter, T.M., &amp; Hajibabaei, M. (2021). <em>BMC Bioinformatics</em>, 22: 256.</li>
<li>RDP classifier: Wang, Q., et al. (2007). <em>Applied and Environmental Microbiology</em>, 73(16), 5261–5267.</li>
</ul>
<h2>🤝 Community &amp; Support</h2>
<ul>
<li><strong>Issues</strong>: <a href="https://github.com/yourusername/MetaWorks-2.0/issues">Report bugs or request features</a></li>
<li><strong>Discussions</strong>: <a href="https://github.com/yourusername/MetaWorks-2.0/discussions">Join community discussions</a></li>
<li><strong>Contributing</strong>: See our <a>Contributing Guidelines</a></li>
</ul>
<h2>🔗 Related Resources</h2>
<ul>
<li><a href="https://github.com/terrimporter/MetaWorks">Original MetaWorks Repository</a></li>
<li><a href="https://terrimporter.github.io/MetaWorksSite">Original MetaWorks Website</a></li>
<li><a href="https://github.com/Hajibabaei-Lab">Hajibabaei Lab</a></li>
</ul>
<hr>
<p><strong>Getting Started</strong>: Ready to dive in? Head to our <a>Installation Guide</a> or <a>Quick Start</a> to begin processing your metabarcoding data.</p></body></html><!--EndFragment-->
</body>
</html># Welcome to MetaWorks 2.0+ Wiki

[![GitHub stars](https://img.shields.io/github/stars/yourusername/MetaWorks-2.0?style=social)](https://github.com/yourusername/MetaWorks-2.0/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/yourusername/MetaWorks-2.0?style=social)](https://github.com/yourusername/MetaWorks-2.0/network/members)
[![GitHub issues](https://img.shields.io/github/issues/yourusername/MetaWorks-2.0)](https://github.com/yourusername/MetaWorks-2.0/issues)

> **Enhanced MetaWorks Pipeline**: An improved and extended version of the original MetaWorks multi-marker metabarcode processing pipeline

## 🚀 What's New in This Fork

This enhanced version of MetaWorks builds upon the excellent foundation established by Porter & Hajibabaei (2022), adding significant improvements:

- 🐳 **Docker Containerization**: Complete containerized environment eliminates dependency conflicts and ensures reproducible results across systems
- ⚡ **Parallel RDP Classifier**: Multi-threaded taxonomic assignment dramatically reduces processing time for large datasets
- 🧩 **Modular Architecture**: Rules split into logical modules (preprocessing, denoising, pseudogene filtering) for easier maintenance and customization  
- 🔧 **Flexible Sample Input**: Support for both CSV-based sample sheets and folder-based sample discovery
- 🐍 **Enhanced Python Scripts**: Modernized Python 3 scripts with improved error handling and performance
- 📊 **Advanced Statistics**: Comprehensive quality metrics and processing statistics at each pipeline step

## 📋 Quick Navigation

| Section | Description |
|---------|-------------|
| **[Installation Guide](Installation)** | Step-by-step installation instructions |
| **[Quick Start](Quick-Start)** | Get running in 10 minutes |
| **[Supported Markers](Supported-Markers)** | Complete list of supported metabarcoding markers |
| **[Workflows](Workflows)** | Detailed workflow documentation |
| **[Configuration](Configuration)** | Pipeline configuration options |
| **[Troubleshooting](Troubleshooting)** | Common issues and solutions |
| **[API Reference](API-Reference)** | Command-line interface documentation |
| **[Examples](Examples)** | Real-world usage examples |
| **[Contributing](Contributing)** | How to contribute to this project |

## 🧬 Supported Metabarcoding Markers

| Marker | Target Taxa | Classifier Available |
|--------|-------------|---------------------|
| **COI** | Animals, Eukaryotes | ✅ |
| **16S rRNA** | Bacteria, Archaea | ✅ |
| **ITS** | Fungi | ✅ |
| **rbcL** | Plants, Diatoms | ✅ |
| **12S** | Fish, Vertebrates | ✅ |
| **18S** | Eukaryotes | ✅ |
| **28S** | Fungi | ✅ |

## ⚡ Key Features

### Multi-Marker Processing
Process multiple metabarcoding markers in a single, harmonized workflow using consistent bioinformatic approaches across all supported markers.

### Exact Sequence Variants (ESVs)
Generate high-resolution ESVs or traditional OTUs with taxonomic assignments and confidence scores using the RDP Classifier.

### Scalable Architecture
Built with Snakemake for reproducible, scalable processing on everything from laptops to high-performance computing clusters.

### Specialized Processing
- **ITS markers**: Automatic removal of flanking conserved rRNA regions
- **Protein-coding markers**: Pseudogene filtering using profile HMMs
- **Quality control**: Comprehensive read quality assessment and filtering

## 🎯 Use Cases

**Research Applications**
- Biodiversity assessments
- Environmental monitoring
- Ecological studies
- Taxonomic surveys

**Operational Applications**
- Biomonitoring programs
- Environmental impact assessments
- Water quality monitoring
- Conservation projects

## 📄 Original Citation

If you use this enhanced pipeline, please cite the original MetaWorks paper:

> Porter, T. M., & Hajibabaei, M. (2022). MetaWorks: A flexible, scalable bioinformatic pipeline for high-throughput multi-marker biodiversity assessments. *PLOS ONE*, 17(9), e0274260. [[doi:10.1371/journal.pone.0274260](https://doi.org/10.1371/journal.pone.0274260)](https://doi.org/10.1371/journal.pone.0274260)

**Additional Citations:**
- COI classifier: Porter, T. M., & Hajibabaei, M. (2018). *Scientific Reports*, 8, 4226.
- Pseudogene filtering: Porter, T.M., & Hajibabaei, M. (2021). *BMC Bioinformatics*, 22: 256.
- RDP classifier: Wang, Q., et al. (2007). *Applied and Environmental Microbiology*, 73(16), 5261–5267.

## 🤝 Community & Support

- **Issues**: [[Report bugs or request features](https://github.com/yourusername/MetaWorks-2.0/issues)](https://github.com/yourusername/MetaWorks-2.0/issues)
- **Discussions**: [[Join community discussions](https://github.com/yourusername/MetaWorks-2.0/discussions)](https://github.com/yourusername/MetaWorks-2.0/discussions)
- **Contributing**: See our [Contributing Guidelines](Contributing)

## 🔗 Related Resources

- [[Original MetaWorks Repository](https://github.com/terrimporter/MetaWorks)](https://github.com/terrimporter/MetaWorks)
- [[Original MetaWorks Website](https://terrimporter.github.io/MetaWorksSite)](https://terrimporter.github.io/MetaWorksSite)
- [[Hajibabaei Lab](https://github.com/Hajibabaei-Lab)](https://github.com/Hajibabaei-Lab)

---

**Getting Started**: Ready to dive in? Head to our [Installation Guide](Installation) or [Quick Start](Quick-Start) to begin processing your metabarcoding data.
