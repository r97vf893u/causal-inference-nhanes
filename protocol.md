# Protocol

This document fixes the estimand for the current pipeline. It was written after an earlier version of the study had estimated the effect on the same data by matching and inverse-probability weighting. Every causal analysis in the pipeline is an instance of this specification, and each departure from it is a named sensitivity analysis listed below.

## Estimand

The target quantity is the population average treatment effect on the treated at five years. It is the difference between the five-year mortality risk of noninstitutionalized U.S. adults aged 40 and older who meet the aerobic activity guideline and the risk those same adults would have faced had they not met it.

The population is defined by the pooled examination weights of six NHANES cycles from 2007 through 2018. Exposure is meeting the guideline of 150 moderate-equivalent leisure minutes per week at the examination, with vigorous minutes counted twice. The outcome is all-cause death within 60 months in the linked mortality data, with follow-up through 2019. The risk difference comes from weighted Kaplan-Meier curves.

## Identification

The adjustment sets derive from the causal diagram in `R/dag.R`. The diagram encodes which variables cause which, and `dagitty` reads each set from it under the canonical criterion, which conditions on ancestors of the exposure and outcome and excludes descendants of the exposure by construction. A derived set stays tied to the diagram, and the exclusion of descendants becomes a property of the criterion. Body mass index is a descendant of activity, which keeps it out of the primary adjustment. Survey cycle has edges to both exposure and outcome, which brings calendar time into the adjustment.

## Estimation

Entropy balancing reweights the control arm to the treated arm on the derived adjustment set, with the pooled examination weight as a sampling weight. The risk difference is read from the balanced survival curves at 60 months. Variance comes from Rao-Wu-Yue-Beaumont rescaled bootstrap replicate weights that resample primary sampling units within the strata of the design, and the balancing model refits inside every replicate. Every reported interval passes through this one construction.

## Co-primary landmark

Reverse causation is the largest threat, which makes the landmark analysis co-primary. Participants who died or were censored before 24 months are excluded, follow-up re-anchors at the landmark, and the risk difference is estimated over the following 60 months. The risk ratio is reported beside it, since baseline risk is higher in the later window. The size of the attenuation is the most informative result the study produces.

## Named sensitivity analyses

1. A ten-year horizon on the same weighted curves.
2. A positive control of current against never smoking, with its own derived adjustment set.
3. A negative control on accidental death, estimated as an Aalen-Johansen cumulative incidence with other causes as competing events. It uses the 2007 through 2014 cycles, the only ones whose public-use mortality file releases the accident code.
4. A mediator pair on the subset with measured body mass index, one fit without it and one with it.
5. An E-value on the risk-ratio scale for unmeasured confounding.
6. A dose-response analysis over four bands of weekly minutes, 0, 1 to 149, 150 to 299, and 300 or more. Entropy balancing weights all four bands to the whole cohort, which makes the estimand the average treatment effect in that population, and each band is compared with the zero band at 60 months. The 300 or more band is also compared with the two lower active bands. This analysis was added after the primary results.

## Open items

Missing family income is handled by complete-case deletion. The primary exposure is dichotomized at 150 minutes per week, and finer bands enter only the dose-response analysis. Most of the conditional independencies implied by the causal diagram remain untested against the data. The arrows from education to income and from age to education were added after their rank correlations in the cohort, 0.48 and -0.10, contradicted the earlier diagram. Both adjustment sets are unchanged.
