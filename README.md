# Mechanisms-of-cross-species-vocal-learning-in-flycatchers

# Overview
This repository hosts the code and data required to replicate the results in the MS 'Mechanisms of cross species vocal learning in flycatchers (Ficedula)'
.

# Abstract

When closely related songbird species come into secondary contact, their mating songs often converge due to social learning. Although such convergence can increase the risk of maladaptive hybridisation, its proximate mechanisms remain poorly understood. Convergence has traditionally been attributed to learning heterospecific song elements absent from conspecific repertoires. However, given natural acoustic overlap between closely related species, convergence could also arise from the increased production of shared song elements. We tested this in sympatric flycatchers on Öland, Sweden, where pied flycatchers produce converged songs resembling those of collared flycatchers. We found that converged songs included both exclusively heterospecific song elements and an excess of shared elements, suggesting that both pure heterospecific learning  and pre-existing acoustic overlap contribute to convergence. Notably, only pied flycatchers exhibit mixed singing, raising the question of why convergence is asymmetric. We tested whether this asymmetry was explained by local collared flycatcher abundance in breeding territories, but found no such association. This suggests that species differences in learning predispositions, rather than variation in social exposure as adults, may underlie asymmetric song convergence. Our findings highlight the role of plasticity in vocal learning and the complex interplay between innate biases and experience in shaping song evolution. 

Note: Abbreviations for the three studied groups are allopatric pied flycatchers (PF), sympatric pied flycatchers (sympatric PF) and collared flycatchers (CF). 

## Table of Contents
- [Data and File overview](#data-and-file-overview)
- [Methods to generate data](#methods-to-generate-data)
- [File specific information](#file-specific-information)

## Data and File overview

This repository contains the following:
1. Data: 
- `Individual_metadata.csv`
- `song_mds_final.csv`
- `syl_forlda.csv`
- `syl_mds_final.csv`
2. Codes:
- `Part1_Conduct_LDA.R`
- `Part2_Characterising_acoustic_convergence.R`
- `Part3_ancestry_vs_learning.R`
- `Part4_asymmetric_convergence.R`
3. The OSF directory also contains the Luscinia database folder which contains a compressed version of the raw acoustic recordings and annotations
  used in this paper. The zipped file includes the luscinia database 'Oland_mixedsinging.db' that contains the raw acoustic recordings and annotations used in the project. To be able to open the Luscinia database, you need to have the software Luscinia downloaded on your computer: https://github.com/rflachlan/Luscinia/releases
  


Description of files and relationship between files:
1. `Individual_metadata.csv` contains information on the social environment of sympatric PF individuals and is used in `Part4_asymmetric_convergence.R`. 
2. `song_mds_final.csv` contains song acoustic similarity information and is used in `Part1_Conduct_LDA.R` and `Part2_Characterising_acoustic_convergence.R`
3. `syl_forlda.csv` contains syllable acoustic similarity information and is used in `Part1_Conduct_LDA.R`
4. `syl_mds_final.csv`contains outputted syllable data from `Part1_Conduct_LDA.R` and is used for the proceeding analysis for `Part2_Characterising_acoustic_convergence.R`,`Part3_ancestry_vs_learning.R` and `Part4_asymmetric_convergence.R`

## Methods to generate data

1. Description of methods used for collection/generation of data: 
Dataset `song_mds_final.csv`, `syl_forlda.csv`, `syl_mds_final.csv`
The song and syllable repertoires of 107 flycatchers were recorded and analysed for the study. They contain songs and syllables of allopatric pied flycatchers from Lund (N = 3923 sylables, 361 songs, 38 individuals) and from Tovetorp (N = 335o syllables, 348 songs, 24 individuals) in Sweden. They also include songs and syllables of sympatric pied flycatchers on Öland (N = 4512 syllables, 625 songs, 25 individuals) and collared flycatchers also on Öland (N = 2781 syllables, 343 songs, 20 individuals). 

Songs of each individual were imported into a database using the Luscinia sound analysis program (http://github.com/rflachlan/luscinia, version 2.17.11.22.01). For each song, the elements (the smallest unit of a song, subunits of a syllable) were measured as a continuous sound sequence and were grouped into syllables if the gap between them was less than 30ms. In order to compare how vocalisations differed between unmanipulated males from the Dutch and Swedish populations and translocated males, the structure of each syllable within a song was compared with every other syllable in the dataset using a dynamic time warping (DTW) algorithm. The analysis was carried out with a compression factor of 0.0001, time SD weighting of 1, maximum warp of 25 % and a minimum element length of 25 samples. Additionally, we used the following weightings for time (5), mean frequency (1), mean frequency change (1), normalised mean frequency (1) with all other acoustic features left at the standard values. The output of the DTW analysis are multiple syllable dissimilarity matrices with the acoustic distance for each acoustic measurement between all possible pairs of syllables in the dataset. Further, using the non-metric multidimensional scaling function in Luscinia, we converted the syllable dissimilarity matrices into Euclidean dimensions, resulting in the corresponding datasets. The exact same analyses were carried out at the song level to generate `song_mds_final.csv`. Both `song_mds_final.csv` and `syl_mds_final.csv` contain some extra columns that are the outputs from `Part1_Conduct_LDA.R`. 

Dataset `Individual_metadata.csv` contains information on the social environment of sympatric PF on Öland. The flycatcher population in Öland has been monitored since 2002, giving us a fine-scale idea of what the social environemnt of breeding individuals looks like. 

2. Instrument- or software-specific information needed to interpret the data: 
R v.4.4.2 https://www.r-project.org/; see the file names Packages used for all versions of packages used in the current study. 

## File specific information
1) Individual_metadata.csv: Number of variables: 5, Number of rows: 31

1. Variable List:
- "Species1" = Group each individual belongs to: Sympatric pied flycatcher or Collared for individuals breeding on Öland
- "Individual" = Individual identity
- "nearest_neighbor_species" = Species identity of the breeding individual closest to the focal individual
- "pf_occupied_box" = Number of boxes in the area occupied by pied flycatchers
- "cf_occupied_box" = Number of boxes in the area occupied by collared flycatchers
These variables were then used to calculate:
- "piedtocol_prop" = Proportion of pf_occupied_box/cf_occupied_box + pf_occupied_box
- "local_env" = If piedtocol_prop >= 0.5 ~ 'Pied dominant', If piedtocol_prop <= 0.5 ~'Collared dominant'.

The variables local_env and nearest_neighbor_species are the two variables that are finally used to depict the social environment of individual flycatchers. 
  
2) syl_mds_final.csv: Number of variables: 24, Number of rows: 14566

song_mds_final.csv: Number of variables: 24, Number of rows: 14566

1. Variable List:
- "Species1" = Group each individual belongs to: Sympatric pied flycatcher, Collared flyctacher or Allopatric pied flycatcher
- "Individual" = Individual identity
- "Species" = Group each individual belongs to (same as Species1), but allopatric pied flycatcher is split into Lund and Tovetorp
- "Population" = Identity of which population each row comes from and which year
- "Song" = Song identity
- "Year" = Year of recording
- "class" = whether the syllable or song was classified to Allopatric pied flycatcher or collared by the LDA model from `Part1_Conduct_LDA.R`
- "post_Collared" = the posterior collared probability of each song and syllable predicted from the LDA model from `Part1_Conduct_LDA.R`
- "LD" = LD scores of song and syllables predicted from the LDA model from `Part1_Conduct_LDA.R`
- "pc_1_value" to "pc_10_value" = First ten principal component scores for each song from the dynamic time warping analysis
- "pc_1_value_trans" to "pc_10_value_trans" = LD

3) `syl_forlda.csv`: same as syl_mds_final.csv but without columns: Year, class, post_Collared and LD and PC1-10 trans values.

