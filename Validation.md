
# Validation
Validation is a crucial step in ensuring the accuracy, reliability, and consistency of synthetic populations. It serves to pinpoint data processing errors and enhances the overall robustness of the generated data. An example of the **Syspop** validation is shown [here](https://github.com/jzanetti/Syspop/wiki/Validation-example:-Wellington)

## Error sources
1. The primary source of errors primarily stems from inconsistencies across various datasets. For example, 
    - Considering the variance in child counts between population data and census household data. While the population data may indicate 1000 children, the census household data might only account for 700. Generating a synthetic population necessitates aligning the children in the household dataset with those in the population data. One way is to artificially scale up the number of households so these two datasets can match. Consequently, this results in a higher number of households in the synthetic population compared to the census count.

    - The data on employee numbers from the ``population census`` differs from that of the ``travel census``. To construct a synthetic population, it’s necessary to adjust the employee count from the ``travel census`` to align with the ``population census`` data. Consequently, the number of individuals using a specific mode of transport (e.g., car), or commuting between different areas in the synthetic population, will inevitably exceed the figures from the ``travel census``. This discrepancy is an inherent result of the scaling process required to match the two data sets.

2. The uncertainties in the produced synthetic population can also arise from the utilization of ``numpy.random.choice`` to generate individuals from the population pool. For instance, consider the code snippet below, where we aim to create 100 individuals with a gender distribution of 30% male and 70% female:

    ```
    gender_candidates = ["male", "female"]
    n_individuals = 100
    gender_probs = [0.3, 0.7]
    all_individuals = numpy.random.choice(gender_candidates, size=n_individuals, p=gender_probs)
    ```

    The resulting all_individuals is a list representing individuals, such as ``[male, male, female, male, ...]``.

    However, it's important to note that the ``numpy.random.choice`` function does not guarantee a fixed number of selections for each element. In other words, for the above example, it cannot guarantee that the occurrence (percentage) of ``male`` is precisely 30%, and the occurrence of ``female`` is exactly 70%. The ``p`` parameter specifies the probabilities associated with each entry in the ``gender_candidates`` array ~ when the function is executed, each selection is made independently, according to these probabilities.


    This is similar to flipping a coin: each flip is independent, and while you’d expect to get about the same number of heads and tails over a large number of flips, the exact numbers can vary. The same principle applies to ``numpy.random.choice``: each selection is independent, so the exact numbers can vary.