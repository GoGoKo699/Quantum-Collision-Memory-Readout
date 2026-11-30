# Educational anchor

Howard M. Wiseman and Gerard J. Milburn, *Quantum Measurement and Control*, Cambridge University Press, 2010, hardback ISBN 978-0-521-80442-4. The reading locations and starting pages below were verified against the publisher's frontmatter. The project derives its channel and sampling formulas from the stated physical model. [Cambridge book record](https://www.cambridge.org/core/books/quantum-measurement-and-control/F78F445CD9AF00B10593405E9BAC6B9F) · [Publisher frontmatter](https://assets.cambridge.org/97805218/04424/frontmatter/9780521804424_frontmatter.pdf) · [DOI](https://doi.org/10.1017/CBO9780511813948)

| Read | Use in this project |
|---|---|
| Appendix A.2 and §1.2, as needed | Tensor products, density operators and probabilities for the two-qubit apparatus |
| §§1.3–1.4, pp. 27 and 32 | Operators for outcomes, quantum instruments and unnormalized conditional bath states |
| §§2.1–2.4, pp. 51, 54, 62 and 68, for context | Precision of parameter estimation and the effect of the measurement setting |
| §2.7, p. 85 | Binary discrimination and the role of accessible measurements |
| §§3.6–3.7, pp. 119 and 121, for context | Positive open-system dynamics and decoherence when a probe or bath degree of freedom is discarded |
| §§4.1–4.2, pp. 148 and 149, and §4.8, p. 190 | Conditioning on a trajectory, separating the probability of an event from its state update, and modeling detector imperfections |

## From the source to the collision experiment

| Textbook object | Here |
|---|---|
| Composite state and marginal | The probe and bath occupy separate qubit registers. A fresh probe can interact with a bath state already conditioned on the earlier record. |
| Outcome operator | A flipped probe produces the bath operator $`-i\sin\theta\,\lvert w\rangle\langle-w\rvert`$. Its branch probability depends on the incoming bath, while its normalized output is the known input $`\lvert w\rangle`$. |
| Estimation | The final probe flip estimates a component of the output of the fixed bath map $`r\mapsto\ell+Tr`$. The [fresh-bath estimator](../science/tomography.md) takes sign moments. The [retained-bath estimator](../science/retained-bath-tomography.md) groups its observations by signed input. |
| Discrimination | The choice to record or discard the middle probe changes the available outcome laws. The [fresh-bath test](../science/testing.md) compares them on the same supply of mixed bath states. |
| Imperfect detection | The [middle-readout noise model](../science/readout-noise.md) applies an independent bit error to the reported outcome. The conditional quantum state follows the actual measurement. |

The [30-milestone map](MILESTONES.md) develops the two-collision experiment and connects it to the retained-bath extension. Its final exercise compares how an observable probe flip can certify a bath input for tomography or a sector for sensing.
