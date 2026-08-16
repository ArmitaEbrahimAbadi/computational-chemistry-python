# Computational Chemistry with Python

A collection of Python notebooks I made while learning how to use Python for computational chemistry and molecular analysis.
The project started with basic Python and gradually moved toward projects that are more directly related to the kind of work I want to do in computational chemistry, such as working with molecular coordinates, analyzing protein-ligand structures, and extracting information from quantum chemistry calculations.

## About Me

I’m an MSc Physical Chemistry student interested in computational chemistry, molecular modeling, and using computational methods to study chemical systems.

My current MSc research is focused on the computational investigation of carbonic anhydrase IX/XII inhibitors. I made this repository alongside that learning process in order to practice Python and apply it to problems that actually come up in chemistry.

## What I’m Interested In

At the moment, most of my interests revolve around:

- Computational chemistry
- Density Functional Theory (DFT)
- Molecular modeling
- Protein-ligand interactions
- Computational medicinal chemistry
- Carbonic anhydrase IX/XII inhibitor systems

## Data Sources 

- [6T7U - RCSB Protein Data Bank](https://www.rcsb.org/structure/6T7U)

## What’s in the Repository

The notebooks are arranged roughly in the order in which I learned the different topics, starting with NumPy and plotting and then moving into molecular structures, ORCA output, and protein-ligand analysis.

There are also a few notebooks where I took something I had already learned and used it in a slightly more chemistry-specific way. So the progression isn’t meant to be a formal course structure... it’s mostly a record of what I worked through and built.

## Notebooks

My notebooks can be divided into the following four sections:
 
### a) Python & Scientific Programming

**01_numpy_basics.ipynb**

Introduction to NumPy arrays, basic operations, and numerical analysis.

**02_matplotlib_basics.ipynb**

Getting started with plotting scientific data using Matplotlib.

### b) Molecular Structure Analysis

**03_reading_xyz_files.ipynb**

Reading molecular coordinates from XYZ files and extracting the atom labels and coordinates.

**04_distance_between_atoms.ipynb**

Calculating distances between atoms from their Cartesian coordinates.

**05_bond_angles.ipynb**

Calculating bond angles from molecular coordinates.

**08_simple_molecular_analysis.ipynb**

Putting some of the earlier pieces together to get basic information from a molecular structure.

### c) Quantum Chemistry

**06_plot_orca_energy.ipynb**

Reading energy data from an ORCA calculation and plotting it.

**07_extract_data_from_orca_output.ipynb**

Extracting selected information from ORCA output files.

**11_dft_single_point_electronic_properties.ipynb**

Looking at electronic properties from DFT single-point calculations.

### d) Protein-Ligand Analysis

**09_ligand_property_analysis.ipynb**

Basic structural and property analysis of a ligand extracted from a protein-ligand complex.

**10_ca_binding_site_analysis.ipynb**

Analyzing the local protein environment surrounding a ligand in a carbonic anhydrase structure.

**12_potential_hydrogen_bond_analysis_in_ca_complex.ipynb**

Checking possible hydrogen-bond interactions in a carbonic anhydrase-ligand complex.

## Tools I Used

### Programming and Data Analysis 

- Python
- NumPy
- pandas
- Matplotlib
- Biopython
- Jupyter Notebook

### Computational Chemistry

- ORCA
- VMD
- GaussView
- Protein Data Bank (PDB) structures

## One of the Molecular Systems

Several of the examples in the repository (notebooks 9 through 12) use the carbonic anhydrase structure 6T7U from the Protein Data Bank.

I used VMD to extract the X33 ligand from the structure and then prepared it further in GaussView, with which I added hydrogen atoms (since the originally extracted ligand contained only the heavy-atom structure). From there, I used Python for some of the molecular analysis.

I also ran single-point DFT calculations with ORCA on systems including water (a structure from earlier notebooks) and the X33 ligand and used the output to look at electronic properties.

## Resources

A few of the resources I used while putting the Python side of the project together:

- **Python Crash Course, 2nd Edition** - Eric Matthes

    Used mainly for learning the Python fundamentals.
- **Python Data Science Handbook, 2nd Edition** - Jake VanderPlas

    Particularly useful for NumPy, pandas, and scientific/data visualization work.
- **ORCA 5.0.4 Manual**

    Used as a reference when working with ORCA calculations and its output.

## What’s Next

I’d like to keep extending the repository when I have a useful chemistry problem to apply Python to. Some areas I’m interested in eventually exploring are:

- More automation of repetitive analysis
- Larger molecular systems
- More protein-ligand analysis
- Additional computational medicinal chemistry examples
- More advanced computational methods

For now, though, the main goal of the repository is pretty simple: learn Python by actually using it for chemistry rather than just doing generic programming exercises or endlessly studying textbooks.

## Current Status

The main set of notebooks is finished and the repository is organized around the examples above. Future additions will be based on new computational methods or analyses relevant to my MSc work.