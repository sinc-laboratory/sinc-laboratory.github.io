---
layout: default-publication
title: "MixCards: Evaluating Structured Descriptions of Multi-Source Sound Scenes"
collection: publications
permalink: /publications/2027-04-26-sridhar2027mixcards
abstract: "Audio captioning benchmarks typically evaluate a single unstructured free-text description of an audio scene, providing limited insight into how a model fails to understand polyphonic audio. A plausible caption may omit a source, or conflate multiple sources into one, or assign an attribute of one source to another, and conventional captioning evaluation cannot locate these errors. We introduce MixCardBench, a benchmark for structured captioning of polyphonic audio, which evaluates models in two stages: first, identifying and temporally localizing the sources in a scene, and second, generating a structured MixCard describing the semantic, temporal, and acoustic properties of each source. The benchmark contains 4884 ecologically plausible synthetic soundscapes with up to nine overlapping speech, music and sound effects sources built from high-quality recordings and source-level annotations, where each source has a reference MixCard. We evaluate six state-of-the-art large audio language models and find substantial limitations in current models, which struggle considerably with speech and sound effects timing and detection, with the strongest model reaching only around 60% mean card-field score. Performance varies significantly across attributes, exposing capability differences that are hidden by aggregate caption scores. We assess the quality and ecological validity of MixCardBench through human validation, distribution matching and a listening study, and show that human corrections have little effect on model rankings, and our synthesized soundscapes are closer to in-the-wild YouTube videos than source guided but otherwise random synthesis. The benchmark dataset and code are publicly available."
date: 2027-04-26
venue: 'International Conference on Learning Representations'
venue_short: 'ICLR'
paperurl: 'https://arxiv.org/abs/2610.38276'
code: 'https://github.com/Sound-Captioning-for-Accessibility/mixcardbench'
codename: 'MixCardBench'
data: 'https://doi.org/10.5281/zenodo.23702059'
dataname: 'MixCardBench dataset'
demo: 'https://mixcards-anon.github.io/mixcards-demo/'
demoname: 'MixCards demo'
categories: 
  - Environmental Machine Listening
citation: 'Sridhar, S.*, Kim, Y.*, Morais, G.*, Wu, L.Y., Kucukoglu, M.A., Seetharaman, P., May, L., Cartwright, M.&#8224;, Fuentes, M.&#8224; MixCards: Evaluating Structured Descriptions of Multi-Source Sound Scenes. To appear in <i>Proceedings of the International Conference on Learning Representations (ICLR)</i>, 2027. (*, &#8224; equal contribution)'
---
