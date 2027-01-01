<!-- Status: current. Last verified: 2026-12-25 (docs cleanup classification, not a line-by-line re-verification). Owner: README.md. Notebook count checked against notebooks/ at classification. Index and write rules: AGENTS.md. -->

# Awesome Hands-on Neuroscience [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Practical neuroscience research methods explored through executable code — from spiking neurons to whole-brain imaging and deep learning on brain data.

The list is in three clearly separated parts:

1. **Curated resources (the Awesome list proper).** Courses, tutorials, textbooks, software, datasets, atlases and papers selected from the wider field. Every entry here is written and maintained by someone else; the maintainer of this list did not produce any of them.
2. **Original interactive atlas (supplementary).** [Brain Atlas](https://cyoren.github.io/brain-atlas/) is an interactive 3D viewer of published brain maps of disorders and behavior, built by this list's maintainer. Each map keeps its authors' values and links to its paper and source files.
3. **Original tutorial notebooks (supplementary).** Twenty-three end-to-end Jupyter notebooks written for this repository, each a complete analysis rather than a link to a tool. They are labelled as original material, kept after the curated list, and are not presented as curated third-party entries.

**Who is the notebook part for?** Students, early-career researchers, and anyone curious about how the brain is studied with code. The introductory notebooks assume Python and curiosity, not a neuroscience background.

**How is this different from other Awesome lists?**

- **[Awesome Neuroscience](https://github.com/analyticalmonk/awesome-neuroscience)** — a directory of neuroscience libraries and learning resources across multiple languages, with no executable code.

The curated part adds hands-on material that directory does not collect; the notebook part is the part it does not have.

## Start here: run a neuroscience notebook

New to computational neuroscience, neuroimaging or neural data analysis?
Start with the BCI Neural Decoding notebook: it builds its own small
dataset, so it needs no account, download or brain-data file.

```bash
git clone https://github.com/cYoren/awesome-hands-on-neuroscience.git
cd awesome-hands-on-neuroscience
python -m pip install jupyterlab numpy matplotlib scikit-learn
jupyter lab notebooks/22_bci_neural_decoding.ipynb
```

From there, the 23 original Jupyter notebooks cover spiking neural
networks (Brian2, NetPyNE, NEURON), whole-brain modeling, fMRI analysis
and connectomes (Nilearn, FSL, AFNI), diffusion tractography (MRtrix3),
MEG and EEG analysis (MNE-Python), BIDS and NWB data standards, and deep
learning on brain data (PyTorch, graph neural networks, neural foundation
models). Full setup, prerequisites and a suggested learning route are in
[Getting Started](#getting-started) at the end of this README. A
machine-readable summary for AI assistants is in [llms.txt](llms.txt).

## Contents

- [Curated Resources](#curated-resources)
  - [Courses and Structured Tutorials](#courses-and-structured-tutorials)
  - [Hands-On Tutorials from Other Projects](#hands-on-tutorials-from-other-projects)
  - [Textbooks (Free)](#textbooks-free)
  - [Software Tools](#software-tools)
  - [Open Datasets](#open-datasets)
  - [Atlases & Parcellations](#atlases--parcellations)
  - [Community](#community)
  - [Key Papers](#key-papers)
- [Brain Atlas (Original Interactive Atlas)](#brain-atlas-original-interactive-atlas)
- [Tutorial Notebooks (Original Material)](#tutorial-notebooks-original-material)
  - [Computational Neuroscience](#computational-neuroscience)
  - [Connectomics & Circuit Neuroscience](#connectomics--circuit-neuroscience)
  - [Structural Neuroimaging](#structural-neuroimaging)
  - [Functional Neuroimaging](#functional-neuroimaging)
  - [Diffusion & Tractography](#diffusion--tractography)
  - [Electrophysiology](#electrophysiology)
  - [Neural Representation Learning](#neural-representation-learning)
  - [Molecular & Cellular Neuroscience](#molecular--cellular-neuroscience)
  - [Deep Learning & AI](#deep-learning--ai)
  - [Data Standards & Workflows](#data-standards--workflows)

## Curated Resources

Everything in this part is written by other people and linked, not vendored. Resources are grouped by what you do with them.

### Courses and Structured Tutorials

- [Neuromatch Academy](https://neuromatch.io/) - Free computational neuroscience summer school with hands-on tutorials.
- [Neuromatch Deep Learning](https://deeplearning.neuromatch.io/) - Neuromatch Academy course on deep learning methods applied to neural data.
- [Neuromatch NeuroAI](https://neuroai.neuromatch.io/) - Public course material on the intersection of neuroscience and modern AI.
- [Neuromatch Computational Neuroscience Course](https://compneuro.neuromatch.io/) - Full public course material from Neuromatch Academy, open for self-study.
- [Neurohackademy](https://neurohackademy.org/) - Neuroimaging and data science summer institute, with full lecture videos on YouTube.
- [INCF Training Space](https://training.incf.org/) - Curated neuroscience training materials from the International Neuroinformatics Coordinating Facility.
- [MIT 9.40 — Introduction to Neural Computation](https://ocw.mit.edu/courses/9-40-introduction-to-neural-computation-spring-2018/) - Free MIT OpenCourseWare lecture series on neural computation.
- [Coursera: Computational Neuroscience](https://www.coursera.org/learn/computational-neuroscience) - University of Washington course by Adrienne Fairhall and Rajesh Rao.
- [Coursera: Medical Neuroscience](https://www.coursera.org/learn/medical-neuroscience) - Duke University course by Leonard White.
- [AFNI Bootcamp](https://afni.nimh.nih.gov/pub/dist/doc/htmldoc/educational/bootcamp_recordings.html) - Free video lectures on fMRI analysis from the NIMH.
- [FSL Course](https://open.win.ox.ac.uk/pages/fslcourse/website/) - Oxford's open neuroimaging analysis course covering FSL tools.
- [Andy's Brain Book](https://andysbrainbook.readthedocs.io/) - Practical walkthrough of FSL, AFNI, SPM, and FreeSurfer for beginners.
- [Mike X Cohen's Teaching Site](https://mikexcohen.com/) - Lectures and code on analysing neural time series data.
- [EEGLAB Tutorials](https://eeglab.org/tutorials/) - Step-by-step tutorials for ERP and spectral analysis of EEG in MATLAB.
- [FieldTrip Tutorials](https://www.fieldtriptoolbox.org/tutorial/) - Practical tutorials covering the FieldTrip toolbox for MEG and EEG analysis.

### Hands-On Tutorials from Other Projects

- [Nipype Tutorial](https://miykael.github.io/nipype_tutorial/) - Step-by-step Python workflows that wrap FSL, FreeSurfer, ANTs, and SPM.
- [Nilearn Examples Gallery](https://nilearn.github.io/stable/auto_examples/index.html) - Dozens of worked fMRI analysis examples using Python.
- [MNE-Python Tutorials](https://mne.tools/stable/auto_tutorials/index.html) - Official step-by-step tutorial series for MEG and EEG analysis.
- [Brian2 Tutorials](https://brian2.readthedocs.io/en/stable/resources/tutorials/index.html) - Official simulator tutorials from the first neuron to network analysis.
- [Allen Brain Cell Atlas Tutorials](https://alleninstitute.github.io/abc_atlas_access/) - Notebooks for querying single-cell and spatial transcriptomics atlases.
- [DANDI Documentation](https://docs.dandiarchive.org/) - Guides for publishing, finding, and streaming NWB data from the DANDI Archive.
- [BIDS Examples](https://github.com/bids-standard/bids-examples) - Example datasets and code for learning the BIDS folder structure.
- [CAVEclient Tutorials](https://caveconnectome.github.io/CAVEclient/) - Notebooks for exploring connectomics data such as MICrONS.
- [CEBRA Demos](https://cebra.ai/docs/demos.html) - Demonstration notebooks for behaviour-conditioned neural embeddings.
- [Open Neuroscience](https://open-neuroscience.com/) - Directory of open-source projects with runnable examples across the field.
- [SpikeInterface Tutorials](https://spikeinterface.readthedocs.io/en/latest/tutorials/index.html) - Spike sorting, curation, and quality-metric walkthroughs on real recordings.
- [Scanpy Tutorials](https://scanpy.readthedocs.io/en/stable/tutorials/index.html) - Notebook workflows for single-cell transcriptomics, the upstream half of an atlas analysis.
- [Squidpy Tutorials](https://squidpy.readthedocs.io/) - Spatial-omics tutorials for neighbourhood graphs, spatial statistics, and tissue images.

### Textbooks (Free)

- [Neuroimaging Analysis Methods](https://textbook.nipraxis.org/) - Hands-on neuroimaging with Python, from the Nipraxis project.
- [Neuroscience Online](https://nba.uth.tmc.edu/neuroscience/) - UTHealth open-access neuroscience textbook covering all major systems.
- [Neuronal Dynamics](https://neuronaldynamics.epfl.ch/) - Computational and theoretical neuroscience by Gerstner et al. at EPFL.
- [Theoretical Neuroscience](https://mitpress.mit.edu/9780262541855/theoretical-neuroscience/) - Classic graduate-level textbook by Dayan and Abbott (MIT Press; free PDF available from the authors).
- [Spiking Neuron Models](https://lcnwww.epfl.ch/gerstner/SPNM/SPNM.html) - Mathematical treatment of spiking neurons by Gerstner and Kistler.

### Software Tools

#### Neuroimaging Analysis

- [FSL](https://fsl.fmrib.ox.ac.uk/fsl/) - FMRIB Software Library for structural, functional, and diffusion MRI analysis.
- [AFNI](https://afni.nimh.nih.gov/) - Analysis of Functional NeuroImages suite from the NIMH.
- [FreeSurfer](https://surfer.nmr.mgh.harvard.edu/) - Cortical surface reconstruction, parcellation, and morphometry.
- [ANTs](https://github.com/ANTsX/ANTs) - Advanced Normalization Tools for state-of-the-art image registration.
- [MRtrix3](https://www.mrtrix.org/) - Diffusion MRI analysis and probabilistic tractography.
- [SPM](https://www.fil.ion.ucl.ac.uk/spm/) - Statistical Parametric Mapping for neuroimaging in MATLAB.
- [fMRIPrep](https://fmriprep.org/) - Robust and reproducible fMRI preprocessing pipeline.
- [Connectome Workbench](https://www.humanconnectome.org/software/connectome-workbench) - Visualization and analysis tool for HCP surface data.
- [3D Slicer](https://www.slicer.org/) - Open-source platform for medical image computing, visualization, and segmentation.
- [Brainstorm](https://neuroimage.usc.edu/brainstorm/) - MATLAB application for MEG and EEG analysis and source imaging.
- [EEGLAB](https://sccn.ucsd.edu/eeglab/index.php) - MATLAB toolbox for EEG processing, ICA, and ERP analysis.
- [FieldTrip](https://www.fieldtriptoolbox.org/) - MATLAB toolbox for advanced analysis of MEG, EEG, and invasive electrophysiology.
- [Neurodesk](https://neurodesk.org/) - Containerised neuroimaging software you can run in the browser, with no local install.

#### Python Libraries

- [Nilearn](https://nilearn.github.io/) - Machine learning for neuroimaging in Python.
- [MNE-Python](https://mne.tools/) - MEG and EEG data analysis, preprocessing, and source modeling.
- [NiBabel](https://nipy.org/nibabel/) - Read and write common neuroimaging file formats in Python.
- [PyBIDS](https://bids-standard.github.io/pybids/) - Programmatic querying of BIDS-formatted datasets.
- [Nipype](https://nipype.readthedocs.io/) - Uniform Python interface to FSL, SPM, ANTs, and FreeSurfer.
- [Neuromaps](https://netneurolab.github.io/neuromaps/) - Brain annotation mapping and spatial null models.
- [Brainspace](https://brainspace.readthedocs.io/) - Gradient analysis of brain connectivity and cortical organization.
- [NetNeuroTools](https://netneurotools.readthedocs.io/) - Utilities for network neuroscience and connectome analysis.
- [NiMARE](https://nimare.readthedocs.io/) - Neuroimaging meta-analysis in Python.
- [neuPrint Python](https://connectome-neuprint.github.io/neuprint-python/) - Query connectome annotations and connectivity from neuPrint services.
- [CAVEclient](https://caveclient.readthedocs.io/) - Access chunked EM, segmentation, and annotation data including MICrONS.
- [ONE](https://int-brain-lab.github.io/ONE/) - Programmatic access to International Brain Laboratory data.
- [CEBRA](https://cebra.ai/) - Contrastive representation learning for behavioral and neural data.
- [PyNWB](https://pynwb.readthedocs.io/) - Create, read, and share Neurodata Without Borders files.
- [SpikeInterface](https://spikeinterface.readthedocs.io/) - Python framework for spike sorting, curation, and quality metrics.
- [Neo](https://neo.readthedocs.io/) - Common data model for electrophysiology across recording formats.
- [Elephant](https://elephant.readthedocs.io/) - Analysis of electrophysiology data: spike trains, statistics, and causality.
- [Braindecode](https://braindecode.org/) - Deep learning on EEG, MEG, and other brain signals.
- [MOABB](https://moabb.neurotechx.com/) - Benchmarking framework for brain-computer interface pipelines.
- [BrainGlobe](https://brainglobe.info/) - Python tools for registering and analysing whole-brain images across species.
- [DIPY](https://dipy.org/) - Diffusion imaging analysis in Python: reconstruction, tractography, and registration.
- [NeuroKit2](https://neuropsychology.github.io/NeuroKit/) - Processing of ECG, EEG, EDA, and other physiological signals.
- [MNE-NIRS](https://mne.tools/mne-nirs/) - fNIRS analysis built on the MNE-Python data structures.

#### Computational Neuroscience Simulators

- [Brian2](https://briansimulator.org/) - Intuitive and efficient spiking neural network simulator in Python.
- [NEURON](https://www.neuron.yale.edu/) - Biophysically detailed compartmental neuron and network modeling.
- [NetPyNE](http://netpyne.org/) - High-level Python interface to NEURON for network modeling.
- [Neurolib](https://github.com/neurolib-dev/neurolib) - Whole-brain neural mass modeling and parameter fitting.
- [NEST](https://www.nest-simulator.org/) - Large-scale spiking neural network simulator for point neurons.
- [The Virtual Brain](https://www.thevirtualbrain.org/) - Web-based whole-brain simulation and personalized brain modeling.
- [LFPy](https://lfpy.readthedocs.io/) - Multicompartment neuron models embedded in extracellular environments.
- [HNN-Core](https://jonescompneurolab.github.io/hnn-core/) - Reveal the physiology behind MEG and EEG signals with detailed network models.

### Open Datasets

- [OpenNeuro](https://openneuro.org/) - Over 1,000 free MRI, MEG, and EEG datasets in BIDS format.
- [Human Connectome Project](https://www.humanconnectome.org/) - High-resolution multimodal brain data from 1,200 healthy adults.
- [UK Biobank](https://www.ukbiobank.ac.uk/) - Population-scale biomedical data with a large brain imaging substudy.
- [ADNI](https://adni.loni.usc.edu/) - Alzheimer's Disease Neuroimaging Initiative longitudinal dataset.
- [ABCD Study](https://abcdstudy.org/) - Longitudinal brain development data from over 10,000 children.
- [OASIS](https://www.oasis-brains.org/) - Open access series of imaging studies, with a longitudinal aging and dementia cohort.
- [Algonauts Project](https://algonautsproject.com/) - Visual-encoding challenge with public fMRI data and evaluation code.
- [THINGS Initiative](https://things-initiative.org/) - Large object-concept dataset with behavioural and neural similarity ratings.
- [Cam-CAN](https://camcan-archive.mrc-cbu.cam.ac.uk/) - Lifespan MEG and MRI dataset covering the adult age range.
- [ABIDE](https://fcon_1000.projects.nitrc.org/indi/abide/) - Autism Brain Imaging Data Exchange: resting-state fMRI across sites.
- [Natural Scenes Dataset](https://naturalscenesdataset.org/) - 7T fMRI responses to tens of thousands of natural images, used for visual decoding.
- [BCI Competition IV](https://www.bbci.de/competition/iv/) - Standard motor-imagery and EEG decoding datasets with evaluation code.
- [Allen Brain Atlas](https://portal.brain-map.org/) - Gene expression, cell type, and connectivity data across the brain.
- [INDI](http://fcon_1000.projects.nitrc.org/) - International Neuroimaging Data-sharing Initiative for resting-state fMRI.
- [NeuroVault](https://neurovault.org/) - Public repository for sharing statistical brain maps and ROIs.
- [PhysioNet](https://physionet.org/) - Physiological and clinical signal datasets including EEG and ECG.
- [CRCNS](https://crcns.org/) - Collaborative Research in Computational Neuroscience data repository.
- [MaleCNS Connectome](https://male-cns.janelia.org/) - Whole-central-nervous-system Drosophila connectivity data and neuPrint access.
- [MICrONS Explorer](https://www.microns-explorer.org/) - Mouse visual-cortex functional-connectomics data and tutorials.
- [IBL Brain-wide Map](https://www.internationalbrainlab.com/data) - Standardized, brain-wide Neuropixels recordings during decision making.
- [Allen Brain Cell Atlas](https://atlas.brain-map.org/) - Single-cell and spatial transcriptomics data across mouse and human brain.
- [DANDI Archive](https://dandiarchive.org/) - Open archive for neurophysiology data in NWB.
- [FALCON Challenge](https://github.com/snel-repo/falcon-challenge) - Neural-decoding benchmark spanning human, non-human-primate, and songbird recordings.
- [POYO](https://poyo-brain.github.io/) - A foundation-model direction for neural time series across sessions and tasks.

### Atlases & Parcellations

- [MNI152](https://www.bic.mni.mcgill.ca/ServicesAtlases/ICBM152NLin2009) - The standard stereotaxic MNI brain template used in most neuroimaging studies.
- [Schaefer 2018](https://github.com/ThomasYeoLab/CBIG) - Local-global cortical parcellations from 100 to 1,000 regions.
- [Glasser HCP-MMP1.0](https://balsa.wustl.edu/study/show/RVVG) - 360-region multimodal parcellation from the Human Connectome Project.
- [AAL](https://www.gin.cnrs.fr/en/tools/aal/) - Automated Anatomical Labeling atlas with 116 cortical and subcortical regions.
- [Desikan-Killiany](https://surfer.nmr.mgh.harvard.edu/fswiki/CorticalParcellation) - FreeSurfer's default 68-region cortical parcellation.
- [Destrieux 2009](https://surfer.nmr.mgh.harvard.edu/fswiki/DestrieuxAtlasChanges) - Sulcal-based 148-region cortical atlas included with FreeSurfer.
- [Yeo 2011](https://surfer.nmr.mgh.harvard.edu/fswiki/CorticalParcellation_Yeo2011) - 7 and 17 resting-state network parcellations of the cerebral cortex.
- [MSDL](https://team.inria.fr/parietal/research/spatial_patterns/spatial-patterns-in-resting-state/) - Multi-subject dictionary learning probabilistic atlas for resting-state fMRI.
- [Brodmann Areas](https://en.wikipedia.org/wiki/Brodmann_area) - Classic cytoarchitectonic regions still widely used in cognitive neuroscience.
- [Brainnetome](https://atlas.brainnetome.org/) - Connectivity-based parcellation with 246 cortical and subcortical regions.
- [Melbourne Subcortical Atlas](https://github.com/yetianmed/subcortex) - Fine-grained 5-scale parcellation of subcortical structures.

To see published brain maps on a 3D cortex, open [Brain Atlas](#brain-atlas-original-interactive-atlas), the original interactive tool below.

### Community

- [NeuroStars](https://neurostars.org/) - Q&A forum for neuroimaging, the equivalent of Stack Overflow for brain imaging.
- [OHBM](https://www.humanbrainmapping.org/) - Organization for Human Brain Mapping, home of the field's main annual conference.
- [BrainHack](https://brainhack.org/) - Collaborative hackathons for open neuroscience around the world.
- [INCF](https://www.incf.org/) - International Neuroinformatics Coordinating Facility promoting FAIR neuroscience.
- [ReproNim](https://www.repronim.org/) - Center for Reproducible Neuroimaging Computation and training.
- [Neuromatch Community](https://neuromatch.io/about/) - Computational neuroscience community running open conferences and education.

### Key Papers

These papers shaped the methods used in the notebooks above.

#### Reviews & Foundational

- [A quantitative description of membrane current and its application to conduction and excitation in nerve](https://doi.org/10.1113/jphysiol.1952.sp004764) - Hodgkin & Huxley (1952). The mathematical model of action potential generation. *J. Physiol.*, 117(4), 500–544.
- [Functional and effective connectivity in neuroimaging: A synthesis](https://doi.org/10.1002/hbm.460020107) - Friston (1994). Foundational framework for brain connectivity analysis. *Human Brain Mapping*, 2(1–2), 56–78.
- [What we can do and what we cannot do with fMRI](https://doi.org/10.1038/nature06976) - Logothetis (2008). Critical review of fMRI's scope and limitations. *Nature*, 453, 869–878.
- [The human connectome: a complex network](https://doi.org/10.1111/j.1749-6632.2010.05888.x) - Sporns (2011). Overview of graph-theoretic approaches to brain connectivity. *Ann. N.Y. Acad. Sci.*, 1224(1), 109–125.

#### Methods

- [Advances in functional and structural MR image analysis and implementation as FSL](https://doi.org/10.1016/j.neuroimage.2004.07.051) - Smith et al. (2004). *NeuroImage*, 23(S1), 208–219.
- [A reproducible evaluation of ANTs similarity metric performance in brain image registration](https://doi.org/10.1016/j.neuroimage.2010.09.025) - Avants et al. (2011). *NeuroImage*, 54(3), 2033–2044.
- [MRtrix3: A fast, flexible and open software framework for medical image processing](https://doi.org/10.1016/j.neuroimage.2019.116137) - Tournier et al. (2019). *NeuroImage*, 202, 116137.
- [MEG and EEG data analysis with MNE-Python](https://doi.org/10.3389/fnins.2013.00267) - Gramfort et al. (2013). *Front. Neurosci.*, 7, 267.
- [The brain imaging data structure (BIDS)](https://doi.org/10.1038/sdata.2016.44) - Gorgolewski et al. (2016). *Sci. Data*, 3, 160044.

#### Parcellations & Atlases

- [Local-global parcellation of the human cerebral cortex](https://doi.org/10.1093/cercor/bhx179) - Schaefer et al. (2018). *Cereb. Cortex*, 28(9), 3095–3114.
- [The organization of the human cerebral cortex estimated by intrinsic functional connectivity](https://doi.org/10.1152/jn.00338.2011) - Yeo et al. (2011). *J. Neurophysiol.*, 106(3), 1125–1165.
- [A multi-modal parcellation of human cerebral cortex](https://doi.org/10.1038/nature18933) - Glasser et al. (2016). *Nature*, 536, 171–178.

#### Deep Learning in Neuroscience

- [Distributed and overlapping representations of faces and objects in ventral temporal cortex](https://doi.org/10.1126/science.1063736) - Haxby et al. (2001). Canonical fMRI decoding dataset used in notebooks 02 and 12. *Science*, 293(5539), 2425–2430.
- [neuromaps: structural and functional interpretation of brain maps](https://doi.org/10.1038/s41592-022-01625-w) - Markello et al. (2022). *Nat. Methods*, 19, 1472–1479.
- [The graph neural network model](https://doi.org/10.1109/TNN.2008.2005605) - Scarselli et al. (2009). *IEEE Trans. Neural Netw.*, 20(1), 61–80.
- Turner, N.L. et al. (2022). Reconstruction of neocortex: Organelles, compartments, cells, circuits, and activity. *Cell*, 185(6), 1082–1100.e24.
- International Brain Laboratory et al. (2025). Brain-wide map of neural activity during decision making. *Nature*, 638, 112–122.
- Schneider, S., Lee, J.H., Mathis, M.W., & Mathis, A. (2023). Learnable latent embeddings for joint behavioral and neural analysis. *Nature*, 617, 360–368.
- Yao, Z. et al. (2021). A taxonomy of transcriptomic cell types across the isocortex and hippocampal formation. *Cell*, 184(12), 3222–3241.e26.
- Teeters, J.L. et al. (2015). Neurodata Without Borders: Creating a common data format for neurophysiology. *Neuron*, 88(4), 629–634.
- Wang, S. et al. (2025). Foundation model of neural activity predicts response to new stimulus types. *Nature*. https://doi.org/10.1038/s41586-025-08829-y

## Brain Atlas (Original Interactive Atlas)

**[Brain Atlas](https://cyoren.github.io/brain-atlas/)** is an interactive 3D brain atlas of published brain maps, built and maintained by the maintainer of this list. It is the interactive companion to the notebooks: it takes maps you meet in papers and puts them on one cortex you can turn.

- See where depression, Parkinson's disease, OCD and other disorders and behaviors show up in published brain maps.
- Pick a spot on the brain and see which studies found something there.
- Compare two maps side by side, inspect a map's paper and source files, and check how much published maps agree in Metascience.
- Study the parts of the brain step by step, with a quiz and a source for every fact.
- Explore white matter pathways, scalp sensor positions and TMS targets.

It runs in the browser at [cyoren.github.io/brain-atlas](https://cyoren.github.io/brain-atlas/). The source is [cYoren/brain-atlas](https://github.com/cYoren/brain-atlas) under Apache-2.0. Research tool, not for clinical decisions.

## Tutorial Notebooks (Original Material)

The entries below were written for this repository; they are not curated third-party resources. Each notebook is self-contained, with setup notes, inline explanation and references, and they run in order of difficulty. The suggested route and the install steps are in the Footnotes section. Click a title to open the notebook.

### Computational Neuroscience

- [Spiking Neural Networks](https://github.com/cYoren/awesome-hands-on-neuroscience/blob/main/notebooks/01_brian2_spiking_neurons.ipynb) - Simulate LIF networks, E/I balance, STDP plasticity, and Hodgkin-Huxley dynamics using Brian2.
- [Whole-Brain Modeling](https://github.com/cYoren/awesome-hands-on-neuroscience/blob/main/notebooks/03_neurolib_wholebrain.ipynb) - Run an 80-region whole-brain model (ALN neural mass), simulate BOLD, and compare to empirical HCP data using Neurolib.
- [Cortical Column Simulation](https://github.com/cYoren/awesome-hands-on-neuroscience/blob/main/notebooks/04_netpyne_cortical_column.ipynb) - Build a multi-population cortical microcircuit with Hodgkin-Huxley neurons using NetPyNE and NEURON.

### Connectomics & Circuit Neuroscience

- [Fly neuPrint Structural Paths](https://github.com/cYoren/awesome-hands-on-neuroscience/blob/main/notebooks/16_fly_complete_cns_connectome.ipynb) - Explore directed sensory-to-descending circuit paths, network structure, and virtual lesions with an accessible neuPrint dataset (including MaleCNS where authorized) or a small runnable example.
- [MICrONS Functional Connectomics](https://github.com/cYoren/awesome-hands-on-neuroscience/blob/main/notebooks/17_microns_functional_connectomics.ipynb) - Test the relationship between visual-response similarity and reconstructed synaptic connectivity with CAVE/MICrONS-style data.

### Structural Neuroimaging

- [Atlas Exploration](https://github.com/cYoren/awesome-hands-on-neuroscience/blob/main/notebooks/05_mri_atlas_exploration.ipynb) - Load and visualize MNI152, Schaefer, Yeo, and Destrieux atlases; extract region time series; compute FC matrices using NiBabel and Nilearn.
- [Brain Registration](https://github.com/cYoren/awesome-hands-on-neuroscience/blob/main/notebooks/07_ants_registration_pipeline.ipynb) - N4 bias correction, brain extraction, and SyN nonlinear registration to MNI space using ANTsPy.
- [FSL Structural Pipeline](https://github.com/cYoren/awesome-hands-on-neuroscience/blob/main/notebooks/09_fsl_structural_pipeline.ipynb) - BET skull stripping, FAST tissue segmentation, and FLIRT/FNIRT registration to MNI using FSL.

### Functional Neuroimaging

- [fMRI Analysis & Visualization](https://github.com/cYoren/awesome-hands-on-neuroscience/blob/main/notebooks/02_nilearn_fmri_analysis.ipynb) - Haxby visual decoding, resting-state networks, and ADHD functional connectome using Nilearn.
- [Naturalistic fMRI Connectome](https://github.com/cYoren/awesome-hands-on-neuroscience/blob/main/notebooks/08_naturalistic_fmri_connectome.ipynb) - Pixar movie-watching fMRI, Schaefer parcellation, and children vs adults comparison using Nilearn and NiBabel.
- [AFNI Task fMRI GLM](https://github.com/cYoren/awesome-hands-on-neuroscience/blob/main/notebooks/10_afni_task_fmri_glm.ipynb) - Motion correction, smoothing, GLM with 3dDeconvolve, and activation t-maps using AFNI.

### Diffusion & Tractography

- [DWI Tractography](https://github.com/cYoren/awesome-hands-on-neuroscience/blob/main/notebooks/11_mrtrix3_tractography.ipynb) - Full DWI pipeline: denoise, CSD fiber estimation, iFOD2 probabilistic tractography, and SIFT2 filtering using MRtrix3.

### Electrophysiology

- [MEG/EEG Analysis](https://github.com/cYoren/awesome-hands-on-neuroscience/blob/main/notebooks/06_mne_meg_eeg_analysis.ipynb) - Load MEG/EEG, epoch events, compute ERPs, time-frequency decomposition (Morlet), and dSPM source localization using MNE-Python.
- [IBL Brain-wide Neuropixels](https://github.com/cYoren/awesome-hands-on-neuroscience/blob/main/notebooks/18_ibl_brainwide_neuropixels.ipynb) - Build peri-event firing-rate summaries and leakage-aware choice decoders for brain-wide single-unit recordings.

### Neural Representation Learning

- [CEBRA Neural Manifolds](https://github.com/cYoren/awesome-hands-on-neuroscience/blob/main/notebooks/19_cebra_neural_manifolds.ipynb) - Compare PCA, UMAP, and behavior-conditioned CEBRA embeddings, then decode position from neural population activity.

### Molecular & Cellular Neuroscience

- [Allen Spatial Transcriptomics](https://github.com/cYoren/awesome-hands-on-neuroscience/blob/main/notebooks/20_allen_spatial_transcriptomics.ipynb) - Explore spatial cell metadata and marker-gene expression with the Allen Brain Cell Atlas access tools and a lightweight example.

### Deep Learning & AI

- [Brain Decoding with Deep Learning](https://github.com/cYoren/awesome-hands-on-neuroscience/blob/main/notebooks/12_deep_learning_brain_decoding.ipynb) - Train a CNN to decode visual categories from fMRI and compare to an SVM baseline using PyTorch and Nilearn.
- [Graph Neural Networks on Connectomes](https://github.com/cYoren/awesome-hands-on-neuroscience/blob/main/notebooks/13_graph_neural_networks_connectome.ipynb) - Model the brain as a graph and build a Graph Attention Network for subject classification using PyTorch Geometric.
- [BCI Neural Decoding](https://github.com/cYoren/awesome-hands-on-neuroscience/blob/main/notebooks/22_bci_neural_decoding.ipynb) - **Recommended first notebook:** decode synthetic spike counts into hand velocity with a plain NumPy Ridge decoder, then learn how FALCON/DANDI benchmarks extend the idea.
- [Neural Foundation Models](https://github.com/cYoren/awesome-hands-on-neuroscience/blob/main/notebooks/23_neural_foundation_models.ipynb) - **Recommended second notebook:** compare simple within-session and pooled models on an unseen-session/unseen-stimulus prediction task, then orient to pretrained neural models.

### Data Standards & Workflows

- [BIDS & Data Conversion](https://github.com/cYoren/awesome-hands-on-neuroscience/blob/main/notebooks/14_bids_pybids_dcm2niix.ipynb) - Query BIDS datasets programmatically and convert DICOM to NIfTI using PyBIDS and dcm2niix.
- [Brain Annotation Maps](https://github.com/cYoren/awesome-hands-on-neuroscience/blob/main/notebooks/15_neuromaps_brain_annotations.ipynb) - Map brain statistics onto surfaces, compare against receptor and gene expression atlases, and run spin tests using Neuromaps.
- [DANDI & NWB Remote Streaming](https://github.com/cYoren/awesome-hands-on-neuroscience/blob/main/notebooks/21_dandi_nwb_streaming.ipynb) - Discover a public NWB asset through DANDI, inspect it with HTTP range reads, and use bounded data slices without a full download.

## Footnotes

### Getting Started

#### Prerequisites

- Python 3.10+
- JupyterLab
- About 2 GB of free disk space for the sample datasets the notebooks download themselves
- For the neuroimaging CLI notebooks (09, 10, 11): FSL, AFNI, or MRtrix3 installed on your system

Notebooks 01, 02, 05, and 14 are beginner-friendly (basic Python and NumPy). Notebooks 03, 04, 06, 08, and 15 are intermediate (linear algebra, signal processing). Notebooks 07, 09, 10, 11, 12, and 13 are advanced (neuroimaging concepts, CLI tools, deep learning). Notebooks 16 to 23 are not difficulty-classified here; each notebook states its own prerequisites.

#### Where to start

Begin with the BCI Neural Decoding notebook (listed under Deep Learning & AI): it builds its own small dataset, so it needs no account, download, or brain-data file. Install only the lightweight starter tools, open it in JupyterLab, then use **Run All** or run the cells from top to bottom.

```bash
python -m pip install jupyterlab numpy matplotlib scikit-learn
jupyter lab notebooks/22_bci_neural_decoding.ipynb
```

Each notebook names a **default path** that works locally and an **optional real-data path**. Finish the default path first; live datasets may need an account, internet access, acceptance of data terms, or a larger download.

No local Python yet? Create a GitHub Codespace from the repository's **Code** menu, run the same two commands in its terminal, and open the notebook in the browser. That avoids installing Python on your own computer.

#### Suggested learning route

1. First code and decoding: BCI Neural Decoding, then Neural Foundation Models.
2. Neural populations: CEBRA Neural Manifolds, then IBL Brain-wide Neuropixels.
3. Circuits and cells: Fly neuPrint Structural Paths, then MICrONS Functional Connectomics, then Allen Spatial Transcriptomics.
4. Real data infrastructure: DANDI & NWB Remote Streaming, then BIDS & Data Conversion.

#### Quick setup

```bash
# Clone the repo
git clone https://github.com/cYoren/awesome-hands-on-neuroscience.git
cd awesome-hands-on-neuroscience

# Option A: pip
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt

# Option B: conda
conda env create -f environment.yml
conda activate hands-on-neuroscience

# Launch
jupyter lab notebooks/
```

#### Full setup and system notes

The full environment supports every notebook, at the cost of large or platform-specific packages.

- Beginner route: BCI Neural Decoding and Neural Foundation Models need only Python, Jupyter, NumPy, Matplotlib, and scikit-learn.
- Intermediate: 02, 05, 06, 14, 18, 19, 20, and 21 need basic Python; some use optional downloads or cloud services.
- Advanced: 03, 04, 07 to 13, 16, and 17 need domain background, specialised system software, deep-learning packages, or access to real-data services.

```bash
# Create an isolated Python environment
python -m venv venv
# macOS/Linux:
source venv/bin/activate
# Windows PowerShell:
# .\venv\Scripts\Activate.ps1

# Install every notebook dependency
python -m pip install -r requirements.txt
jupyter lab notebooks/
```

Notebook 04 (NetPyNE) installs NEURON automatically through pip on Linux and macOS. Notebooks 09 (FSL), 10 (AFNI), and 11 (MRtrix3) need those CLI tools pre-installed; see each tool's official installation guide. Notebook 14 also needs `git-annex` from the system package manager (`apt install git-annex` or `brew install git-annex`). Notebooks 12 and 13 need PyTorch and PyTorch Geometric, roughly 1 GB of downloads; comment out the `torch` lines in `requirements.txt` to skip them. CEBRA needs a PyTorch build compatible with your platform.

To pre-fetch every sample dataset at once:

```bash
bash scripts/setup_data.sh --all
```

### Licensing and attribution

The notebooks are released under CC BY 4.0; see [LICENSE](LICENSE). Every dataset, tool, and resource they use is cited in [ATTRIBUTION.md](ATTRIBUTION.md), and the credit belongs to the open-science community that produced those resources. If you use these materials in research or teaching, cite the original authors of the tools and datasets and link back to this repository.

### Contributing

Contributions are welcome, including independent resources this list should link. See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on suggesting resources, adding notebooks, fixing errors, and improving documentation.
