# Tool Description Model

Potential types of tools to describe:
* Models (regression, classification)
* Transforms (preprocessors, vectorizers)

## Context
*When and where do we use this tool? Executive-level conceptualization ("objectives")*

1. Purpose
    * What kind of thing does this tool do/what can it tell us?
2. Applications
    * Example problems/business cases where it might be applied
    * Abstract determinants of use
3. Keywords
    * Descriptors
    * Alternate/equivalent terms
    * Enabling concepts
    * Related/antecedent processes

## Practice
*What does this tool do? Practical conceptualization ("objects")*

4. Assumptions
    * Theoretical assumptions
    * Practical assumptions
5. Algorithm
    * Input constraints
        * Variable type and domain (i.e. continuous, positive, etc.)
        * Data restrictions (i.e. datatype, etc.)
        * Antecedent requirements (i.e. clean nulls, scaling, train/test split, etc.)
    * Mathematical function (if applicable)
    * Functional diagram (see: [https://en.wikipedia.org/wiki/Functional_block_diagram](https://en.wikipedia.org/wiki/Functional_block_diagram))
    * Outputs
        * What data do we get back from the tool, or what kind of results do we typically want to check?
6. Metrics and Interpretation
    * Metrics - What do we use to evaluate the model, check for errors, etc.?
    * How do we interpret the results or score obtained from the tool?
    * What if any changes in units or transformations affect comparability of metrics to other tools?

## Code
*How do I implement this tool in code? Programming-level conceptualization ("object-oriented programming")*

7. Basic Code
    * Key code snippets, preferably in pseudocode
8. Key Modules, Objects, Methods and Attributes
    * What modules or libraries (especially imported ones) do we typically use for this tool
    * What are the most important objects to recognize, and what key methods/attributes are associated with their basic functions, especially:
        * Evaluation metrics
        * Scoring methods and attributes
    * Is there a crosswalk for implementing the same tool with different modules/objects?
9. Visualizations
    * What are appropriate visualizations for displaying/interpreting results, checking for errors, visualizing process, etc. for this tool?

## Meta
*Why would/could/should I use this tool? Comparative conceptualization ("subjects")*

10. Advantages / Disadvantages
    * What are the key strengths and weaknesses of this tool from the perspective of a data scientist?
11. Considerations
    * What are the key things to think about when using this tool as a data scientist?
    * Are there any interactions or limitations when used in combination with other tools we should be aware of?
12. Alternatives
    * What other tools might do similar things?
    * What tradeoffs are there?
