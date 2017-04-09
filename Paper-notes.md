### Outline of paper

Research Question: **How well do RA/Big Data systems do on LA/matrix tasks, relative to LA/matrix systems?**

Common folklore is that LA/matrix systems outperform RA/big data systems on LA/matrix tasks by orders of magnitude. Our evidence suggests the gap is smaller than most expect. RA/big data systems are, in some cases, preferable to LA/matrix systems on LA/matrix tasks, especially when data must be moved out of an RA/big data system into an LA/matrix system in order to use it.

Insights:

* Dense LA systems dominate on dense data. As density decreases, there is a threshold past which sparse approaches outperform dense ones. Sparse LA systems dominate in this region. RA/big data systems are able to compete in the sparse region as well.
* *Is the above consistent across all LA tasks we try, from single-pass MxM to iterative MCL?*

Tasks:

1. MxM (`AB`) -- basic building block of LA. Can be indexed.
2. 3MxM (`ABC`) -- harder to index, measures ability of system to compose operations. FAQ-Optimizable: use indicator projections to optimize.
3. Triangle Counting -- measures ability of system to push down aggregates. In DARPA Graph Challenge.
    * `tr(AAA)/3` directed triangles -- naive approach
    * `sum(AA x A^T)/3` directed triangles, where `x` is Hadamard product (element-wise multiply) and `^T` is transpose -- better approach, uses identity `tr(AB) = sum(A x B^T)`
    * For undirected graphs: `sum(AE^T)/3` undirected triangles -- uses incidence matrix `E`
4. (k-Truss -- up to k iterations. In DARPA Graph Challenge.)
5. MCL -- iterative until epsilon convergence. Need pseudocode.
6. Brandeis Betweenness Centrality -- Need pseudocode.

Dylan wants a table that looks like this for 3MxM. Similar for other experiments.

| r   | nnz(A) | nnz(B) | nnz(C) | nnz(ABC) | time (s) |
|-----|--------|--------|--------|----------|----------|
| 1.2 | ...    | ...    | ...    | ...      | ...      |
| 1.3 | ...    | ...    | ...    | ...      | ...      |

Todo notes / questions:

* What is each systems matrix storage format? Add para on COO (coordinate/triples format), CSC/CSR, DCSC.
* How many nodes does each system use? How much memory?
* Cite Aydin Buluc matrix multiplication studies
* Add r=1.7 data point to Figure 2 to make the lines cross
