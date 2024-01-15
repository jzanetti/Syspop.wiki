# Visualization

## Introduction:

**Syspop** provides basic functions for displaying the synthetic population. Depending on the objects to be shown, the output will be in either the ``png`` or ``html`` format.

- In ``png``:
    - The distribution of age
    - The distribution of ethnicity
    - The distribution of gender
    - The distribution of household composition
    - The distribution of social economics
    - The distribution of travel mode

- In ``html``:
    - The location of company
    - The location of hospital
    - The location of household
    - The location of primary school
    - The location of primary_secondary school
    - The location of secondary school
    - The location of restaurant
    - The location of supermart
    - Travelling between home and work

Some examples are given in [vis_examples](https://github.com/jzanetti/Syspop/tree/main/etc/wiki_img/vis_examples)

The visualization for the synthetic population can be produced using:

```
syspop_vis(
    output_dir=output_dir,
    plot_distribution=True,
    plot_location=True,
    plot_travel=True,
    travel_sample_size=250,
)
```

where:

* ``plot_distribution``: if plot distribution of age, gender, ethnicity, social economics and travel modes.
* ``plot_location``: if plot locations of company, hospital, household, supermarket, restaurant and school.
* ``plot_travel``/``travel_sample_size``: if plot the travel between home and work, and if so, how many agents we want to plot

## Examples:

#### Distribution
<p align="center">
    <img src="https://github.com/jzanetti/Syspop/blob/main/etc/wiki_img/vis_examples/age.png" alt="Sample Image" width="45%">
    <img src="https://github.com/jzanetti/Syspop/blob/main/etc/wiki_img/vis_examples/children_number_in_household.png" alt="Sample Image" width="45%">
    <img src="https://github.com/jzanetti/Syspop/blob/main/etc/wiki_img/vis_examples/ethnicity.png" alt="Sample Image" width="45%">
    <img src="https://github.com/jzanetti/Syspop/blob/main/etc/wiki_img/vis_examples/gender.png" alt="Sample Image" width="45%">
    <img src="https://github.com/jzanetti/Syspop/blob/main/etc/wiki_img/vis_examples/social_economics.png" alt="Sample Image" width="45%">
    <img src="https://github.com/jzanetti/Syspop/blob/main/etc/wiki_img/vis_examples/travel_mode_work.png" alt="Sample Image" width="45%">

#### Company heatmap
<p align="center">
    <img src="https://github.com/jzanetti/Syspop/blob/main/etc/wiki_img/vis_examples/converted_png/company.PNG" alt="Sample Image" width="45%">
</p>

#### How people travel heatmap (from the area of 252500)
<p align="center">
    <img src="https://github.com/jzanetti/Syspop/blob/main/etc/wiki_img/vis_examples/converted_png/home_and_work.PNG" alt="Sample Image" width="45%">
</p>

#### Hospital heatmap
<p align="center">
    <img src="https://github.com/jzanetti/Syspop/blob/main/etc/wiki_img/vis_examples/converted_png/hospital.PNG" alt="Sample Image" width="45%">
</p>

#### Household heatmap
<p align="center">
    <img src="https://github.com/jzanetti/Syspop/blob/main/etc/wiki_img/vis_examples/converted_png/household.PNG" alt="Sample Image" width="45%">
</p>

#### Restaurant heatmap
<p align="center">
    <img src="https://github.com/jzanetti/Syspop/blob/main/etc/wiki_img/vis_examples/converted_png/restaurant.PNG" alt="Sample Image" width="45%">
</p>

#### Primary school heatmap
<p align="center">
    <img src="https://github.com/jzanetti/Syspop/blob/main/etc/wiki_img/vis_examples/converted_png/school_primary.PNG" alt="Sample Image" width="45%">
</p>

#### Primary-Secondary school heatmap
<p align="center">
    <img src="https://github.com/jzanetti/Syspop/blob/main/etc/wiki_img/vis_examples/converted_png/school_primary_secondary.PNG" alt="Sample Image" width="45%">
</p>

#### Secondary school heatmap
<p align="center">
    <img src="https://github.com/jzanetti/Syspop/blob/main/etc/wiki_img/vis_examples/converted_png/school_secondary.PNG" alt="Sample Image" width="45%">
</p>

#### Supermarket heatmap
<p align="center">
    <img src="https://github.com/jzanetti/Syspop/blob/main/etc/wiki_img/vis_examples/converted_png/supermarket.PNG" alt="Sample Image" width="45%">
</p>
