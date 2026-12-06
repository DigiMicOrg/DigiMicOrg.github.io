---
layout: page
title: Project overview
permalink: /about/
---

**DigiMic (Digital Microbiome)** is an open modelling framework for exploring
how microbial communities assemble, respond to environmental change, and
process carbon. It connects mechanistic models of microbial metabolism with
community dynamics and, ultimately, observations from laboratory and natural
ecosystems.

Microbial communities help ferment food, digest plant material and cycle
carbon and nutrients. These functions depend on the resources and organisms
present. When a useful strain enters a new setting, the original function may
disappear if its resources or partners change. Assessing persistence and effects
on other organisms under the intended use is a separate question.

## Why model resources?

Microbes do not interact in isolation. They consume shared resources, retain
some of that material for growth, and release metabolic by-products that other
organisms may use. These flows create competition when organisms require the
same resources and cross-feeding when the products of one organism support
another.

DigiMic represents these processes with microbial consumer-resource models
(MiCRMs). Uptake parameters describe resource consumption, leakage parameters
describe the release of metabolic by-products, and retained uptake contributes
to growth. Resource supply, environmental loss, and microbial mortality
complete the community dynamics. This mechanistic structure lets researchers
ask how traits, metabolism, and environmental conditions shape whole-community
behaviour.

[![Conceptual DigiMic workflow linking metabolic parameterisation, predictive microbiome modelling, and validation against laboratory and real-world microbiome data.]({{ '/assets/img/digimic-workflow.jpg' | relative_url }}){: width="1800" height="1045" loading="lazy" }]({{ '/assets/img/digimic-workflow.jpg' | relative_url }}){: aria-label="Open the DigiMic workflow figure at full size" }

*The DigiMic vision connects metabolic parameterisation to predictive community
models and validation against laboratory and field observations. Metabolic-model
interfaces and automated omics-based parameterisation are development goals
rather than current package features.*

## From omics to community dynamics

The long-term DigiMic workflow connects three layers:

1. **Metabolic parameterisation:** use strain-level measurements, traits, taxonomic information, omics data, and genome-scale metabolic models to derive biologically grounded uptake, secretion, and biomass-production parameters.
2. **Microbiome modelling:** use those parameters in consumer-resource models to predict changes in community composition, resource chemistry, and carbon processing under different environmental conditions.
3. **Data and validation:** compare predictions with laboratory experiments and observations from real microbial communities, then use discrepancies to refine model assumptions and parameterisation.

The modelling packages accept synthetic or researcher-supplied parameters.
The GEM-CRM research workflow links genome-derived traits to simulated genus
abundances. Its within-sample calibration uses observed abundances to infer
resource supply. Tests on untouched communities address a separate prediction
question. [GEM-CRM workflow and evaluation](https://github.com/DigiMicOrg/GEM-CRM).

AI4DigiMic is developing measurement and hybrid prediction of microbial
carbon-use efficiency. AI4DigiMic-GEM is a separate submitted proposal to
improve the metabolic reconstructions used in community predictions.

## What is available today?

DigiMic currently has independent Python and Julia implementations that share
scientific aims. Numerical and API parity between them has not been established.

### DigiMicPy

The tested Python package supports:

- synthetic microbial communities with modular resource preferences;
- simulation of consumer and resource trajectories;
- configurable uptake, leakage, mortality, resource supply, and loss.

The package also supports fixed-temperature scaling and conservative transport
between patches with different communities. Package documentation records
which capabilities are present in the version or branch being used.

The platform documentation defines shared workflows for community coalescence,
carbon-use efficiency, resource-flux summaries, effective generalised
Lotka-Volterra reductions, and stability analysis. Package documentation records
which parts have a supported implementation.

[Read the DigiMicPy documentation]({{ site.digimicpy_docs_url }}/){: .button .button-primary }
[View the Python source](https://github.com/DigiMicOrg/DigiMicPy){: .button .button-secondary }
[Explore shared workflows]({{ '/workflows/' | relative_url }}){: .button .button-secondary }

### DigiMic.jl

The Julia implementation provides parameter generation, SciML-based
consumer-resource simulations, local stability analysis, and experimental
stressor utilities. The repository is branded DigiMic.jl, while the package
name used in Julia imports (`using MiCRM`) and its UUID remain `MiCRM` for
compatibility with existing users.

[Explore DigiMic.jl](https://github.com/DigiMicOrg/DigiMic){: .button .button-secondary }

## An open framework

DigiMic is intended as a transparent foundation for collaboration across
microbiology, ecology, metabolic modelling, bioinformatics, and environmental
science. Planned extensions include metabolic-model interfaces, new
parameterisation methods, inference tools, experimental-design workflows, and
validation against measurements of community composition, resource chemistry,
and carbon fluxes.

Contributions can take the form of code, independently developed extensions,
examples, datasets, or feature requests motivated by concrete research
questions. The project will keep implemented capabilities and research
directions clearly distinguished as the framework develops.

<h2 id="about-the-logo">About the logo</h2>

<div class="logo-overview">
  <img src="{{ '/assets/figures/identity/digimic-logo-light.svg' | relative_url }}"
       alt="DigiMic logo with three microbes inside an open ring"
       width="104" height="104" loading="lazy">
  <div>
    <p>The open ring represents a microbial community exchanging matter and
      signals with its surroundings. The arrows show inputs and outputs. Inside
      the ring, the three microbes represent diversity, and the smaller shapes
      represent metabolites and signals.
      The design reflects a central idea in DigiMic. Microbes change their
      environment, and those changes shape how the community develops.</p>
    <p><a href="{{ '/assets/figures/identity/digimic-logo.svg' | relative_url }}"
          download>Download the DigiMic logo (SVG)</a></p>
  </div>
</div>
