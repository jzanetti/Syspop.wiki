## Adding business

Individuals in the synthetic population are affiliated with specific companies based on their occupations. This comprehensive dataset is constructed by integrating information from the pre-generated synthetic data:

- [base population](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-Base-population)
- [commute data (home and work)](https://github.com/jzanetti/Syspop/wiki/Synthetic-population:-adding-commute)

and raw input data:

- [business data](https://github.com/jzanetti/Syspop/wiki/Input:-business)

Therefore, in order to produce the business information, we need to produce the synthetic ``base population`` and ``commute data`` first.

It's important to note that the employee counts in both the ``business data`` and ``commute data (home and work)`` are derived from distinct sources. Consequently, there may be discrepancies between the two datasets. In this context, we consider the ``business data`` as the reference standard and align the employee counts from the "commute data (home and work)" to match it.