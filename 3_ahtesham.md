# Ahtesham Ibne Mostafa · 24241309

GitHub · [Ahtesham Ibne Mostafa](https://github.com/Ahtesham-Ibne-Mostafa?tab=repositories)

## Contribution

My contribution to the project covers the three required tests, experiment configurations, and Experiments A (β) and B (latent size). I worked on implementing these components, integrating them into the project, and verifying their outputs, with AI assistance for debugging, code refinement, and implementation guidance.

### Tests and settings

I implemented the three required tests to verify that the KL divergence is zero when the encoder matches the prior, that the model and loss functions return the expected shapes, and that two short runs with the same random seed produce identical first-epoch losses.

I also worked on configuring Experiments A to F according to the Appendix A requirements, including the random seed (1609), latent sizes (12 and 3), and β values (0.25, 1, and 2).

### Experiment A: Changing β

| β | Reconstruction | KL | Negative ELBO |
|---|---:|---:|---:|
| 0.25 | 216.10 | 23.53 | 239.63 |
| 1 | 223.81 | 12.72 | 236.52 |
| 2 | 230.45 | 9.27 | 239.72 |

As β increased, the KL divergence decreased while the reconstruction error increased. Among the three configurations, β = 1 achieved the lowest negative ELBO.

### Experiment B: Changing the latent size

| Latent size | Reconstruction | KL | Negative ELBO |
|---|---:|---:|---:|
| 12 | 223.75 | 12.72 | 236.47 |
| 3 | 236.16 | 8.67 | 244.83 |

Reducing the latent dimension from 12 to 3 increased the reconstruction error and negative ELBO. This indicates that the smaller latent space had less capacity to represent the input data effectively.

All reported values are validation results in nats per image.

## AI Usage

| Tool | Purpose | Files or sections affected | My contribution and verification |
|---|---|---|---|
| Claude | Assisted with reviewing and refining the three test implementations, including identifying potential assertion and reproducibility issues. | `tests/` | I worked on the test implementations, reviewed the suggested changes, integrated the necessary updates, and checked that the tests behaved as expected. |
| Claude | Helped interpret the Appendix A requirements and verify experiment configuration parameters. | `configs/` | I configured the experiment settings and used AI assistance to cross-check parameter values, random seed consistency, and configuration structure. |
| Claude | Provided debugging assistance and suggestions for improving the β experiment implementation. | `experiments/exp_a_beta.py` | I worked on the experiment implementation, reviewed the suggested code changes, and checked the validation metrics for each β value. |
| Claude | Helped troubleshoot the latent dimension configuration and refine the corresponding experiment implementation. | `experiments/exp_b_latent.py` | I implemented and adjusted the experiment, checked the latent dimension settings, and verified the reported reconstruction, KL, and negative ELBO values. |
| Claude | Provided Git and GitHub workflow guidance, including troubleshooting repository management and reviewing commit message wording. | Repository workflow | I performed the repository operations, managed the project changes, and handled the commits and GitHub updates. |
| Claude | Assisted with reviewing the structure, clarity, and wording of this contribution statement. | `docs/members/ahtesham.md` | I provided my contribution details, reviewed the generated draft, and edited it to accurately represent my work and AI assistance. |

**AI usage statement:** AI tools were used as development assistants for debugging, understanding implementation details, reviewing code, and refining existing implementations. The project work, code integration, experiment execution, result verification, and final review were carried out by me.
