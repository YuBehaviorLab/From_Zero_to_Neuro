# Mathematics of Neural Population Dynamics

## Open and edit

Upload this ZIP as a new project in Overleaf. Choose main.tex at the top level and pdfLaTeX. The bibliography uses BibTeX and the standard unsrt style. A local TeX Live installation can compile the book with the following commands, run from this directory.

    pdflatex main
    bibtex main
    pdflatex main
    pdflatex main

The LaTeX compiler reads the Python scripts as plain source listings. It does not run them. All plots are supplied as vector PDFs. No downloads, shell escape, custom fonts or Python installation are needed to typeset the book.

## File guide

- main.tex controls chapter order and the answer key. Set the standalone command after the newif declaration to \showsolutionsfalse to prepare a student copy.
- preamble.tex defines the page style, palette, mathematical commands and exercise numbering. \lesson{Title}{key} starts a section on a fresh page. Use \lessonref{key} to link to it. Use a standard \section for a continuous section.
- chapters/01_PCA.tex and chapters/02_jPCA.tex contain the two complete chapters. Equations, figures, exercises and references have automatic numbering.
- The numbered GPFA, dPCA, GLM and RNN files are inactive templates. Develop a file, add its plots under figures/ in a matching subdirectory and remove the percent sign before its include line in main.tex. Do not add a second document class.
- figures/PCA and figures/jPCA contain the plots. For example, \pic[.9]{PCA/projection}{projection}{Caption text.} inserts a plot. Link to it with Figure~\ref{fig:projection}. Use a unique label for each plot.
- Add a source to references.bib and refer to it using \cite{key}. The reference list contains only cited works.
- backmatter/solutions.tex uses labels from \problem{key}{Heading} in each chapter. Add the matching \answer{key}{Heading} and mathematical solution. backmatter/formulas.tex contains the reference sheet and data attribution.
- For a book with more active chapters, replace the fixed subtitle in frontmatter/cover.tex as needed.

## Run the two numerical examples locally

Unzip the source and run the following from its root. Python 3.9 or newer and NumPy are sufficient. Neither script writes to the input files. Each script prints its checks to the terminal.

    python3 -m pip install numpy
    python3 labs/1_steps/Step1_PCA_Reconstruction.py
    python3 labs/1_steps/Step2_jPCA_Refit.py

Step 1 is a synthetic calculation with four mean-centered states and two variables. Expected retained fraction is 0.80 and the mean squared reconstruction error per entry is 1.
Step 2 refits the real skew operator using the projected normal equation. The positive rates are 7.99898, 4.82180 and 0.75081 rad/s, with a six-dimensional zero-baseline velocity score of 0.488614. The script checks the normal equation, reconstruction and all three two-dimensional projectors. The full-space scores are condition averages. Only the numerical examples printed in the book are executable here.

## Example provenance

All empirical curves derive from the public reaching example accompanying Churchland et al. (Nature, 2012, https://doi.org/10.1038/nature11129), via the supplied From PCA to jPCA teaching collection. See references.bib. Cite the original authors and check their reuse terms before redistribution. No unpublished recordings or journal article PDFs are included.

- labs/3_data/reach_scores.csv is a lossless text export of z from classic_scores.npz. Condition IDs 1 through 108 denote row order in that collection. Each ID has 21 rows in 10 ms increments from -50 through 150 ms relative to the labeled population change. The final six columns are PC scores from 218 units. The time derivatives use adjacent starting states within each condition. The archive documented soft normalization by each unit's range over 61 time bins plus 5 spikes/s, followed by across-condition subtraction at each time.
- labs/3_data/reach_axes.csv is a 6 by 6 real matrix, no header. Each column contains one archived jPC direction in the six-PC basis. Within-plane orientation can change between eigensolvers. The figures use the archived axes. The five highlighted conditions are 5, 24, 34, 42 and 62 using one-based IDs.
- labs/3_data/classic.json is the supplied summary. The full population variance fraction uses time_centered.retained. No raw firing-rate matrix or original neuron loading matrix is in this project. The global_only field reports an alternate upstream analysis.
- The sensitivity analysis uses six condition folds from a NumPy default_rng(2012) permutation, 90 training conditions and 18 held conditions per fold. It holds the upstream projection fixed. The original scripts for the extra sensitivity checks remain in the supplied jPCA_Materials collection.

