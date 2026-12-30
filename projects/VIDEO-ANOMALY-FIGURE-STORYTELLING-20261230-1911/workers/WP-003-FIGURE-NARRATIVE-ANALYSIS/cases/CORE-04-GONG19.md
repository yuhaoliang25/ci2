# CORE-04 — Gong et al. (2019): Memorizing Normality to Detect Anomaly

**Corpus ID:** CORE-04  
**Full identity:** Dong Gong, Lingqiao Liu, Vuong Le, Budhaditya Saha, Moussa Reda Mansour, Svetha Venkatesh, Anton van den Hengel, “Memorizing Normality to Detect Anomaly: Memory-Augmented Deep Autoencoder for Unsupervised Anomaly Detection,” ICCV 2019.  
**DOI:** https://doi.org/10.1109/ICCV.2019.00179  
**Corpus version:** 0.1  
**Inspection source:** Undermind full-text reader, cite key `Gon19`, Industrial Video Anomaly Detection workspace.  
**Inspection scope:** Figures 1–7 and Tables 1–4 in the main paper.  
**Inspection status:** PDF-backed visual inspection by the Undermind full-text reader. The PDF itself has not been downloaded into the project repository.

## 1. Argument reconstructed from the visual sequence

The paper proposes a memory-augmented autoencoder (MemAE) to constrain reconstruction toward learned normal patterns. Its visual narrative is:

1. **Conceptual intuition:** a conventional AE may reconstruct anomalies too well; memory retrieval should constrain reconstruction to normal prototypes (Fig. 1).
2. **Mechanism:** the encoder produces a query, the memory is addressed with attention, hard shrinkage makes the read sparse, and the retrieved latent is decoded (Fig. 2).
3. **Image-task evidence:** image anomaly benchmarks and qualitative examples of decoded memory items and anomaly reconstruction (Table 1; Figs. 3–4).
4. **Video-task evidence:** temporal normality score traces, benchmark AUC, and spatial reconstruction-error maps (Fig. 5; Table 2; Fig. 6).
5. **Sensitivity and component evidence:** memory-size sensitivity and component ablations (Fig. 7; Table 4).
6. **Cross-domain extension:** KDDCUP results beyond vision (Table 3).

Figures 1–2 explain the method; Figures 3–6 and Tables 1–3 show examples and results; Figure 7 and Table 4 support sensitivity and component claims.

## 2. Figure-by-figure and table analysis

| Graphic | Page | Reader question / narrative role | Visible encoding | Contribution and limitations |
|---|---:|---|---|---|
| Fig. 1 | 1 | Why should memory-augmented reconstruction help anomaly detection? | Normal/abnormal inputs are encoded; latent representations relate to memory prototypes; retrieved patterns are decoded; normal and abnormal reconstruction errors are contrasted. Caption assumes one memory item is addressed. | Accessible conceptual opening. It is not experimental evidence; the single-item illustration hides multi-item weighted reads and may imply a literal one-slot retrieval. |
| Fig. 2 | 3 | Where does memory enter the AE, and how is the read constrained? | Input → encoder query z → memory addressing → weights w → hard shrinkage → normalized weights → retrieved latent z-hat → decoder. | Main architecture figure. Clearly locates memory read and shrinkage. It does not show a detailed memory-writing algorithm; the paper updates memory by backpropagation with encoder/decoder parameters. |
| Table 1 | 6 | Does MemAE improve image anomaly detection over AE and other methods? | Average AUC on MNIST and CIFAR-10 for OC-SVM, KDE, VAE, PixCNN, DSEBM, AE, MemAE-nonSpar, MemAE. MemAE: 0.9751 and 0.6088. | Compact comparison; includes AE and non-sparse MemAE. Averages hide per-class variation and no uncertainty is shown. |
| Fig. 3 | 6 | What might an individual memory slot represent? | MNIST normal “9” training samples beside decoded output from a randomly selected memory slot; output is blurry/noisy but digit-like. | Makes latent memory tangible. One selected slot does not establish what all slots encode; “prototype” is author interpretation. |
| Fig. 4 | 6 | Does memory change reconstruction of out-of-class inputs? | Input, AE reconstruction, and MemAE reconstruction for “9” after training on “5” and “4” after training on “2”. | Strong qualitative mechanism example. Only two cases; no error values or frequency statistics; difference cannot be attributed to memory alone from the image. |
| Fig. 5 | 6 | Do frame-level normality scores fall during anomalies? | Score-versus-frame plots for UCSD-Ped2 and ShanghaiTech, with thumbnails and labeled event intervals (cycling/chasing). | Connects score dips to visible events. Selected examples only; no threshold, score distribution, or false-alarm view. |
| Table 2 | 7 | How does MemAE compare on video anomaly datasets? | AUC on UCSD-Ped2, Avenue, ShanghaiTech. MemAE exceeds AE and MemAE-nonSpar but is below Frame-Pred in the displayed values. | Important qualification to broad superiority claims. Incomplete cells and heterogeneous methods make it not a fully controlled comparison. |
| Fig. 6 | 7 | Does the spatial error map highlight the anomalous region? | Abnormal frame, AE reconstruction-error map, MemAE reconstruction-error map; red box marks the event. | Direct spatial comparison. Single frame, no localization metric; red box is annotation, not model output. |
| Fig. 7 | 7 | Is performance sensitive to memory size? | UCSD-Ped2 AUC vs memory size N=500–3000; curve rises then plateaus near 0.94. | Direct sensitivity check. One dataset, limited range, no error bars or repeated-run variation. |
| Table 3 | 8 | Does the approach extend beyond image/video to cybersecurity data? | Precision, recall, F1 for OC-SVM, DCN, DSEBM, DAGMM, AE, MemAE-nonSpar, MemAE. MemAE has highest listed values. | Shows broader applicability. The experiment treats attack-labeled samples as normal training data; this setup must accompany interpretation. |
| Table 4 | 8 | Which MemAE components contribute to video AUC? | UCSD-Ped2 AUC for AE, AE-l1, MemAE-nonSpar, MemAE without shrinkage, without entropy loss, and full MemAE. Full model is highest at 0.9410. | Central ablation evidence for sparse addressing components. Single dataset and no uncertainty; point differences are not statistical proof. |

## 3. Memory mechanism: figure versus text

A particularly important distinction for visual storytelling is what the diagram shows versus what the paper specifies:

- **Figure 1** gives the conceptual rationale: memory should constrain reconstruction toward normal patterns.
- **Figure 2** shows the actual read path: encoded query, cosine-similarity attention, hard shrinkage, renormalization, weighted read, decoder.
- **Memory writing is not shown as a separate controller.** The paper describes memory contents as jointly optimized with the encoder and decoder by backpropagation/gradient descent. Do not redraw it as an explicit read/write controller unless the implementation supports that.
- **Figure 3** offers a qualitative decoded-memory example; it does not establish that every memory slot is a clean normal prototype.
- **Figures 4 and 6** show reconstruction differences and spatial error maps; they do not establish a universal threshold or calibrated localization.

The figure sequence needs the equations and method text to make the memory update semantics precise. Figure 2 is the architecture anchor; the body text supplies the exact addressing and optimization mechanism.

## 4. Paper-level narrative assessment

### What works

- **The opening intuition is accessible:** Fig. 1 turns a memory constraint into a normal-vs-abnormal reconstruction contrast.
- **The architecture figure exposes the central intervention:** Fig. 2 clearly places memory between encoder and decoder and shows the sparse read.
- **The authors make latent memory concrete:** Fig. 3 is a useful bridge from abstract memory slots to visible examples.
- **Qualitative reconstruction examples directly support the mechanism:** Fig. 4 aligns input, AE, and MemAE outputs.
- **The paper tests both video score and spatial evidence:** Fig. 5 shows temporal behavior; Fig. 6 shows a spatial error map.
- **Ablation is explicitly connected to the method's claimed mechanism:** Table 4 isolates shrinkage and entropy sparsity.

### What is weak or risky

- **Conceptual simplification:** Fig. 1 depicts one addressed item, while the actual mechanism uses weighted multi-slot reads and shrinkage.
- **Memory prototype claims are inferential:** Fig. 3 shows one decoded slot; it does not characterize the memory bank as a whole.
- **Qualitative evidence is sparse:** Figs. 4–6 show selected examples; there is no localization metric in Fig. 6.
- **Benchmark comparison contains an important qualification:** Frame-Pred exceeds MemAE on all three displayed video datasets in Table 2.
- **Sensitivity and ablation evidence are narrow:** Fig. 7 and Table 4 use UCSD-Ped2 only and have no uncertainty.
- **Cross-domain experiment requires setup context:** Table 3's treatment of attack-labeled samples as normal must be read from the text.

## 5. Transferable lessons

1. **Use a conceptual figure to state the mechanism's intended advantage, then a second figure to show the actual computational path.** Fig. 1 motivates; Fig. 2 specifies.
2. **Make sparse/attention mechanisms visible as intermediate stages.** Showing raw weights, shrinkage, and normalized weights helps readers understand what the model actually does.
3. **Use qualitative examples that align input, baseline output, and proposed output.** Fig. 4 is a compact and effective comparison pattern.
4. **Separate temporal score evidence from spatial localization evidence.** Fig. 5 and Fig. 6 answer different questions.
5. **Use ablation tables to test the mechanism's own components.** Table 4 is more relevant to the claimed sparse-memory mechanism than a generic benchmark score alone.
6. **Do not overclaim from a single decoded prototype or anomaly frame.** Label such examples as illustrations and support broad claims with aggregate evidence.
7. **Expose benchmark counterexamples.** Table 2's Frame-Pred results qualify the claim that MemAE is better than prior video methods.
8. **Clarify training/update semantics in the architecture figure or its caption.** A reader should not infer an explicit write controller when memory is optimized by gradient descent.

## 6. Figure index and evidence locators

| Locator | Page | Inspection evidence |
|---|---:|---|
| Fig. 1 | 1 | [REGION: page=1, bbox=289,481,587,915] |
| Fig. 2 | 3 | [REGION: page=3, bbox=74,60,378,912] |
| Table 1 | 6 | [REGION: page=6, bbox=70,61,275,444] |
| Fig. 3 | 6 | [REGION: page=6, bbox=575,60,739,492] |
| Fig. 4 | 6 | [REGION: page=6, bbox=73,483,262,915] |
| Fig. 5 | 6 | [REGION: page=6, bbox=237,483,412,913] |
| Table 2 | 7 | [REGION: page=7, bbox=69,60,359,490] |
| Fig. 6 | 7 | [REGION: page=7, bbox=76,484,237,911] |
| Fig. 7 | 7 | [REGION: page=7, bbox=505,482,682,913] |
| Table 3 | 8 | [REGION: page=8, bbox=69,60,250,489] |
| Table 4 | 8 | [REGION: page=8, bbox=0,0,1000,1000] |

## 7. Evidence limitations

- Inspection is based on the full-text reader's PDF-backed visual analysis; the source PDF is not stored in the repository.
- The provided PDF contains no separate supplement.
- Figure 3 is one selected memory slot; it cannot establish the full distribution or semantic meaning of all memory slots.
- Figure 6 is a single spatial localization example; no localization metric is shown.
- Table 2 contains incomplete entries and a counterexample to broad superiority claims.
- Table 4 and Figure 7 report point estimates on one dataset without uncertainty.

## 8. Case conclusion

Gong et al. (2019) is a strong visual-storytelling case for a method whose novelty is an internal representation constraint. The strongest figures are Fig. 1 (conceptual intuition), Fig. 2 (actual memory read path), Fig. 4 (baseline-vs-proposed reconstruction), and Fig. 6 (spatial error evidence). Table 4 provides the most direct component-ablation evidence. The key lesson is to distinguish a simplified conceptual story from the actual computational mechanism and to ensure that visual examples do not overstate what the quantitative evidence establishes.
