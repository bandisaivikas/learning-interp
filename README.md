# learning-interp
## Toy model of superposition
**1. What I did**
Built a toy model to check how superposition works and how it relates to features, sparsity and activation. The model has 2 dimensions and 5 features.

**2. What I found**
Fitting 5 features into 2 dimensions has some drawbacks, but compared to the pros the cons are small, so the model accepts them.
If we assign one neuron to each feature, n dimensions can only hold n features. By introducing sparsity and activation, we can hold more. I think it could be up to exp(N).

**3. What surprised me**
The drawback: when two features appear together, the model gets both directions, they add up, and it gives the wrong answer.
The sparsity of the input decides how much superposition training finds.

**Extra finding (10 runs per setting)**
Average features kept: 1% → 4.8, 10% → 4.8, 90% → 2.5.
Sparsity sets which arrangement is best, but training doesn't always find it.
At 1% and 10%, 2 out of 20 runs got stuck with fewer features.
