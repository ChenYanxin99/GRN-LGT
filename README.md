# GRN-LGT

Gene regulatory networks (GRNs) depict the intricate interactions among genes, which are essential for understanding complex cellular biological processes. However, predicting potential links in GRNs presents substantial challenges. A key limitation of current approaches is their reliance solely on single-cell gene expression data, which neglects important regulatory signals encoded in DNA sequences. Furthermore, the sparse nature of GRNs restricts communication between gene nodes and introduces a significant imbalance between known and unknown links, further hindering the identification of novel regulatory interactions. To overcome these limitations, we propose **GRN-LGT**, a predictive model for GRN link prediction that integrates a gene language model **DeepGene** with a **Graph Transformer**. **GRN-LGT** employs **DeepGene** language model to encode gene sequences and extract sequence-level features. It then fuses these sequence-derived features with single-cell gene expression features, and feeds the combined representations into a **Graph Transformer** to generate gene node embeddings. Finally, the model is trained in a supervised manner with known GRN links. Compared to existing methods, **GRN-LGT** demonstrates greater robustness and achieves the best average performance across 44 downstream tasks encompassing multi-species datasets.

## 1. Environment setup

Please see `GRN-LGT/requirements.txt`.

## 2. Dataset

The original data is in `GRN-LGT/Dataset`.

After being divided into training set, validation set and test set, they are in the `GRN-LGT/train_validation_test`.

The code used to split the data is in `Train_Test_Split`.

## 3. Run

Please see `GRN-LGT/run_sh`.

Download the DeepGene model parameters using this [link](https://drive.google.com/file/d/168GNy3zA8aqlZ1Wq8mR6aHthF3CLmczV/view?usp=drive_link) and put them in the directory `GRN-LGT/gene_emb_model_params` after downloading.


