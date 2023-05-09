With the exponential increase in scientific publications, it has become difficult to acquire and maintain an overview of expanding fields like invasion biology, urban ecology or restoration ecology.

The [enKORE project](https://doi.org/10.3897/neobiota.68.66685) uses the power of [Machine Learning](https://en.wikipedia.org/wiki/Machine_learning) and [Natural Language Processing - NLP](https://en.wikipedia.org/wiki/Natural_language_processing) to develop an open interactive atlas of knowledge, first with a focus on invasion biology, but soon also for urban and restoration ecology.

Our goal is to foster open knowledge by making the scientific literature machine-readable to help humans navigate it.

***

* <b>Note:</b> The enKore is a component under the umbrella of [Invasion Biology Hypotheses IBH](https://github.com/InvasionBiologyHypotheses), from which knowledge and methods here advanced are freely-opened and expected to be extrapolated to other areas in science. And the main code-corpora for IBH is as follows:

```mermaid
graph TD;
    InvasionBiologyHypotheses-->enKORE-corpus-processor;
    InvasionBiologyHypotheses-->enKORE-citation-js-plugin;
    InvasionBiologyHypotheses-->enKORE-toolkit;
    InvasionBiologyHypotheses-->enKORE-datafiles;
    InvasionBiologyHypotheses-->simple_oai_pmh_endpoint;
    InvasionBiologyHypotheses-->enkore-website;
    InvasionBiologyHypotheses-->enKORE-dataWrangler;
    InvasionBiologyHypotheses-->citation-js;
    InvasionBiologyHypotheses-->citation-js-plugin;
```

```
function test() {
  console.log("notice the blank line before this function?");
}
```
