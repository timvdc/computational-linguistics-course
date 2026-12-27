# Computational Linguistics: course project

> **Note (last updated: 27 December 2026).** This page is a temporary archive because of the Toledo outage. It has been reconstructed from local files and is not guaranteed to be complete or current. Dates, deadlines and the wording of the project and rubric may still change. Toledo remains authoritative: check it as soon as it is back.

The course is evaluated through a project in which you design, implement, and compare two NLP models. The aim is to explore different modelling paradigms, evaluate their behaviour, and reflect on their interpretability.

## Project requirements

You will:

- Select an NLP task with a suitable dataset (see options below), or a (computational) linguistic research question on which two models can be compared
- Implement and train two models, each from a different modelling paradigm (symbolic, statistical, neural)
- Evaluate both models using appropriate metrics
- Provide a comparative discussion focusing on performance and interpretability

## Task options

Choose one of the following:

- Toxic Comment Classification: a prepared dataset is provided (Jigsaw Toxic Comment dataset: [zip file](https://www.ccl.kuleuven.be/Courses/compling/project/toxic_comment_dataset.zip), train and test sets, 38 MB)
- A dataset of your choice, for example:
  - emotion classification
  - news topic categorisation
  - sarcasm detection
  - part-of-speech tagging
  - named entity recognition
  - spam detection
  - a dataset in another language
  - other proposals welcome

## Methodological requirements

- Use a fixed train/development/test split. The test set is used once, at the end.
- Report a simple baseline (majority class, a few rules) next to the two models.
- Both models are trained (or written) by you, on the same data, and evaluated with the same metrics. Choices such as features, thresholds and hyperparameters are made on the development data.
- Include an error analysis with concrete examples from your own test set.
- Every claim in the discussion is backed by an output in the notebook.
- Generative AI (coding assistants, chatbots) may be used and must be declared. You are responsible for every line of code and every claim.

## 4 ECTS vs. 6 ECTS

**4 ECTS version:** complete the project as described above: two models, evaluation, and the discussion of performance and interpretability.

**6 ECTS version:** all of the above, plus one extended component (choose one):

- A deeper, linguistically anchored discussion of interpretability, or
- A thorough discussion of your model (or related models) within a digital-humanities research context.

## Deliverables and deadline

- A notebook that runs from top to bottom, with saved outputs; optionally a separate report.
- Submission via Toledo.
- Deadline: Tuesday 12 January 2027 (provisional; to be confirmed on Toledo).
