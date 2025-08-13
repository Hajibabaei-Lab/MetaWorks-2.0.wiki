# 🧬 MetaWorks Installation Guide

MetaWorks is a powerful bioinformatics pipeline for processing environmental DNA sequences. This guide provides multiple installation methods to get MetaWorks running smoothly on your system! 🚀

## 📋 Prerequisites

Before installing MetaWorks, ensure you have the following essentials:

- 💾 At least 8GB of RAM (16GB+ recommended for optimal performance)
- 💿 10GB+ of free disk space
- 🌐 Internet connection for downloading dependencies

## 🔧 Installation Methods

### Method 1: 🐳 Docker Installation (Recommended)

Docker provides the easiest and most reproducible way to install MetaWorks with all dependencies pre-configured. It's like having a complete lab setup in a container!

#### Step 1: Install Docker

Docker is available for all major operating systems. If you don't have Docker installed:

**Download Docker Desktop** from [[Docker](https://www.docker.com/products/docker-desktop)] for:
- **Windows** (Windows 10/11 with WSL2)
- **macOS** (Intel and Apple Silicon)
- **Linux** (Ubuntu, Debian, CentOS, Fedora, and other distributions)

**Alternative for Linux users:**
```bash
# Ubuntu/Debian
sudo apt update && sudo apt install docker.io
sudo systemctl start docker && sudo systemctl enable docker
sudo usermod -aG docker $USER

# After installation, log out and back in, or restart your session
```

#### Step 2: Build the MetaWorks Docker Image

```bash
# Clone the MetaWorks repository
git clone https://github.com/your-repo/MetaWorks.git
cd MetaWorks

# Build the Docker image
docker build -t metaworks .
```

#### Step 3: Run MetaWorks Container

```bash
# Start an interactive container
docker run -it --rm metaworks bash

# Or mount your data directory to work with your own files
docker run -it --rm -v /path/to/your/data:/data metaworks bash
```

#### Step 4: Test the Installation

Inside the container, test that MetaWorks is properly installed:

```bash
# Check if conda environment is activated
conda info --envs

# Test Snakemake pipeline
snakemake --help

# Run a test pipeline (example)
snakemake --jobs 4 --cores 4 --snakefile Snakefile_ESV --dry-run
```

### Method 2: 🐍 Conda/Mamba Installation

If you prefer to install MetaWorks directly on your system using conda/mamba:

#### Step 1: Install Conda or Mamba

**Install Mambaforge (recommended):**
```bash
wget https://github.com/conda-forge/miniforge/releases/latest/download/Mambaforge-Linux-x86_64.sh
bash Mambaforge-Linux-x86_64.sh
```

#### Step 2: Create MetaWorks Environment

```bash
# Clone the repository
git clone https://github.com/your-repo/MetaWorks.git
cd MetaWorks

# Create conda environment from environment.yml
mamba env create -f environment.yml

# Activate the environment
conda activate MetaWorks
```

#### Step 3: Install ORFfinder

```bash
# Download and install ORFfinder
wget ftp://ftp.ncbi.nlm.nih.gov/genomes/TOOLS/ORFfinder/linux-i64/ORFfinder.gz
gunzip ORFfinder.gz
chmod +x ORFfinder
mv ORFfinder $CONDA_PREFIX/bin/
```

#### Step 4: Verify Installation

```bash
# Check if ORFfinder is accessible
ORFfinder -help

# Test Snakemake
snakemake --version
```

### Method 3: ⚙️ Manual Installation

For advanced users who want full control over the installation (DIY style!):

#### Step 1: Install System Dependencies

Install required system packages (Ubuntu/Debian example):
```bash
sudo apt update
sudo apt install build-essential wget curl git python3 python3-pip
```

#### Step 2: Install Python Dependencies

```bash
# Install Snakemake and other Python dependencies
pip3 install snakemake pandas biopython
```

#### Step 3: Install Bioinformatics Tools

You'll need to manually install the tools specified in the `environment.yml` file. Common tools include:
- BLAST+
- VSEARCH
- CUTADAPT
- And others as specified in your environment file

#### Step 4: Install ORFfinder

```bash
wget ftp://ftp.ncbi.nlm.nih.gov/genomes/TOOLS/ORFfinder/linux-i64/ORFfinder.gz
gunzip ORFfinder.gz
chmod +x ORFfinder
sudo mv ORFfinder /usr/local/bin/
```

## 🚀 Usage Examples

### Running MetaWorks Pipeline

```bash
# Basic ESV pipeline
snakemake --jobs 4 --cores 4 --snakefile Snakefile_ESV

# With specific configuration
snakemake --jobs 8 --cores 8 --snakefile Snakefile_ESV --configfile config.yaml

# Dry run to check pipeline
snakemake --jobs 4 --cores 4 --snakefile Snakefile_ESV --dry-run
```

### Docker-specific Usage

```bash
# Run pipeline in Docker with mounted data
docker run -it --rm \
  -v /path/to/your/data:/data \
  -v /path/to/output:/output \
  metaworks \
  snakemake --jobs 4 --cores 4 --snakefile Snakefile_ESV
```

## 🔧 Troubleshooting

### Common Issues and Solutions 💡

**Docker permission errors:**
```bash
sudo usermod -aG docker $USER
# Log out and back in, or restart your session
```

**Conda environment conflicts:**
```bash
# Clean conda cache
conda clean --all
# Remove and recreate environment
conda env remove -n MetaWorks
mamba env create -f environment.yml
```

**ORFfinder download issues:**
If the FTP download fails, try using wget with different options:
```bash
wget --no-passive-ftp ftp://ftp.ncbi.nlm.nih.gov/genomes/TOOLS/ORFfinder/linux-i64/ORFfinder.gz
```

**Memory issues:**
- Ensure you have sufficient RAM which depend on the size of the reference dataset (16GB+ recommended)
- Reduce the number of parallel jobs: `--jobs 2 --cores 2`

### 🆘 Getting Help

1. 📚 Check the MetaWorks documentation
2. 🔍 Review Snakemake logs for detailed error messages
3. ✅ Ensure all input files are in the correct format
4. 🗃️ Verify that reference databases are properly downloaded

## 💻 System Requirements

- **CPU:** Multi-core processor (4+ cores recommended) ⚡
- **RAM:** 16GB+ recommended 🎯
- **Storage:** 10GB+ free space for software and databases 💾
- **OS:** Linux (Ubuntu 18.04+), macOS (10.14+), or WSL2 on Windows 🖥️

## 🎯 Next Steps

After successful installation, you're ready to dive in:

1. 📁 Prepare your input data files
2. ⚙️ Configure the pipeline parameters
3. 📚 Download required reference databases
4. 🏃‍♂️ Run the MetaWorks pipeline on your samples

For detailed usage instructions, refer to the main MetaWorks documentation.