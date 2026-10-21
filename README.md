# Bayesian networks

## Foundations and model families

- **[Introducing Bayesian networks](https://bayesian-intelligence.com/publications/bai/book/BAI_Chapter2.pdf)** — 2010. Book chapter on DAGs, conditional probability tables, independence and evidence propagation; from the second edition of Bayesian Artificial Intelligence.
- **[Learning with Bayesian networks](https://arxiv.org/abs/2002.00269)** — 1996. Heckerman's tutorial on prior knowledge, parameter estimation, structure scores and incomplete data. Original 1996 manuscript, revised in 2022; arXiv upload dates are later.
- **[Gaussian networks](https://arxiv.org/abs/1302.6808)** — 1994. Develops Bayesian scores for learning networks of normally distributed variables, using prior-network assessments and likelihood equivalence.
- **[Mixed graphical models](https://doi.org/10.1214/aos/1176347003)** — 1989. Models associations among qualitative and quantitative variables; characterizes decomposable cases. Covers graphs with directed and undirected edges, beyond ordinary Bayesian networks.
- **[Copula Bayesian networks](https://papers.nips.cc/paper/3956-copula-bayesian-networks.pdf)** — 2010. Combines a Bayesian-network factorization with copulas to model continuous multivariate densities while separating marginal distributions from dependence.
- **[Dynamic network forecasting](https://arxiv.org/abs/1303.5396)** — 1992. Extends static belief networks with contemporaneous and lagged dependencies, combining network refinement with time-series forecasting.
- **[Dynamic Bayesian networks](https://www.cs.ubc.ca/~murphyk/Thesis/thesis.pdf)** — 2002. Murphy's thesis covers factored temporal states, exact and approximate inference, and learning; includes hierarchical HMMs and Rao–Blackwellized particle filtering.

## Exact and approximate inference

- **[Bucket elimination](https://arxiv.org/abs/1302.3572)** — 1996. Unifies belief updating, most-probable explanations and expected-utility computation through variable elimination; combines elimination with conditioning to trade memory for computation.
- **[Factor graphs and sum-product](https://people.csail.mit.edu/jrennie/papers/other/kschischang-sumproduct-01.pdf)** — 2001. Expresses factorizations as bipartite graphs and computes marginal functions by message passing; connects belief propagation, forward–backward and Kalman filtering.
- **[Loopy belief propagation](https://arxiv.org/abs/1301.6725)** — 1999. Tests message passing on graphs with cycles. It can produce useful approximations, but the experiments also show oscillation and inaccurate marginals; convergence alone is not an accuracy certificate.
- **[Sum-product networks](https://proceedings.mlr.press/r9/poon11a.html)** — 2011. Uses weighted sums and products to represent distributions with tractable marginals under completeness and consistency conditions; a related alternative to general graphical-model inference.

## Independence tests and Markov blankets

- **[Equivalence of causal models](https://arxiv.org/abs/1304.1108)** — 1990. Characterizes when graphs encode the same conditional independencies. Observationally equivalent structures limit what independence-based discovery can orient.
- **[PC in high dimensions](https://jmlr.org/papers/v8/kalisch07a.html)** — 2007. Analyzes PC for sparse Gaussian DAGs under faithfulness and regularity assumptions; conditional-independence testing identifies an equivalence class rather than every causal direction.
- **[Grow–Shrink](https://www.cs.cmu.edu/~dmarg/Papers/PhD-Thesis-Margaritis.pdf)** — 2003. Grows a candidate Markov blanket by adding conditionally dependent variables, then removes redundant ones. Correctness relies on faithfulness and reliable independence tests.
- **[IAMB and variants](https://aaai.org/papers/flairs-2003-073/)** — 2003. Discovers a target's Markov blanket for variable selection and network learning. Soundness assumes a faithful network and reliable conditional-independence tests.
- **[Fast-IAMB](https://www.cs.cmu.edu/~dmarg/Papers/Yaramakala-Margaritis-ICDM05.pdf)** — 2005. Uses speculative additions to accelerate Markov-blanket discovery; the target is a conditionally sufficient variable set for prediction, not a ranking of marginal correlations.

## Scores, search and classifiers

- **[Prior networks and structure scores](https://www.cs.technion.ac.il/~dang/journal_papers/heckerman1995learning.pdf)** — 1995. Combines prior-network assessments, confidence and data into Bayesian scores; likelihood-equivalent structures receive compatible scores under the stated assumptions.
- **[Tree-augmented naive Bayes](https://dang.cs.technion.ac.il/journal_papers/friedman1997Bayesian.pdf)** — 1997. Adds a tree of dependencies among predictors to naive Bayes. Learns that tree using class-conditional mutual information and a maximum-weight spanning tree.
- **[Sparse Candidate](https://arxiv.org/abs/1301.6696)** — 1999. Alternates restricted network search with refinement of small candidate-parent sets, reducing the number of parent combinations considered on large datasets.
- **[Greedy equivalence search](https://jmlr.org/papers/v3/chickering02b.html)** — 2002. Searches equivalence classes through edge additions and deletions; asymptotic correctness depends on the generating model and scoring assumptions, not a finite-sample global optimum guarantee.
- **[Optimal Reinsertion](https://web.engr.oregonstate.edu/~wongwe/papers/pdf/optreinsert.2003.pdf)** — 2003. Removes a variable and its incident edges, then optimizes its reinsertion. The operator's optimum does not imply a globally optimal learned network.
- **[Max–min hill climbing](https://link.springer.com/article/10.1007/s10994-006-6889-7)** — 2006. Combines conditional-independence tests for a candidate skeleton with score-based hill climbing to orient edges; a hybrid of constraint- and score-based structure learning.
- **[Networks with thousands of variables](https://papers.nips.cc/paper/5803-learning-bayesian-networks-with-thousands-of-variables.pdf)** — 2015. Uses inexpensive approximate scores to guide candidate parent-set exploration and improve ordering-based structure search.
- **[Greedy-search computational cost](https://link.springer.com/article/10.1007/s11222-019-09857-1)** — 2019. Analyzes the cost of local distribution fitting within greedy search; counting score evaluations alone can misrepresent runtime across data types and network sizes.

## Continuous optimization of structure

- **[NOTEARS](https://arxiv.org/abs/1803.01422)** — 2018. Recasts linear DAG estimation as continuous optimization with a smooth acyclicity constraint. Acyclicity restricts the graph; it does not establish causal identification from arbitrary data.
- **[DAG-GNN](https://arxiv.org/abs/1904.10098)** — 2019. Uses a graph-neural variational autoencoder and a differentiable acyclicity constraint for nonlinear structure learning; accommodates discrete and vector-valued variables.
- **[DAGMA](https://arxiv.org/abs/2209.08037)** — 2022. Introduces a log-determinant acyclicity characterization over M-matrices and a central-path optimization scheme, evaluated with linear and nonlinear structural equation models.

## Bayesian structure uncertainty

- **[DiBS](https://arxiv.org/abs/2105.11839)** — 2021. Uses a continuous latent representation of graphs for differentiable approximate inference over DAG structures and parameters; retains uncertainty across graphs instead of selecting only one.
- **[DAG-GFlowNet](https://arxiv.org/abs/2202.13903)** — 2022. Learns to construct DAGs by adding edges with a generative flow network, targeting samples proportional to Bayesian graph scores; approximates a posterior over structures.

## Parameter estimation and incomplete data

- **[EM for network parameters](https://arxiv.org/pdf/2002.00269)** — 1996. Alternates inference of expected sufficient statistics with parameter updates. Handles incomplete cases under the model; initialization matters because the likelihood objective can have local maxima.
- **[Bayesian Structural EM](https://arxiv.org/abs/1301.7373)** — 1998. Alternates inference over missing or hidden variables with structure search using expected scores. Friedman extends parameter-only EM to Bayesian model selection; convergence does not imply finding the globally best graph.
- **[Qualitative parameter constraints](https://www.ecse.rpi.edu/~qji/Papers/PR_wenhui.pdf)** — 2009. Combines qualitative domain constraints with incomplete-data likelihood through a penalty formulation and modified EM, restricting parameter estimates using expert knowledge.

## Software

- **[abn](https://arxiv.org/abs/1911.09006)** — 2019. R package for additive Bayesian networks: local generalized linear models accommodate different response distributions; supports structure search and clustered observations.
- **[bnlearn](https://www.bnlearn.com/)** — R tools for structure and parameter learning, discrete/Gaussian/conditional-Gaussian networks, prediction and simulation; includes constraint-based, score-based and hybrid searches.
- **[deal](https://www.jstatsoft.org/article/view/v008i20)** — 2003. R package for discrete and continuous variables restricted to conditionally Gaussian networks; combines conjugate parameter updating with score-based heuristic structure search.
- **[pcalg](https://cran.r-project.org/web/packages/pcalg/)** — R implementations of causal structure discovery and effect estimation, including PC, FCI, GIES and IDA; supported assumptions differ across algorithms.
- **[BNfinder](https://bioputer.mimuw.edu.pl/software/bnf/)** — Python software for static and dynamic network reconstruction, with classification and continuous-variable scoring extensions. The linked documentation describes a legacy Python 2 implementation.
- **[BayesNets.jl](https://github.com/sisl/BayesNets.jl)** — Julia library for representing Bayesian networks, performing inference and learning networks.
- **[pgmpy](https://pgmpy.org/)** — Python tools for probabilistic graphical models, including parameter and structure learning, exact and approximate inference, sampling and causal queries.

## Related Topics

- [Bayesian Inference](https://mlpapers.org/bayesian-inference/)
- [Causal Inference](https://mlpapers.org/causal-inference/)
- [Models](https://mlpapers.org/models/)
