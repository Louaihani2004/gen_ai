# 1. Introduction

<!-- DRAFT prepared with an AI assistant (Claude). C: rewrite it in your own
words, check every sentence, and keep the AI use declared in "Tools Used".
Delete this comment before committing. -->

## 1.1 Problem

Large language models read their input through a fixed context window: a
model can only attend to a bounded number of tokens at once. Many documents
that people need summarized are far longer than that bound. A government
audit report, a scientific article with its appendices, or a book chapter
can run to tens of thousands of words, while the small open models that can
run on a student laptop are typically configured with a context of a few
thousand tokens. Put such a document into a single prompt and one of two
things happens: the input is cut, and the summary ignores everything that
was dropped, or the request fails. The task of this project is therefore to
summarize documents of arbitrary length with a model whose context window
is fixed and small.

## 1.2 Motivation: map-reduce applied to text

Our approach borrows the structure of MapReduce, the programming model that
Dean and Ghemawat (2004) introduced for processing large data sets: a *map*
function is applied independently to every piece of the input, and a
*reduce* function merges the intermediate results. Applied to
summarization, the document is first cut into overlapping chunks small
enough for the model. In the map step the model summarizes each chunk on
its own; in the reduce step it merges the ordered chunk summaries into one
final summary. Because every call sees only one chunk or a short list of
partial summaries, no call exceeds the context window, whatever the length
of the original document.

This design has a price, and measuring that price is part of our work.
Information can be lost when a chunk summary omits a detail that only
matters in the light of another chunk; the same fact can be repeated when
it appears in several chunks; and the reduce step can introduce statements
that no chunk supports. We study these three failure modes (information
loss, repetition and hallucination) explicitly.

## 1.3 Objectives

1. Build a complete map-reduce summarization pipeline that runs locally with
   an open model served by Ollama, behind a command-line interface.
2. Evaluate it on long U.S. government reports from the GovReport dataset
   (Huang et al., 2021), whose documents are much longer than our model's
   context window, against human-written reference summaries using the
   ROUGE metrics (Lin, 2004).
3. Compare it with extractive baselines and with direct summarization of
   the whole document in a single prompt where the document fits, and
   measure the effect of the chunk size (1,000 vs 2,000 tokens).
4. Complement the automatic scores with a human judgment of coherence and
   faithfulness, and analyse the errors with concrete examples from our
   own runs.

## 1.4 Organization of the report

Section 2 reviews the state of the art in summarization, long-document
methods and evaluation. Section 3 describes the dataset. Section 4 presents
the methodology: chunking, prompts, model and parameters, baselines and the
evaluation protocol. Section 5 reports the results, and Section 6 analyses
errors. Section 7 discusses the findings, the limitations and the ethical
questions raised by automatic summarization. Section 8 concludes and lists
future work.

<!-- Section numbers above follow the report structure in the course PDF
(Project 07, "Expected Report Structure"); update them if the final report
is organized differently. -->

## References used in this section

- Dean, J., & Ghemawat, S. (2004). MapReduce: Simplified Data Processing on
  Large Clusters. OSDI'04, pp. 137–150.
- Huang, L., Cao, S., Parulian, N., Ji, H., & Wang, L. (2021). Efficient
  Attentions for Long Document Summarization. NAACL-HLT 2021,
  pp. 1419–1436.
- Lin, C.-Y. (2004). ROUGE: A Package for Automatic Evaluation of
  Summaries. Text Summarization Branches Out, pp. 74–81.
